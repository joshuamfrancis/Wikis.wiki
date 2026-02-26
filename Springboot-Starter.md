Here's a practical task list to build this end-to-end:

**Phase 1: Project Setup**
1. Install VS Code extensions: Spring Boot Extension Pack, Java Extension Pack, Docker, GitLens
2. Generate a Spring Boot project via [[start.spring.io](https://start.spring.io/)](https://start.spring.io) with dependencies: Spring Web, Spring Security, OAuth2 Resource Server, Spring Data JPA, H2 (or PostgreSQL), Actuator
3. Initialize a Git repo, create a GitHub repository, push initial commit
4. Set up a `.gitignore` for Java/Maven/Gradle

**Phase 2: Build the API**
5. Create a simple domain model (e.g., `Task` or `Product` entity)
6. Build a REST controller with CRUD endpoints (`GET`, `POST`, `PUT`, `DELETE`)
7. Add a service layer and repository (Spring Data JPA)
8. Test endpoints with the VS Code REST Client extension or Postman

**Phase 3: JWT Issuer — Use Keycloak**
9. Run **Keycloak** as your open-source JWT issuer (it's the most widely used, production-grade option):
   ```bash
   docker run -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:latest start-dev
   ```
10. Create a realm, a client (for your Spring Boot app), and a test user in the Keycloak admin console
11. Obtain a JWT token via Keycloak's token endpoint using `curl` or Postman:
    ```
    POST http://localhost:8080/realms/{realm}/protocol/openid-connect/token
    ```

**Phase 4: Secure the API with Spring Security + JWT**
12. Configure Spring Boot as an OAuth2 Resource Server in `application.yml`:
    ```yaml
    spring:
      security:
        oauth2:
          resourceserver:
            jwt:
              issuer-uri: http://localhost:8080/realms/{your-realm}
    ```
13. Write a `SecurityFilterChain` bean to define which endpoints are public vs. protected
14. Implement role-based access control by mapping Keycloak roles from JWT claims
15. Test protected endpoints by passing the `Authorization: Bearer <token>` header

**Phase 5: Dockerize the Application**
16. Create a multi-stage `Dockerfile` for your Spring Boot app:
    ```dockerfile
    FROM eclipse-temurin:21-jdk AS build
    WORKDIR /app
    COPY . .
    RUN ./mvnw package -DskipTests

    FROM eclipse-temurin:21-jre
    COPY --from=build /app/target/*.jar app.jar
    ENTRYPOINT ["java", "-jar", "app.jar"]
    ```
17. Create a `docker-compose.yml` with your app + Keycloak (and optionally PostgreSQL)
18. Build and run locally: `docker compose up --build`
19. Test the full flow end-to-end in containers

**Phase 6: GitHub & CI/CD Pipeline**
20. Set up a branching strategy (e.g., `main`, `develop`, feature branches)
21. Create a `.github/workflows/ci.yml` GitHub Actions pipeline:
    - **Build stage**: Compile, run unit tests
    - **Docker stage**: Build Docker image, tag with commit SHA
    - **Push stage**: Push image to GitHub Container Registry (`ghcr.io`) or Docker Hub
22. Add secrets in GitHub repo settings for registry credentials
23. (Optional) Add a **deploy stage** that deploys to your target runtime

**Phase 7: Deploy to a Container Runtime**
24. Pick a runtime — options for learning:
    - **Local**: Docker Compose or Minikube (Kubernetes)
    - **Cloud free tiers**: Google Cloud Run, Azure Container Apps, or AWS App Runner
25. Write deployment config (Kubernetes manifests or cloud CLI commands)
26. Trigger deployment from the CI/CD pipeline on merge to `main`

**Phase 8: Polish & Extras**
27. Add integration tests that start the Spring context and validate security
28. Add Swagger/OpenAPI docs (`springdoc-openapi`)
29. Add health checks and readiness probes via Spring Actuator
30. Add environment-based config using Spring Profiles (`dev`, `prod`)

**Other open-source JWT issuer alternatives to Keycloak** (if you want something lighter):
- **Authelia** — lightweight, simpler to configure
- **Ory Hydra** — OAuth2/OIDC server, very lean
- **Dex** — CNCF project, good for Kubernetes-native setups

I'd recommend **Keycloak** for this exercise since it has the richest ecosystem, extensive Spring Boot integration docs, and is the most common in enterprise Java environments.