# Base de datos

## Motor y hosting

Cat Archive utiliza PostgreSQL. La base de datos fue migrada a Supabase y el backend accede a ella mediante conexión PostgreSQL.

## Entidades principales

| Tabla | Propósito |
|---|---|
| `users` | Usuarios, preferencias, privacidad y administración |
| `user_games` | Juegos del ranking/completados |
| `backlog_games` | Juegos del backlog |
| `tops` | Definición de Tops |
| `top_items` | Juegos incluidos en cada Top |
| `tier_lists` | Definición de Tier Lists |
| `tier_list_tiers` | Tiers de cada lista |
| `tier_list_items` | Elementos de Tier Lists |

## Usuarios

Campos relevantes conocidos:

| Campo | Uso |
|---|---|
| `id` | Identificador interno |
| `public_id` | UUID público estable |
| `username` | Identidad/nombre asociado a la cuenta |
| `profile_username` | Username público de Cat Archive |
| `profile_avatar_url` | Avatar público |
| `public_profile` | Switch maestro de privacidad |
| `ranking_public` | Visibilidad del ranking |
| `backlog_public` | Visibilidad del backlog |
| `email_notifications` | Preferencias de notificaciones |
| `marketing_emails` | Opt-in de marketing |
| `is_admin` | Rol administrativo |

## UUID público

La incorporación de `public_id` está marcada como completada. Su objetivo es disponer de un identificador estable que no dependa del username público.

## Estrategia de migraciones

Los cambios de esquema se versionan mediante migraciones SQL.

```text
backend/
└── migrations/
    ├── 001_initial_schema.sql
    ├── 002_...
    ├── 003_...
    └── ...
```

### Convención

1. Crear una nueva migración para cada cambio.
2. Ejecutarla localmente.
3. Probar backend/frontend.
4. Versionarla en Git.
5. Ejecutar el mismo SQL en producción.
6. No modificar migraciones ya aplicadas.

## Migración de base de datos

La migración de BD está registrada como completada en el inventario del proyecto.

## Consideraciones

- El backend debe mantener queries parametrizadas.
- Los cambios realizados desde interfaces visuales de Supabase deben reflejarse también en migraciones.
- Los identificadores internos no deberían exponerse innecesariamente en URLs públicas.
