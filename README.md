# ICEPLAY

Plataforma web para organizar torneos multideportivos y compartir calendarios, resultados y tablas de posiciones. Los organizadores gestionan el campeonato desde un panel y el público sigue los partidos desde una página compartible.

**[Ver ICEPLAY en producción](https://iceplay.pro/) · [Explorar los campeonatos](https://iceplay.pro/matches)**

## Qué puedes ver

| Organizadores | Jugadores y seguidores |
| --- | --- |
| Gestión de equipos, fases, partidos y resultados. | Horarios, marcadores, posiciones y estadísticas del torneo. |
| Automatización de calendarios y cruces. | Una página pública por campeonato para consultar y compartir. |

Desarrollé ICEPLAY en equipo. Implementé la búsqueda de campeonatos, equipos y jugadores desde el autocompletado en Angular hasta la API REST, y administro el servidor privado donde desplegué la plataforma con Docker Compose. La versión desplegada usa Angular, TypeScript, Node.js, Express y PostgreSQL.

## Código de este repositorio

Este repositorio conserva un **prototipo inicial**. Incluye un frontend en Angular 21 con Material y Tailwind y un backend de desarrollo en Express y MongoDB.

- [Rutas públicas del frontend](src/app/app.routes.ts) para explorar partidos y acceder al panel.
- [Rutas del panel de administración](src/app/features/admin/admin.routes.ts) para campeonatos, equipos, jugadores y calendario.
- [Backend del prototipo](backend/src) con los servicios y las rutas del entorno de desarrollo.

## Ejecutar el frontend del prototipo

Desde la raíz y con una versión de Node.js compatible con Angular 21:

```bash
npm ci
npm start
```

Abre [http://localhost:4200](http://localhost:4200). Las pantallas que consultan datos de la API requieren el backend del prototipo en el puerto 3000. También puedes ejecutar `npm run build` para compilar el frontend o `npm test` para abrir el ejecutor de pruebas.
