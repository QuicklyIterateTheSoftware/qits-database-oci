# qits-database-oci

The platform's PostgreSQL image. The repository holds a Dockerfile and nothing else, and it deploys
like any other service: release, then deploy of the released version.

## One server, private

This image deploys as one application, `qits-oci-postgresql-private`
(`.config/qits/deployments.yml`). It sits on qits-private only. Every database on the platform is on
it, whatever the exposure of the service that uses it.

The public server `qits-oci-postgresql` is gone (qits-4323). The image is named after the
application, `qits/qits-oci-postgresql-private`: the release check requires that the two names agree.
Versions released before qits-4323 are under the old name, `qits/qits-oci-postgresql`.

## Lifecycle

1. **Release request**: qits-projects folds the named branches onto `main`.
2. **QA**: CI builds the fold. A red build stops the release.
3. **Release**: qits-projects stamps a CalVer and tags the commit. CI builds the tag and pushes
   `qits/qits-oci-postgresql-private:<version>`.
4. **Deploy**: qits-deployments deploys that version.

## Reaching it

Peers dial the wire alias on qits-private:

    <env>-qits-oci-postgresql-private:5432

There is no gateway route. It is a TCP service, not HTTP.

## Passwords

Nothing in this repository is a credential. `POSTGRES_PASSWORD=qits-poc` in the Dockerfile only lets
a local `docker run` start. On the platform the deployer injects `POSTGRES_PASSWORD` from its own
`qits.deployments.postgres.admin-password`, and an `-e` value replaces the Dockerfile `ENV`. initdb
reads it only on an empty volume.

The image has no init scripts. A repository asks for a database in its own
`.config/qits/deployments.yml`:

    resources: postgresql:db

qits-deployments creates the role and the database before it starts that service, keeps the password
in its registry, and injects the connection details as environment variables.

## Data volume

The live volume `qits-oci-postgresql-private-data` mounts at **`/var/lib/postgresql`**.

> **postgres:18 changed the layout.** `PGDATA` is `/var/lib/postgresql/18/docker` and the image's
> `VOLUME` is the parent `/var/lib/postgresql`. A mount at `/var/lib/postgresql/data` misses the data
> directory: the server starts and looks healthy, but the data is in the container layer and goes
> with the container. Mount the parent.

## Ordering

This server must be ACTIVE before a service that declares a postgresql resource deploys. Do not
queue it beside a consumer.

## Recovery

The deployer starts postgres, and the deployer keeps its state in postgres. If both are down, start
postgres by hand on the host, from the cached image:

    docker run -d --name dev-qits-oci-postgresql-private \
      --network qits-private \
      -v qits-oci-postgresql-private-data:/var/lib/postgresql \
      -e POSTGRES_PASSWORD=<the admin password> \
      <cached image>

The container name is the wire alias, so consumers reconnect when it is up.

## Statistics: pg_stat_statements and I/O timing

Since qits-4268 the server starts with three more flags, for `qits-database-service`:

- `shared_preload_libraries=pg_stat_statements` collects time and call counts per statement for the
  whole cluster (defaults: `track=top`, `max=5000`).
- `track_io_timing=on` adds block read and write times.
- `pg_stat_statements.track_utility=off` keeps DDL out of the view, so a
  `CREATE ROLE … PASSWORD '…'` never shows a password to a `pg_monitor` role.

A preload library loads only at server start, so a deploy that changes these flags restarts the
database. Consumers reconnect after a few seconds.

Measured on this image (Postgres 18.4, extension 1.12):

- Only a superuser may run `CREATE EXTENSION pg_stat_statements` (no `trusted = true`).
- One database is enough: the view shows every database's statements, with `dbid`.
- A reader needs `pg_monitor` to see other roles' query texts.

So qits-deployments, which holds the superuser connection, runs
`CREATE EXTENSION IF NOT EXISTS pg_stat_statements` in the `postgres` database when it provisions
the monitoring role. qits-database-service reads the view there with `pg_monitor`.

## Rotating a password

`POSTGRES_PASSWORD` applies only at initdb, on an empty data directory.

- **Service roles**: delete the row in the deployer's `pd_resource` registry and redeploy. The
  deployer makes a new password and runs `ALTER ROLE`.
- **The superuser**: run `ALTER ROLE postgres PASSWORD '<new>'`, then change
  `qits.deployments.postgres.admin-password` to match.
