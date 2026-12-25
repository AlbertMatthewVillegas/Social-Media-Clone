# Social-Media-Study

A full-stack social media study project with an Angular client and a Spring Boot server.

## Stack

- **Frontend:** Angular 22, TypeScript, Tailwind CSS
- **Backend:** Spring Boot 4.2.1, Spring Data JPA, Spring Security
- **Database:** PostgreSQL 18
- **Java:** 17
- **Package manager:** npm

## Prerequisites

Install the following tools:

- Java Development Kit (JDK) 17
- Node.js 20.19 or newer
- npm
- Docker Desktop or Docker Engine with Docker Compose

Verify the tools with:

```bash
java -version
node --version
npm --version
docker --version
docker compose version
```

## Configure the environment

Create a `.env` file in the project root:

```dotenv
POSTGRES_USER=postgres
POSTGRES_PASSWORD=change-me
POSTGRES_DB=social_media
```

Use secure credentials for any shared or production environment. The `.env` file is ignored by Git.

## Start PostgreSQL

From the project root, run:

```bash
docker compose up -d postgres
docker compose ps
```

PostgreSQL will be available on `localhost:5432`. Data is stored in the `postgres_data` Docker volume.

To stop PostgreSQL while preserving the data:

```bash
docker compose stop postgres
```

To stop it and remove the containers and network:

```bash
docker compose down
```

## Start the backend

Open a terminal in the project root and run:

```bash
cd server
./mvnw spring-boot:run
```

On Windows:

```powershell
cd server
mvnw.cmd spring-boot:run
```

The backend runs at `http://localhost:8080`. Springdoc OpenAPI should be available at `http://localhost:8080/swagger-ui/index.html` once the server is started.

## Start the frontend

Open a second terminal in the project root:

```bash
cd client
npm install
npm start
```

The Angular development server runs at `http://localhost:4200/`.

## Running tests

Backend tests:

```bash
cd server
./mvnw test
```

Frontend tests:

```bash
cd client
npm test
```

## Building

Build the Angular client:

```bash
cd client
npm run build
```

The browser and SSR build output is written to `client/dist/`.

Build the Spring Boot application:

```bash
cd server
./mvnw clean package
```

The packaged JAR is written to `server/target/`.

## Project structure

```text
Social-Media-Study/
├── client/                 Angular application
├── server/                 Spring Boot application
├── docker-compose.yml      PostgreSQL service
├── .env                    Local database configuration (ignored by Git)
└── README.md
```

