# API REST

Este documento refleja el inventario actual registrado para Cat Archive. Algunos paths pueden requerir reconciliación con la implementación más reciente antes de considerarlos contrato definitivo.

## Games / Ranking

| Método | Endpoint | Función | Estado |
|---|---|---|---|
| GET | `/games/search` | Buscar juegos | Completado |
| GET | `/games/:igdbId` | Detalles de juego | Completado |
| POST | `/user-games` | Añadir juego | Completado |
| GET | `/user-games` | Obtener juegos | Completado |
| PATCH | `/user-games/:id/position` | Actualizar posición | Completado |
| PATCH | `/user-games/:id/ratings` | Actualizar ratings | Completado |
| GET | `/user-games/export` | Exportar ranking | Completado |
| POST | `/user-games/import` | Importar ranking | Completado |
| DELETE | `/user-games/:id` | Eliminar juego | Completado |
| POST | `/ranking` | Crear ranking | Completado |
| GET | `/ranking` | Listar rankings | Completado |
| GET | `/ranking/:id` | Obtener ranking | Completado |
| PATCH | `/ranking/:id` | Actualizar ranking | Completado |
| GET | `/public/ranking/:publicId` | Ranking público | Completado |

## Backlog

| Método | Endpoint | Función | Estado |
|---|---|---|---|
| POST | `/backlog` | Añadir juego | Completado |
| GET | `/backlog` | Obtener backlog | Completado |
| PATCH | `/backlog/:id/status` | Cambiar estado | Completado |
| DELETE | `/backlog/:id` | Eliminar juego | Completado |
| GET | `/backlog/export` | Exportar backlog | Completado |
| POST | `/backlog/import` | Importar backlog | Completado |
| GET | `/public/backlog/:publicId` | Backlog público | Completado |

## Tier Lists

| Método | Endpoint | Función | Estado |
|---|---|---|---|
| POST | `/tierlist` | Crear tier list | Completado |
| GET | `/tierlist` | Listar tier lists | Completado |
| PATCH | `/tierlist/:id` | Cambiar nombre | Completado |
| GET | `/tierlist/:id` | Obtener tier list | Completado |
| DELETE | `/tierlist/:id` | Eliminar tier list | Completado |
| POST | `/tierlist/:tierListId/items` | Crear item | Completado |
| DELETE | `/tierlist/:tierListId/$$/:itemId` | Eliminar item | Completado |
| PATCH | `/tierlist/:tierListId/$$/:itemId` | Actualizar item | Completado |
| GET | `/tierlist/public/:publicId` | Tier lists públicas | Completado |
| GET | `/tierlist/public/:publicId/:tierlistId` | Tier list pública individual | Completado |

> Nota: los paths con `$$` aparecen así en el inventario original y deben verificarse contra el router real.

## Tops

| Método | Endpoint | Función | Estado |
|---|---|---|---|
| POST | `/tops` | Crear Top | Completado |
| GET | `/tops` | Listar Tops | Completado |
| PATCH | `/tops/:id` | Actualizar Top | Completado |
| GET | `/tops/:id` | Obtener Top | Completado |
| POST | `/tops/:id/items` | Agregar item | Completado |
| DELETE | `/tops/:id/items/:itemId` | Eliminar item | Completado |
| DELETE | `/tops/:id` | Eliminar Top | Completado |
| GET | `/public/:publicId/:topId` | Top público | Completado |
| GET | `/public/:publicId` | Tops públicos del usuario | Completado |

## Auth

| Método | Endpoint | Función | Estado |
|---|---|---|---|
| POST | `/auth/google` | Login Google | Completado |
| POST | `/auth/login` | Login / creación según implementación | Completado |
| POST | `/auth/logout` | Logout | Completado |
| GET | `/auth/me` | Usuario actual | Completado |
| DELETE | `/auth/:id` | Eliminar cuenta | Completado |
| POST | `/auth/forgot-password` | Solicitar recuperación | Completado |
| POST | `/auth/reset-password` | Reset password | Completado |
| POST | `/auth/change-password` | Cambiar password | Completado |

## Perfil y preferencias

| Método | Endpoint | Función | Estado |
|---|---|---|---|
| PATCH | `/profile/ranking-visibility` | Cambiar visibilidad ranking | Completado |
| GET | `/profile/ranking-visibility` | Obtener visibilidad ranking | Completado |
| PATCH | `/profile/backlog-visibility` | Cambiar visibilidad backlog | Completado |
| GET | `/profile/backlog-visibility` | Obtener visibilidad backlog | Completado |
| PATCH | `/profile/email-preferences` | Actualizar preferencias email | Completado |
| GET | `/profile/email-preferences` | Obtener preferencias email | Completado |
| GET | `/pprofile` | Obtener perfil público/configuración | Completado |
| PATCH | `/pprofile` | Actualizar perfil público | Completado |
| GET | `/profile/language-preferences` | Obtener idioma | Pendiente |
| PATCH | `/profile/language-preferences` | Actualizar idioma | Pendiente |

## Otros

| Método | Endpoint | Función | Estado |
|---|---|---|---|
| GET | `/home` | Datos de Home | Completado |
| POST | `/contact` | Enviar mensaje de contacto | Completado |
