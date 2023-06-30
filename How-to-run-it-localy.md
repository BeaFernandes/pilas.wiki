Welcome to pilas! We're glad you are interested to try it.

## How to run it localy

First, you need to clone this repository

```bash
git clone https://github.com/BeaFernandes/pilas.git
```

### Setup dependencies for dev

- **Nodejs:** it's recommended to install via NVM ([https://github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm))

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash

nvm install --lts

corepack enable
```

- **Postgres database:** feel free to use any method to setup your database, this project has a pre-configured file `docker-compose.yml` if you use docker compose:

```bash
docker compose -f docker-compose.yml up -d
```

**Tip:** database connection string can be found in `docker-compose-production.yml`, just add it to your `.env`.

### Setup .env

Create a copy of `.env.example` as `.env` and change the required environment variables.

### Run in development mode

To update dependencies:

```bash
yarn
```

To run migrations:

```bash
npx prisma migrate deploy
```

To run development server:

```bash
yarn dev
```

Open [http://localhost:3000](http://localhost:3000).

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