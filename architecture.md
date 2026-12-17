# Arquitectura

## Vista general

Cat Archive utiliza una arquitectura cliente-servidor con frontend y backend desplegados de forma independiente.

```mermaid
flowchart TD
    A[React + TypeScript + MUI] -->|HTTPS / REST| B[Node.js + Express + TypeScript]
    B --> C[(PostgreSQL / Supabase)]
    B --> D[IGDB API]
    B --> E[Twitch]
    B --> F[Resend]
    A --> G[Google OAuth]
```

## Responsabilidades

### Frontend

- Renderizado de páginas y navegación.
- Gestión del estado de sesión.
- Formularios y validaciones de UX.
- Visualización de ranking, backlog, tops y tier lists.
- Perfil público y navegación por módulos públicos.
- Internacionalización español/inglés.
- Responsive design.

### Backend

- API REST.
- Autenticación y sesiones.
- Autorización por usuario y por rol.
- Acceso a PostgreSQL.
- Integración con IGDB/Twitch.
- Envío de emails mediante Resend.
- Validación de visibilidad pública.
- Rate limiting y middleware de seguridad.

### Base de datos

- Usuarios y preferencias.
- Ranking y juegos del usuario.
- Backlog.
- Tops y sus elementos.
- Tier lists, tiers e items.
- Flags de privacidad y administración.

## Identidad pública

El sistema diferencia entre la identidad interna y la identidad pública del usuario.

```text
Usuario
├── id interno
├── public_id estable
├── username / identidad de cuenta
└── profile_username público
```

El `profile_username` se utiliza para URLs amigables, mientras que `public_id` puede mantenerse como identificador técnico estable para operaciones internas o endpoints existentes.

## Visibilidad pública

La privacidad sigue un modelo de switch maestro más permisos por módulo.

```text
public_profile = false
→ nada del perfil es público

public_profile = true
→ se aplican los permisos individuales
   ├── ranking_public
   ├── backlog_public
   ├── top.is_public
   └── tier list pública
```
