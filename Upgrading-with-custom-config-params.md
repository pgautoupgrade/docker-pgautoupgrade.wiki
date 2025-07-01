- You may have custom parameters passed to the `postgres` command at database startup.
- An example could be enabling logical replication for the WAL:

**Example via command params**:

```yaml
  db:
    image: "postgres:14-alpine"
    volumes:
      - db_data:/var/lib/postgresql/data/
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: db
    restart: "unless-stopped"
    command: -c 'max_connections=84' -c 'wal_level=logical'
```

**Example via environment variable**:

```yaml
  db:
    image: "postgres:14-alpine"
    volumes:
      - db_data:/var/lib/postgresql/data/
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: db
      POSTGRES_INITDB_ARGS: "-c max_connections=84 -c wal_level=logical"
    restart: "unless-stopped"
```

- In order to upgrade these databases, it's **mandatory** to pass the same connection configuration to pgautoupgrade.
- For example:

```yaml
  db-upgrade:
    image: docker.io/pgautoupgrade/pgautoupgrade:16-3.5-alpine
    volumes:
      - db-data:/var/lib/postgresql/data
    environment:
      PGAUTO_ONESHOT: yes
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: db
      # We pass wal_level=logical to the db startup - required!
      POSTGRES_INITDB_ARGS: "-c wal_level=logical"
    network_mode: none
    restart: no
```

> [!NOTE]
> Be sure to use POSTGRES_INITDB_ARGS and not `command` arguments, else the pgautoupgrade
> script will interpret the command and simply start postgres without an upgrade.