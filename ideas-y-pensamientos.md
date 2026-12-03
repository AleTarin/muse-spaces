# Especificación — Ideas y Pensamientos

> Documento de replicación. Pásale este archivo completo a otro Muse (o úsalo como prompt) para recrear este espacio en otro entorno, con la misma estructura y funciones, pero **sin datos**: el espacio nuevo debe empezar vacío, con los datos propios de quien lo cree.

- **Nombre en el entorno:** Baúl de ideas
- **Slug:** `ideas-y-pensamientos`
- **Tipo:** Aplicación interactiva (espacio / space), no página estática
- **Fecha de creación:** 3 de diciembre de 2026
- **Propósito:** Guardar y organizar ideas y pensamientos personales

![Icono del espacio](.src/media/ideas-icono.webp)

## Imágenes

### Vista móvil

![Vista móvil de Ideas y Pensamientos](.src/media/ideas-vista-movil.png)

### Vista de escritorio

![Vista de escritorio de Ideas y Pensamientos](.src/media/ideas-vista-escritorio.png)

## Qué debe hacer

El usuario captura ideas rápido, las organiza y las vuelve a encontrar sin fricción. No es un espacio para publicar ni compartir: es un cuaderno personal de captura y organización.

Funciones obligatorias:

- **Captura rápida** de una idea, con su fecha de creación visible al escribirla y guardada en cada tarjeta como «Creada el …».
- **Categorías y etiquetas** en cada idea.
- **Búsqueda** por texto y **filtrado** por categoría, por fecha de creación y por fecha meta.
- **Fijar (pin)** ideas importantes, **editarlas**, **archivarlas** y eliminarlas.
- **Sección diaria para revisitar** una idea guardada.
- **Día y hora meta (opcional)** por idea, como fecha límite / objetivo.
- Orden y vistas para trabajar con muchas ideas sin perder las importantes.

## Diseño — regla general para todos los espacios

**Usar Material Design al generar espacios.** En este espacio, concretamente:

- Material Design 3, minimalista, con **tema de colores pastel**.
- Tipografía Roboto.
- Componentes filled / tonal / outlined, botones tipo píldora, barra de búsqueda, control segmentado para cambiar de vista y elevación suave en lugar de bordes pesados.
- Radios grandes, de 24 a 28 px.
- Paleta tonal pastel: lavanda como color primario / contenedor primario, y chips pastel rosa, cielo, menta, durazno y amarillo según categoría y según estado de la fecha meta.
- Modo claro y oscuro según la preferencia del sistema.

## Modelo de datos

Una sola tabla principal, `ideas`:

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Entero, clave primaria | Autoincremental |
| `title` | Texto | Por defecto vacío |
| `body` | Texto | Contenido de la idea, obligatorio |
| `category` | Texto | Por defecto `Sin categoría` |
| `tags` | Texto | Etiquetas separadas por comas |
| `pinned` | Entero 0/1 | Por defecto 0 |
| `archived` | Entero 0/1 | Por defecto 0 |
| `created_at` | Timestamp | Instante de creación |
| `updated_at` | Timestamp | Última edición |
| `due_at` | Timestamp, nullable | Día y hora meta; `null` si no tiene meta |

Reglas de datos:

- Sin refresco programado ni fuentes externas: los datos solo cambian cuando el usuario crea, edita, fija, archiva o borra.
- Orden por defecto: fijadas primero, luego las más recientes por actualización.
- Fechas de creación y actualización se muestran en la zona horaria local de quien lo ve. La fecha meta es la que elige el usuario y nunca se infiere.
- **No sembrar ideas de ejemplo** como si fueran del usuario. El espacio empieza vacío, con un estado vacío claro y el formulario de captura rápida.

## Categorías

Categorías base:

- Sin categoría
- Personal
- Trabajo
- Proyecto
- Creatividad
- Reflexión
- Aprendizaje
- Negocio
- Salud
- Otro

Si una idea usa una categoría distinta, esa categoría se suma a la lista de filtros disponibles.

## Interfaz y comportamiento

### Captura y edición

- Formulario de captura rápida, expandible a título, categoría, etiquetas y fecha meta.
- Campo de fecha y hora meta con selector `datetime-local`, opcional.
- Al editar, se precargan título, cuerpo, categoría, etiquetas y fecha meta de la idea.
- Borrado con confirmación.

### Vistas, búsqueda y filtros

- Vistas: **Todas**, **Fijadas** y **Archivadas**.
- Filtro por categoría: Todas o una categoría concreta.
- Filtro por fecha de creación: un día concreto.
- Filtro por meta: todas, con meta, sin meta, vencidas, hoy, próximas.
- Orden: recientes, antiguas, título o meta (por fecha meta, las sin meta al final).
- La búsqueda recorre título, cuerpo, categoría, etiquetas y las fechas formateadas de creación y de meta.
- Contadores visibles: ideas por categoría, con meta, vencidas y archivadas.

### Estado de la fecha meta

| Estado | Cuándo |
|---|---|
| Vencida | La fecha meta ya pasó y no es hoy |
| Hoy | La fecha meta es hoy |
| Pronto | Faltan 7 días o menos |

### Revisita diaria

- Una sección diaria elige una idea activa (no archivada) para volver a verla ese día. La elección es estable durante el mismo día.

## Lo que no debe incluir

- Feeds externos de inspiración o frases.
- Publicación o compartición social.
- Datos de ejemplo presentados como ideas reales del usuario.

## Texto listo para replicar este espacio

```text
Crea un espacio interactivo llamado "Ideas y Pensamientos" (nombre visible: "Baúl de ideas"), con Material Design 3 minimalista y tema de colores pastel (Roboto, lavanda como primario, chips pastel por categoría, radios de 24-28 px, modo claro y oscuro).

Es un cuaderno personal para guardar y organizar mis ideas, no para publicar. Debe permitir: captura rápida mostrando la fecha de creación y guardándola en cada tarjeta; título opcional, categoría y etiquetas; fijar, editar, archivar y borrar ideas; búsqueda por texto; filtros por categoría, por fecha de creación y por fecha meta; vistas Todas / Fijadas / Archivadas; orden por recientes, antiguas, título o meta; día y hora meta opcional por idea con estados vencida / hoy / próximos 7 días; y una sección diaria que revisita una idea guardada.

Categorías base: Sin categoría, Personal, Trabajo, Proyecto, Creatividad, Reflexión, Aprendizaje, Negocio, Salud, Otro.

Datos: tabla ideas con id, title, body, category, tags, pinned, archived, created_at, updated_at y due_at nullable. Empieza vacío, sin ideas de ejemplo.
```
