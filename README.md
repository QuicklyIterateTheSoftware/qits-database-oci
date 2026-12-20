# qits-database-oci

The platform's PostgreSQL image, and the platform's first **deployable image**: a repository that
holds a Dockerfile and nothing else, yet is deployed as a service exactly like a Quarkus component.

That is the whole point of it. A database is not a qits application, but it needs the same things an
application needs — a build a change has to pass, a version to name, an environment to run in, and
an address peers can dial. Giving it the ordinary lifecycle costs one Dockerfile and three config files, and
costs the platform no new concept at all.

## Lifecycle

1. **Release request** — `POST /projects/api/repositories/<repoId>/release-requests`, naming a
   branch and a summary. qits-projects folds `main` and the named branches onto `release/<id>` and
   refolds whenever the set changes. Nothing merges and nothing releases at that call.
2. **QA** — `.config/qits/ci-event-release-request.yml` builds that fold and pushes the image under
   the merged sha. Every step in it is gating, and the release will not proceed without a green
   verdict on the fold. Nothing builds on a push any more; there is no push pipeline.
3. **Release** — qits-projects' Auto Release stamps a CalVer, tags the commit and publishes
   `SCMRelease`. `.config/qits/ci-event-release.yml` builds the tagged commit, pushes the version
   tag, and its green run makes qits-ci announce one `SoftwareRelease`.
4. **Deploy** — qits-platform-deployments opens a Deployment Request and deploys the version
   coordinate, `qits/qits-oci-postgresql:<version>`. There is no promotion and no environment
   branch; `main` is finalized once the deployment succeeds.

Nothing in that list is special-cased for this repository.

## Two servers, public and private

This image deploys as two applications from one release (qits-2175): `qits-oci-postgresql`,
declared above, and `qits-oci-postgresql-private`, declared in
`.config/qits/deployments.private.yml` and deployed beside it. The public server sits on both
qits-net and qits-private so either kind of consumer can reach it; the private one sits on
qits-private alone, with no bridge to qits-net (owner ruling 2026-11-13, qits-2174), so a service
whose own `exposure` is `private` has a database that never touches qits-net at all. Each keeps its
own data volume and its own wire alias; nothing is shared but the image and the superuser password.

## Reaching it

Peers dial the wire alias inside the environment's networks:

    prod-qits-oci-postgresql:5432
    prod-qits-oci-postgresql-private:5432

There is no gateway route. Routes are an enum in the gateway and serve HTTP; a TCP peer needs
neither.

## Passwords

Nothing in this repository is a credential. `POSTGRES_PASSWORD=qits-poc` in the Dockerfile is a
bare-boot placeholder so a throwaway `docker run` starts at all, and it is dead on the platform from
the very first boot: the bootstrap CLI starts the container with `-e POSTGRES_PASSWORD=<randomized>`
and the deployer's run-args carry the same override, so a docker `-e` beats the Dockerfile `ENV`
every time. `qits-poc` never reaches a platform data directory.

The randomized superuser password is recorded in the operator's `.qits-bootstrap.env`. That file is
the only copy — see *Recovery* below for why losing it hurts.

The private server (above) uses the same password, so there is no second superuser credential. The
bootstrap never starts it; the deployer does, and injects `POSTGRES_PASSWORD` from its own
`qits.deployments.postgres.admin-password` (qits-2175). No setting row holds a copy. initdb reads it
only on an empty volume.

Per-service roles and databases are **not** created here. There are no init scripts in this image.
A repository asks for a database by declaring it in its own `.config/qits/deployments.yml`:

    resources: postgresql:db

qits-deployments creates the role and the database before it starts the container, keeps the
generated password in its own registry, and injects the connection details as environment variables.
Provisioning rides the deployment, so it never needs a standing operator.

Volumes and environment stay deployer-side run-args by design, because config is the trust domain
that already holds the docker socket.

## Data volume

The named volume `qits-oci-postgresql-data` mounts at **`/var/lib/postgresql`**.

> **postgres:18 moved the layout.** `PGDATA` is now `/var/lib/postgresql/18/docker`, and the image's
> `VOLUME` is the parent `/var/lib/postgresql`. A 17-style mount at `/var/lib/postgresql/data`
> therefore covers a directory postgres does not use: the server starts, everything looks healthy,
> and `PGDATA` lives in the container's writable layer. The data then dies silently with the
> container. Mount the parent.

## Host admin port

The container publishes `127.0.0.1:5433 -> 5432` (`QITS_PG_PORT`). The bootstrap CLI provisions over
plain JDBC from the host, before any deployer exists to do it, so it needs an address it can dial
from outside the network. 5433 avoids a collision with a host postgres. It is bound to `127.0.0.1`
like the registry port — never to `0.0.0.0` — and the superuser password is still required.

In-network peers ignore all of that and dial the wire alias on 5432.

## Ordering

This deployment must be **ACTIVE before any application that declares a postgresql resource
deploys**. A consumer's deployment provisions its role and database against a running server; if the
server is not there yet, the deployment fails. Never queue this beside a consumer — let it settle
first.

## Recovery

There is a circularity: the deployer starts postgres, and the deployer stores its own state *in*
postgres. If both are down, nothing can start the other. Break the loop by hand, from the host image
cache:

    docker run -d --name prod-qits-oci-postgresql \
      --network qits-net \
      -v qits-oci-postgresql-data:/var/lib/postgresql \
      -e POSTGRES_PASSWORD=<from .qits-bootstrap.env> \
      <cached image>

The container name is the wire alias, so it resolves for peers the moment it is up and dependents
reconnect on their own.

## Statistics: pg_stat_statements and I/O timing

Since qits-4268 the server starts with three more flags, for `qits-database-service`:

- `shared_preload_libraries=pg_stat_statements` collects time and call counts per statement, for
  the whole cluster. The defaults stay: `pg_stat_statements.track=top` and
  `pg_stat_statements.max=5000`, which is enough for a top 20 per database.
- `track_io_timing=on` adds block read and write times to `pg_stat_statements` and
  `pg_stat_database`.
- `pg_stat_statements.track_utility=off` keeps utility statements (DDL and similar) out of the
  view. Postgres stores them with their literal text, so a `CREATE ROLE … PASSWORD '…'` from
  qits-deployments' provisioning would show the password to any `pg_monitor` role. With the flag
  off, no credential reaches the view.

**A deploy of this change restarts the platform database.** A preload library loads only at server
start, so there is no reload path. With `update_order: stop-first` every consumer loses its
connections for a few seconds and reconnects (DB patience). Pick the moment for the deploy.

### Who may run `CREATE EXTENSION pg_stat_statements`

The library collects as soon as the server starts. The view to read it is an extension object, so
one database needs `CREATE EXTENSION pg_stat_statements`. Measured on this image (Postgres 18.4,
extension 1.12):

- **Only a superuser may create it.** Its control file has no `trusted = true`, so the owner of a
  database is refused: `permission denied to create extension "pg_stat_statements"`, hint `Must be
  superuser to create this extension.` A `resources: postgresql:<name>` owner role cannot do it.
- **One database is enough.** The view shows the statements of every database, with `dbid`. A
  reader connects to the database that holds the extension and filters by `dbid`.
- **A reader needs `pg_monitor`** (through its member `pg_read_all_stats`). Any role may select
  from the view, but without that role the `query` text of other roles' statements reads
  `<insufficient privilege>`. With `pg_monitor` the texts are visible.

Recommendation: qits-deployments holds the superuser connection, so it runs
`CREATE EXTENSION IF NOT EXISTS pg_stat_statements` in the `postgres` database when it provisions
the monitoring role (the `pg_monitor` role for qits-database-service). The statement is idempotent,
so it is safe on every deploy. qits-database-service then reads `pg_stat_statements` from the
`postgres` database with its `pg_monitor` role, and never needs a superuser. This image has no init
scripts, and keeps none: they run only on an empty data directory, which the live platform does not
have.

## Rotating a password

`POSTGRES_PASSWORD` only applies at initdb, on a **fresh** data directory. Changing it on a running
volume does nothing at all.

- **Service roles** are owned by the deployer's `pd_resource` registry. Delete the row and redeploy:
  the reconcile arm generates a new password and `ALTER ROLE`s the role to match.
- **The superuser** is manual: `ALTER ROLE postgres PASSWORD '<new>'`, then update
  `.qits-bootstrap.env` so the next bootstrap agrees with the volume.
