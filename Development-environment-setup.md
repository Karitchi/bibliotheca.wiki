# Getting Started with Bibliotheca

To kickstart your journey with Bibliotheca, follow these steps:

## Cloning the Project

```shell
git clone git@github.com:Karitchi/bibliotheca.git
```

## Managing the Development Environment

1. **Setting Up the Development Environment**

```shell
docker-compose create
```

2. **Starting the Development Environment**

```shell
docker-compose start
```

3. **Stopping the Development Environment**

```shell
docker-compose stop
```

4. **Removing the Development Environment**

```shell
docker-compose down
```

## Application Operations

1. **Starting the Dev Server Application**

```shell
docker exec -it bibliotheca-node.js npm run dev
```

2. **Creating the Database Table**

```shell
docker exec -it bibliotheca-postgres psql -U bibliotheca -d bibliotheca -f /sql/schema.sql
```

3. **Seeding the Database Table**

```shell
docker exec -it bibliotheca-postgres psql -U bibliotheca -d bibliotheca -f /sql/seed.sql
```

4. **Executing Various Commands**

```shell
docker exec -it bibliotheca-node.js <command>
```

```shell
docker exec -it bibliotheca-postgres <command>
```
