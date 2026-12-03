# PostgreSQL 18

> Instância única de PostgreSQL 18 em Docker Compose, com extensões extras e parâmetros
> ajustados para SSD e um container de 8 GB.

---

## O que é isso

Este repositório sobe o **PostgreSQL 18** via Docker Compose. A imagem parte da variante
**Alpine** e um `Dockerfile` próprio compila extensões extras a partir do código-fonte.

Uma única instância atende todas as aplicações: cada uma tem um banco e um usuário próprios
por ambiente, por exemplo `antares_dev` e `antares`.

O banco **não publica porta no host**. Ele só é acessível pela rede Docker `database`, com o
alias `postgresql-18`. Uma aplicação que precisa do banco entra nessa rede e conecta em
`postgresql-18:5432`.

A partir do PostgreSQL 18, a imagem oficial espera um único mount em `/var/lib/postgresql`
(não mais direto em `/var/lib/postgresql/data`). Os dados ficam numa subpasta com o nome da
major version (`18/docker`), pensada para permitir `pg_upgrade --link` sem cruzar limite de
mount point em upgrades futuros. Montar direto em `.../data` faz a imagem 18 recusar a
inicializar.

---

## Arquitetura

```
  aplicação ──┐
  aplicação ──┼── rede Docker "database" ──► postgresql-18:5432
  aplicação ──┘                                  │
                              ┌──────────────────────────────┐
                              │        PostgreSQL 18         │
                              │  parâmetros via -c flags     │  ← tuning
                              │  pg_hba.conf (samenet)       │  ← controle de acesso
                              └──────────────────────────────┘
                                                 │
                                                 ▼
                                  volume de dados + tablespace
```

---

## Engenharia das decisões

### Imagem Alpine + extensões compiladas (`Dockerfile`)

A imagem base é `postgres:18-alpine`, mais enxuta que a Debian padrão. O
[`Dockerfile`](Dockerfile) instala temporariamente as ferramentas de build (`build-base`, `git`,
`clang`, `llvm`), compila as extensões extras e depois **remove** esse conjunto
(`apk del .build-deps`) na mesma camada. A imagem final não carrega toolchain de compilação.

### Extensões instaladas

Compiladas no build:

| Extensão | Fonte | Para que serve |
|---|---|---|
| `vector` ([pgvector](https://github.com/pgvector/pgvector) `v0.8.6`) | compilado no build | Busca por similaridade vetorial (embeddings) |
| `system_stats` ([EnterpriseDB](https://github.com/EnterpriseDB/system_stats) `v4.1`) | compilado no build | Métricas de SO (CPU/memória/disco/rede) via SQL |
| `pg_cron` ([citusdata/pg_cron](https://github.com/citusdata/pg_cron) `v1.6.7`) | compilado no build | Agendador de jobs SQL dentro do próprio Postgres |

Do `contrib` da imagem oficial, habilitadas em
[`initdb/01-extensions.sql`](initdb/01-extensions.sql):

- **`pg_stat_statements`**: estatísticas de tempo e chamadas por query, para achar queries lentas.
- **`pgcrypto`**: funções de hash e criptografia (`crypt()`, `gen_random_uuid()` etc.).
- **`uuid-ossp`**: geração de UUIDs (`uuid_generate_v4()`).
- **`pg_trgm`**: similaridade de texto por trigramas, para busca fuzzy e índices `GIN`/`GiST` em `LIKE`/`ILIKE`.

Scripts em `initdb/` só rodam na **primeira inicialização** do volume de dados. Num volume já
existente, as extensões novas precisam ser criadas manualmente (ver [Como usar](#como-usar)).

> **Por que `pg_cron` e não `pgAgent`?** O `pgAgent` está
> [deprecado oficialmente](https://github.com/pgadmin-org/pgagent), e o próprio projeto recomenda
> o `pg_cron`. Ele roda como extensão comum (`shared_preload_libraries`), sem daemon externo.
> Jobs são agendados via SQL:
> ```sql
> SELECT cron.schedule('vacuum-nightly', '0 3 * * *', 'VACUUM ANALYZE');
> SELECT * FROM cron.job;             -- lista jobs agendados
> SELECT * FROM cron.job_run_details; -- histórico de execuções
> ```
> `cron.database_name` (via `-c` no `compose.yaml`) aponta para o banco definido em `DB_NAME`,
> onde o worker do `pg_cron` roda e onde os jobs devem ser cadastrados.

### Parâmetros de configuração (flags `-c`)

Os parâmetros são passados via flags `-c` no `command` do [`compose.yaml`](compose.yaml), que é
a única fonte da configuração: não há arquivo `.conf` montado.

### Rede e controle de acesso

O acesso tem três camadas:

1. **Sem porta publicada.** O `compose.yaml` usa só `expose`: o banco não é alcançável pelo
   host nem por fora dele, apenas pelos containers da rede `database`.
2. **Rede `database`.** Uma rede Docker externa, criada uma vez com `--internal` (sem saída
   para a internet). Só entra nela quem precisa do banco. Dentro dela, o banco atende pelo
   alias `postgresql-18`.
3. **`pg_hba.conf`.** Montado via `-c hba_file=/etc/postgresql/pg_hba.conf` (montar direto
   em `$PGDATA` seria sobrescrito pelo `initdb`). Aceita conexões TCP só de `samenet`, as
   sub-redes a que o container está conectado, com `scram-sha-256`.

`listen_addresses = '*'` faz o Postgres escutar em todas as interfaces do container, o que é
necessário para a rede Docker. Quem decide a exposição são a rede e o `pg_hba.conf`.

`POSTGRES_HOST_AUTH_METHOD=scram-sha-256` vale só para o `pg_hba.conf` gerado no primeiro
`initdb`; depois quem manda é o arquivo montado.

> **Por que `scram-sha-256`?** O `md5` está obsoleto a partir do PostgreSQL 18 e é mais
> fraco. Com `scram-sha-256` no `pg_hba.conf`, um usuário cuja senha ainda esteja gravada em
> MD5 não consegue entrar: veja a migração em [Como usar](#como-usar).

### Memória

A base de cálculo é o limite de memória do container (`deploy.resources.limits.memory = 8G`).

**`shared_buffers = 2048MB`**
Cache de páginas principal do PostgreSQL. A recomendação clássica é 25% da memória disponível
ao banco: sobre 8 GB, 2048 MB.

**`effective_cache_size = 6144MB`**
Não aloca memória: é uma dica para o planner estimar o cache disponível. Em 75% dos 8 GB, faz
o planner preferir index scans com mais agressividade.

**`work_mem = 40MB`**
Memória por operação de sort ou hash, *por operação* e não por conexão. Com muitas conexões
fazendo sorts simultâneos, o consumo real multiplica.

**`maintenance_work_mem = 512MB`**
Memória para `VACUUM`, `ANALYZE` e `CREATE INDEX`.

### Conexões

**`max_connections = 100`**
Cada aplicação Spring abre até 10 conexões por padrão (HikariCP), e cada aplicação roda em
dois ambientes. Ao adicionar aplicações, some os pools e reduza o
`spring.datasource.hikari.maximum-pool-size` delas se o total se aproximar do limite.

### I/O para SSD

**`random_page_cost = 1.1`**
O padrão `4.0` é calibrado para disco mecânico. Em SSD, uma leitura aleatória custa quase o
mesmo que uma sequencial; `1.1` faz o planner preferir index scans.

**`effective_io_concurrency = 200`** / **`maintenance_io_concurrency = 200`**
Quantas requisições de I/O o PostgreSQL pode disparar em paralelo. SSDs têm várias filas
internas; `200` é o valor comumente recomendado para eles.

### Paralelismo

**`max_parallel_workers = 2`** / **`max_parallel_workers_per_gather = 1`**
Permite que queries pesadas usem dois núcleos, sem que uma única query monopolize a CPU.

### WAL e checkpoints

**`wal_buffers = 64MB`**
Buffer de escrita do Write-Ahead Log. Um buffer maior agrupa mais escritas antes de cada flush.

**`checkpoint_completion_target = 0.9`**
Distribui as escritas do checkpoint ao longo de 90% do intervalo, evitando picos de I/O.

**`min_wal_size = 1GB` / `max_wal_size = 4GB`**
Faixa de tamanho do WAL em disco.

### Tablespace adicional (`neon_vertex_tbs`) e `start.sh`

Um projeto específico (`neon_vertex`) grava seus dados numa tablespace própria, montada à parte
em `/var/lib/postgresql/tablespaces/neon_vertex_tbs` dentro do container.

Esse diretório precisa existir **e** pertencer ao UID/GID do usuário `postgres` do container
antes do banco subir. Daí o script [`start.sh`](start.sh), que substitui o `docker compose up -d`:

1. Cria o diretório da tablespace no host, se não existir.
2. Sobe a stack com `docker compose up -d --build`.
3. Espera o healthcheck do container reportar `healthy`.
4. Descobre o UID/GID reais do usuário `postgres` e ajusta a posse (`chown -R`) do diretório.

### Healthcheck

O container só é considerado saudável quando o `pg_isready` confirma que o banco aceita
conexões no usuário e banco configurados.

---

## Estrutura do repositório

```
.
├── Dockerfile                 # build customizado: pgvector, system_stats, pg_cron
├── compose.yaml               # serviço, rede database e parâmetros (-c)
├── .env                       # credenciais (não versionar)
├── .env.example               # modelo sem valores reais
├── initdb/
│   └── 01-extensions.sql      # CREATE EXTENSION das extensões habilitadas
├── pg_hba.conf                # controle de acesso (montado via hba_file)
├── start.sh                   # sobe a stack e prepara a tablespace neon_vertex_tbs
└── .gitattributes             # força LF em pg_hba.conf (CRLF quebra o parser)
```

---

## Como usar

**1. Crie a rede `database`** (uma vez por host)

```bash
docker network create --internal database
```

**2. Configure as credenciais**

Copie `.env.example` para `.env` e preencha `DB_NAME`, `DB_USER` e `DB_PASSWORD`.

**3. Suba a stack**

```bash
./start.sh
```

**4. Verifique o status**

```bash
docker compose ps
docker compose logs -f
```

**5. Conecte ao banco de dentro do container**

```bash
docker exec -it postgres18 psql -U $DB_USER -d $DB_NAME
```

**6. Conecte uma aplicação**

A aplicação entra na rede `database` no próprio compose:

```yaml
services:
  app:
    networks:
      database: {}

networks:
  database:
    external: true
```

E usa `jdbc:postgresql://postgresql-18/<banco>` (a porta 5432 é o padrão).

**7. Migração de `md5` para `scram-sha-256`** (volume criado antes desta revisão)

Confira em que formato cada senha está gravada:

```sql
SELECT rolname, left(rolpassword, 13) FROM pg_authid WHERE rolpassword IS NOT NULL;
```

Quem aparecer com `md5...` precisa redefinir a senha (o formato padrão do PostgreSQL 18 já é
SCRAM), por exemplo `ALTER ROLE antares_app PASSWORD '...';`, usando o mesmo valor ou um novo.

**8. Num volume já existente, crie as extensões manualmente**

```bash
docker exec -it postgres18 psql -U $DB_USER -d $DB_NAME -f /docker-entrypoint-initdb.d/01-extensions.sql
```

---

## Requisitos

- Docker Engine 24+
- Docker Compose v2
- Acesso à internet durante o `docker build` (o `Dockerfile` clona `pgvector`, `system_stats` e `pg_cron` do GitHub)

---

## Notas de segurança

- O arquivo `.env` **nunca** deve ser commitado no Git.
- O banco não publica porta: uma aplicação só o alcança se estiver na rede `database`.
- Cada aplicação e ambiente deve ter usuário próprio, com acesso só ao próprio banco.
- `pg_hba.conf` precisa ter fim de linha LF; o `.gitattributes` garante isso mesmo em checkout
  no Windows (CRLF faz o parser de autenticação do Postgres falhar).
