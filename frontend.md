# Frontend

## Stack

- React
- TypeScript
- Vite
- Material UI
- React Router
- i18next / react-i18next

## Páginas implementadas

| Página | Estado | Inglés | Responsive |
|---|---|---|---|
| Home | Completado | Completado | Completado |
| Perfil | Completado | Completado | Completado |
| Perfil público | Completado | Completado | Completado |
| Dashboard | Completado | Completado | Completado |
| Ranking | Completado | Completado | Completado |
| Backlog | Completado | Pendiente parcial | Completado |
| Public Ranking | Completado | Completado | Completado |
| Public Backlog | Completado | Completado | Completado |
| Search | Completado | Completado | Completado |
| Game Details | Completado | Completado | Completado |
| Tier List | Completado | Completado | Completado |
| Login | Completado | Completado | Completado |
| Forgot Password | Completado | Pendiente parcial | Completado |
| Reset Password | Completado | Pendiente parcial | Completado |
| FAQ | Completado | Completado | Completado |
| About | Completado | Completado | Completado |
| Contact Us | Completado | Completado | Completado |
| Roadmap | Completado | Completado | Completado |
| Terms | Completado | Completado | Completado |
| Privacy | Completado | Completado | Completado |
| Username Settings | Completado | Completado | Completado |
| 404 | Completado | — | — |
| Moderación | Pendiente | — | — |

## Componentes y funcionalidades destacadas

- Navbar responsive.
- Footer.
- Dashboard.
- Componente de Tops.
- Login con Google.
- Switch español/inglés.
- Empty states con imágenes.
- Animaciones.
- Dropdown de Navbar.
- Modales de evaluación y alerta.
- Enlaces a redes sociales.
- Carruseles y layouts responsive.

## Perfil público

La navegación pública se organiza mediante rutas anidadas.

```text
/@username
/@username/ranking
/@username/backlog
/@username/tops
/@username/tier-lists
```

El layout del perfil público mantiene cabecera, avatar y navegación mientras cambia únicamente el contenido mediante rutas hijas.

## Internacionalización

La aplicación soporta español e inglés con i18next.

Estructura sugerida:

```text
src/i18n/
├── i18n.ts
└── locales/
    ├── es/
    │   ├── common.json
    │   ├── dashboard.json
    │   ├── login.json
    │   └── ...
    └── en/
        ├── common.json
        ├── dashboard.json
        ├── login.json
        └── ...
```

### Resolución de idioma

```text
Usuario autenticado
→ preferencia almacenada en BD

Usuario no autenticado
→ localStorage

Sin preferencia
→ idioma del navegador / fallback
```

## SEO

Actualmente se han trabajado:

- SEO general.
- `robots.txt`.
- `sitemap.xml`.
- Indexación en Google.

## Trabajo pendiente frontend

- Contenido destacado en perfil público.
- Gestión de caché.


