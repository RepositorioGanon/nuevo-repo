# hello-coolify

App mínima de Hello World en Node.js (sin dependencias) para probar despliegues en Coolify.

## Local

```bash
npm start
# http://localhost:3000
```

## Coolify

1. Sube este repo a GitHub/GitLab.
2. En Coolify: **New Resource → Public/Private Repository** y selecciona el repo.
3. Build Pack: **Dockerfile** (o Nixpacks, también funciona).
4. Port: **3000**.
5. Deploy.

Healthcheck disponible en `/health`.
