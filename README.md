# Task Manager API

A minimal Spring Boot + MySQL REST API used as a sandbox for practising DevOps / SRE tooling
(GitHub, CI/CD, Docker, Kubernetes, Terraform, Prometheus, Grafana, ...).

## Tech stack
Java 17, Spring Boot 3.3, Spring Data JPA, MySQL (H2 for quick local runs), Actuator, Maven.

## Run locally

### With H2 (no database needed, in-memory)
```bash
mvn spring-boot:run -Dspring-boot.run.profiles=h2
```
H2 console: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:mem:task_db`, user `sa`, empty password)

### With MySQL
```bash
mvn spring-boot:run
```
Configure via environment variables (defaults in brackets):
`DB_HOST` [localhost], `DB_PORT` [3306], `DB_NAME` [task_db], `DB_USER` [root], `DB_PASSWORD` [root]

## API
| Method | Path | Description |
|---|---|---|
| GET | `/api/tasks` | List all tasks |
| GET | `/api/tasks/{id}` | Get one task |
| POST | `/api/tasks` | Create a task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |

```bash
curl -X POST http://localhost:8080/api/tasks -H "Content-Type: application/json" \
  -d '{"title":"Learn Kubernetes","completed":false}'
curl http://localhost:8080/api/tasks
```

## Health and metrics
- `/actuator/health`
- `/actuator/metrics`

## Contributing
We use **GitHub Flow**: branch from `main`, open a pull request, get a review and green checks, then squash-merge.

- Branch names: `feature/...`, `fix/...`, `chore/...`
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:`, `fix:`, `chore:`, `docs:`
