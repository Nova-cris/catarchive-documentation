# Integraciones y despliegue

## IGDB

Cat Archive utiliza IGDB para obtener información de videojuegos.

Funciones relacionadas:

- Búsqueda.
- Detalles de juego.
- Datos usados en ranking, backlog, tops y tier lists.

## Twitch

Twitch se utiliza como parte de la autenticación necesaria para consumir IGDB.

## Google OAuth

La aplicación soporta inicio de sesión mediante Google OAuth.

Consideraciones de producción:

- Mantener registrados los JavaScript origins correctos.
- Configurar `VITE_GOOGLE_CLIENT_ID` antes del build del frontend.
- Mantener secretos únicamente en backend cuando corresponda.

## Resend

Resend se utiliza para:

- Contact Us.
- Recuperación de contraseña.
- Verificación de cuenta / emails transaccionales.
- Preferencias de email.
- Broadcasts/anuncios, actualmente en evolución o pausa.

## Supabase

Supabase aloja PostgreSQL.

La aplicación no depende de Supabase como frontend directo para el acceso de dominio principal: Express continúa actuando como capa de autorización y acceso a datos.

## Render

### Frontend

- Static Site.
- Build mediante Vite/TypeScript.
- Output `dist`.

### Backend

- Web Service.
- Build TypeScript.
- Ejecución de `dist`.

## Variables de entorno relevantes

Ejemplos de variables:

```text
DATABASE_URL
JWT_SECRET
VITE_API_URL
VITE_GOOGLE_CLIENT_ID
RESEND_API_KEY
EMAIL_FROM
CONTACT_EMAIL
PUBLIC_APP_URL
FRONTEND_URL
```

No deben documentarse sus valores reales.

## Cookies y CORS

Como frontend y backend pueden vivir en orígenes distintos, producción requiere configuración coherente de:

- CORS con credentials.
- Cookies seguras.
- SameSite apropiado para cross-origin.
- Orígenes de producción exactos.
