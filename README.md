# stockyqr
Inventario con QR: Android app + API REST (Spring Boot) + PostgreSQL + Docker.
# StockyQR

Inventario con QR: app Android + API REST para gestionar items, ubicaciones y stock.

## Objetivo
Crear un mini producto full-stack para portfolio, fácil de probar y bien documentado.

## Funcionalidades (MVP)
- CRUD de items y ubicaciones
- Actualización de stock (entrada/salida)
- Escaneo de QR en Android para abrir un item
- API REST documentada con Swagger/OpenAPI

## Tecnologías (plan)
- Android: Kotlin + Jetpack Compose + Room
- Backend: Spring Boot (REST) + PostgreSQL
- Infra: Docker Compose + GitHub Actions (CI)

## Cómo ejecutar (próximamente)
`docker compose up` (API + DB)

## Roadmap
- [ ] Backend base + Swagger
- [ ] Docker Compose (PostgreSQL)
- [ ] Endpoints /items y /locations
- [ ] App Android (lista + detalle)
- [ ] Escáner QR
- [ ] Release demo
