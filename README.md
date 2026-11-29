# msCalculEurikaDOA

A Java 17 microservices project with Eureka service discovery, a Spring Cloud Gateway, and MySQL. Docker Compose runs the complete application. GitHub Actions tests the services and publishes Docker images to Docker Hub after successful checks on `main`.

## Services and local URLs

| Service | Port | Example |
| --- | ---: | --- |
| Eureka registry | 8761 | <http://localhost:8761> |
| Calculator | 8084 | <http://localhost:8084/api/calcul/somme?a=2&b=3> |
| Statistics | 8083 | <http://localhost:8083/api/stats/moyenne?a=2&b=4> |
| API gateway | 8181 | <http://localhost:8181/actuator/health> |

Through the gateway:

- Calculator: <http://localhost:8181/calculatrice-service/api/calcul/somme?a=2&b=3>
- Statistics: <http://localhost:8181/calculstatistique-service/api/stats/moyenne?a=2&b=4>

## Requirements

- Git
- Java JDK 17
- Docker Desktop with the Linux container engine and Docker Compose v2
- A terminal (the commands below use Windows PowerShell)

Each service includes a Maven wrapper, so a separate Maven installation is not required.

## 1. Clone the repository

```powershell
git clone https://github.com/Houssein2eba/msCalculEurikaDOA.git
cd msCalculEurikaDOA
```

## 2. Run the services locally

This runs the Java services on your computer and uses a MySQL container for the database.

1. Start Docker Desktop and start MySQL from the repository root:

   ```powershell
   docker compose up -d mysql
   ```

2. Open four PowerShell terminals in the repository. Start Eureka first:

   ```powershell
   cd .\Eureka-Service
   .\mvnw.cmd spring-boot:run
   ```

3. In a second terminal, start the calculator. Its database settings match the MySQL container above:

   ```powershell
   cd .\Caculatrice-Service
   $env:DB_URL = "jdbc:mysql://localhost:3307/calculdb1?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true"
   $env:DB_USERNAME = "root"
   $env:DB_PASSWORD = "root"
   .\mvnw.cmd spring-boot:run
   ```

4. In a third terminal, start the statistics service:

   ```powershell
   cd .\CalculStatistique-Service
   .\mvnw.cmd spring-boot:run
   ```

5. In a fourth terminal, start the gateway:

   ```powershell
   cd .\Gateway-Service
   .\mvnw.cmd spring-boot:run
   ```

The services use `http://localhost:8761/eureka/` by default. Allow time for Eureka and the services to start and register before testing the gateway URLs above.

To stop the local Java services, press `Ctrl+C` in each terminal. Stop MySQL with:

```powershell
docker compose stop mysql
```

## 3. Run the complete application with Docker

From the repository root, with Docker Desktop running:

```powershell
docker compose up --build -d
docker compose ps
```

Open the service URLs listed above. To inspect logs:

```powershell
docker compose logs -f
```

Stop the stack and keep the MySQL data:

```powershell
docker compose down
```

To also delete the MySQL data volume and start with an empty database next time:

```powershell
docker compose down --volumes
```

Compose builds local images with a `dev` tag by default. No `.env` file is required for the default local setup.

## 4. CI/CD with GitHub Actions

The workflow in [.github/workflows/ci.yaml](.github/workflows/ci.yaml) uses GitHub-hosted `ubuntu-latest` runners; no local or self-hosted runner is needed.

- Pull requests targeting `main` run `mvn verify` for each service.
- Pushes to `main` run the same tests, then build and publish all four service images to Docker Hub.
- Published images use both a commit-specific tag (for example, `gateway-<commit-sha>`) and a moving `*-latest` tag.

To enable publishing, add `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` under **Repository Settings → Secrets and variables → Actions**. The token must have permission to push images. The workflow only publishes images; deploying them to a running server requires a deployment target and is not configured here.
