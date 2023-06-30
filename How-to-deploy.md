Welcome to pilas! We're glad you are interested to try it.

## How to deploy

First, you need to clone this repository

```bash
git clone https://github.com/BeaFernandes/pilas.git
```

### Setup dependencies for production

- **Nodejs:** it's recommended to install via NVM ([https://github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm))

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash

nvm install --lts

corepack enable
```

- **Postgres database:** feel free to use any method to setup your database, this project has a pre-configured file `docker-compose-production.yml` if you use docker compose:

```bash
docker compose -f docker-compose-production.yml up -d
```

**Tip:** database connection string can be found in `docker-compose-production.yml`, just add it to your `.env`.

### Setup .env

Create a copy of `.env.example` as `.env` and change the required environment variables.

### Setup seeds

This project contains two seed files, for dev (`seed.ts`) and production (`seed-production.ts`).

To run production seeds, go to `package.json` and change the seed file to `seed-production.ts`. It will look like this:

```bash
"prisma": {
   "seed": "ts-node --compiler-options {\"module\":\"CommonJS\"} prisma/seed-production.ts"
 },
```

### Deploy the application

To update dependencies:

```bash
yarn
```

To run migrations:

```bash
npx prisma migrate deploy
```

To run server:

```bash
yarn build
```

Open [http://localhost:3000](http://localhost:3000) to see it localy, or publish it!

## Useful commands

### Prisma

Prisma studio: this opens a graphical UI for database management (you can also use adminer if running db with docker compose).

```bash
npx prisma studio
```

Running seeds only, although migrate will run it too.

```bash
npx prisma db seed
```

Reset database: it will erase everything.

```bash
npx prisma migrate reset
```