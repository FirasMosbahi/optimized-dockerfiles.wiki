This page explains the best practices applied to all Dockerfiles.

## 🟦 1. Multi-Stage Builds

Multi-stage builds drastically reduce image size.

Example:
```Dockerfile
FROM node:20 AS builder
...
FROM nginx:alpine
COPY --from=builder ...
```

Benefits:

- Smaller final image

- No dev dependencies

- Better attack surface

- Faster CI/CD pipelines

---

## 🟦 2. Layer Caching

- The most stable layers go first:

- Install OS deps

- Install package manager deps

- Copy source code last

This speeds up rebuilds by 50–90%.

---

## 🟦 3. Use Alpine When Possible

Why Alpine:

- Lightweight

- Fast

- Secured

But avoid Alpine for:

- Python with heavy C libs

- Node projects needing glibc

- Java-heavy workloads

## 🟦 4. Add Healthchecks

- Example:

```Dockerfile
HEALTHCHECK --interval=30s --timeout=5s CMD curl -f http://localhost/ || exit 1
```

Kubernetes uses this for pod restarts.

---

## 🟦 5. Use .dockerignore

Reduces build context and improves security.

---

## 🟦 6. Expose Ports Explicitly

Improves readability and orchestration.

---

## 🟦 7. Include Nginx for Frontend Builds

- Vite/React/Angular/etc. should NOT be served via node preview.