# Módulos funcionales

## Ranking

Permite al usuario administrar una colección calificada de videojuegos.

Funciones conocidas:

- Añadir juegos.
- Posición personal.
- Ratings por categorías.
- Promedio derivado.
- Horas jugadas.
- Completion status.
- Importar/exportar.
- Eliminación.
- Ranking público.
- Paginación implementada.

## Backlog

Lista independiente del ranking.

Estados principales:

- Pendiente.
- Jugando / en proceso.
- Terminado.

Funciones:

- Añadir/eliminar juegos.
- Cambiar estado.
- Importar/exportar.
- Backlog público.
- Empty states.

Pendiente:

- Filtros por fecha.

## Tops

Permite crear múltiples listas personales de juegos.

Características:

- Crear Top.
- Editar nombre/configuración.
- Agregar/eliminar juegos.
- Eliminar Top.
- Visibilidad pública por Top.
- Soporte de Tops públicos.

## Tier Lists

Permite organizar juegos por tiers.

Características:

- Crear/eliminar lista.
- Cambiar nombre.
- Gestionar items.
- Persistencia de posición.
- Visualización pública.

## Perfil público

El perfil público sirve como contenedor para los módulos compartidos del usuario.

```text
/@username
├── resumen
├── ranking
├── backlog
├── tops
└── tier lists
```

Incluye:

- Username público.
- Avatar.
- Navegación por secciones.
- Flags de visibilidad.

Pendiente registrado:

- Contenido destacado del perfil público.

## Dashboard

Panel principal después del login con accesos a los módulos principales.

Puede incorporar estadísticas como:

- Total de juegos en ranking.
- Pendientes del backlog.
- Tops creados.
- Tier list creadas.

Las estadísticas de usuario están registradas como trabajo pendiente.
