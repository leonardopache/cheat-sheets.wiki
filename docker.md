[[Home]]

# Docker Cheatsheet

Small local containers that are useful for development. The commands below are ready to copy and then adjust names or ports.

#### PostgresDB
```sh
docker run \
    --name myPostgresDb \
    -p 5455:5432 \
    -e POSTGRES_USER=postgresUser \
    -e POSTGRES_PASSWORD=postgresPW \
    -e POSTGRES_DB=postgresDB \
    -d postgres
```

Example use case: run a disposable PostgreSQL instance for a `HelloWorld` service on local port `5455`.

#### MongoDB
```sh
docker run \
    --name myMongoDb \
    -p 17017:27017 \
    -d mongo:latest
```

Example use case: run MongoDB locally for testing `FooService` without installing MongoDB directly on the machine.

Replica set - docker-compose.yml
```yml
services:
  mongodb:
    image: mongo:7
    container_name: mongodb-rs
    ports:
      - '27017:27017'
    command: mongod --replSet rs0
    healthcheck:
      test: |
        mongosh --eval "try { rs.status().ok } catch (e) { rs.initiate({ _id: 'rs0', members: [{ _id: 0, host: 'localhost:27017' }] }).ok }"
      start_period: 0s
      interval: 500ms
      timeout: 5s
      retries: 5
```

The health check auto-initializes the replica set. That is useful when testing change streams, transactions, or application code that requires replica set mode.
