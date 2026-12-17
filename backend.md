# Backend

## Stack

- Node.js
- Express
- TypeScript
- PostgreSQL
- Integraciones externas mediante servicios

## Organización conceptual

El backend separa responsabilidades entre rutas, controllers, services, repositories y middleware.

```text
Request
  ↓
Route
  ↓
Middleware
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
PostgreSQL
```

## Áreas implementadas

### Juegos

- Búsqueda de juegos.
- Detalles por IGDB ID.
- Integración con IGDB y Twitch.
- Mejora de búsqueda.
- Búsqueda en base de datos local.

### Ranking

- Crear ranking.
- Obtener ranking.
- Actualizar posiciones.
- Actualizar rating.
- Importar/exportar en formato json.
- Eliminar juegos.
- Ranking público.
- Paginación de ranking.

### Backlog

- Añadir juego en backlog.
- Obtener backlog.
- Cambiar estado.
- Eliminar juego del backlog.
- Importar/exportar en formato json.
- Backlog público.

### Tops

- Crear Top.
- Obtener Tops.
- Actualizar nombre/configuración.
- Obtener Top individual.
- Agregar/eliminar items.
- Eliminar Top.
- Endpoints públicos.

### Tier List

- Crear Tier List.
- Listar Tier List.
- Cambiar nombre.
- Obtener por ID.
- Eliminar.
- Crear/eliminar/actualizar items.
- Endpoints públicos.

### Perfil y preferencias

- Visibilidad de ranking.
- Visibilidad de backlog.
- Preferencias de email.
- Perfil público.
- Preferencia de idioma planificada parcialmente.

### Email

- Contacto.
- Recuperación de contraseña.
- Verificación y correos transaccionales.
- Anuncios por email/broadcasts en pausa o evolución.

## Middleware

| Middleware / función | Estado |
|---|---|
| Configuración de cookies | Completado |
| Sesión | Completado |
| Optional auth | Completado |
| Rate limit | Completado |
| Límite para email de contacto | Completado |
| JSON body limit | Completado |

