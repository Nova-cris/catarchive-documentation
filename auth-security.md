# Autenticación y seguridad

## Autenticación

Cat Archive dispone de varios flujos de autenticación:

- Google OAuth.
- Email y contraseña.
- Recuperación de contraseña.
- Reset de contraseña.
- Cambio de contraseña.
- Cierre de sesión.
- Consulta de usuario actual mediante `/auth/me`.

## Sesión

El backend utiliza middleware de sesión y configuración de cookies. El frontend consulta la sesión para conocer el usuario actual y sus permisos.

## Roles

Existe soporte para administración mediante `is_admin`.

La seguridad se aplica en dos niveles:

```text
Frontend
→ Oculta opciones administrativas

Backend
→ Middleware de autenticación/autorización
→ Protección real del recurso
```

Ocultar una opción en frontend no sustituye la autorización del backend.

## Controles registrados como completados

| Control | Estado |
|---|---|
| IDOR | Completado |
| SQL Injection prevention | Completado |
| Mass assignment | Completado |
| Rate limit | Completado |
| Validaciones de límite | Completado |
| CSRF | Completado |
| CORS | Completado |
| XSS | Completado |
| Bcrypt | Completado |
| Auth bypass | Completado |
| JWT | Completado |


## Reglas recomendadas para recursos públicos

Para evitar revelar existencia de recursos privados, los endpoints públicos deberían preferir `404` cuando el recurso no está disponible públicamente.

Ejemplo conceptual:

```text
public_profile = false
→ 404

public_profile = true
backlog_public = false
→ 404

public_profile = true
backlog_public = true
→ 200
```

## Secretos

Nunca deben almacenarse en frontend ni documentación pública:

- `DATABASE_URL`
- `JWT_SECRET`
- `RESEND_API_KEY`
- secretos OAuth
- claves privadas o service-role keys
