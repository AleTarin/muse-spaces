# Especificación — Rutina de Gimnasio

> Documento de replicación. Pásale este archivo completo a otro Muse (o úsalo como prompt) para recrear este espacio en otro entorno, con la misma estructura y funciones, pero **sin el historial personal**: las sesiones y la gráfica deben empezar vacías y llenarse con el registro real de quien lo use.

- **Nombre:** Rutina de Gimnasio
- **Slug:** `rutina-de-gimnasio`
- **Tipo:** Aplicación interactiva (espacio / space), no página estática
- **Fecha de creación:** 3 de diciembre de 2026
- **Fuente de la rutina:** `rutina_final.xlsx`, buscado en el Drive del usuario
- **Alcance:** Solo entrenar y registrar. Sin sección de nutrición.

![Icono del espacio](.src/media/rutina-icono.webp)

## Imágenes

### Vista móvil

![Vista móvil de Rutina de Gimnasio](.src/media/rutina-vista-movil.png)

### Vista de escritorio

![Vista de escritorio de Rutina de Gimnasio](.src/media/rutina-vista-escritorio.png)

### Estado anterior: variantes con botones

Captura aportada por el usuario. Así se veían las variantes como botones antes de pasarlas a selector.

![Variantes con botones, estado anterior](.src/media/rutina-botones-original.jpg)

### Variantes apiladas antes del selector desplegable

Captura aportada por el usuario, con el músculo visible por ejercicio.

![Variantes apiladas y músculo por ejercicio](.src/media/rutina-selector-variantes.jpg)

## Diseño — regla general para todos los espacios

**Usar Material Design al generar espacios.** En este espacio, concretamente:

- Material Design 3, minimalista, con **tema de colores pastel** y tipografía Roboto.
- Lavanda como color primario (`#6750A4` en claro, `#D0BCFF` en oscuro), radios de unos 20 px y elevación suave.
- Modo claro y oscuro según la preferencia del sistema.
- **Todos los elementos en una misma columna**, a ancho completo, pensados para usarse en el móvil en pleno entrenamiento.
- Colores pastel por bloque, tomados de la hoja Guía del Excel: Movilidad amarillo, Fuerza azul, Adorno verde, Cardio verde agua y Finisher salmón.

## Estructura general

Cuatro pestañas:

| Pestaña | Para qué |
|---|---|
| Entrenar | Entrenar y registrar la sesión de hoy |
| Progreso | Historial, última sesión y gráfica de progreso |
| Rutina | Ver y editar la rutina |
| Configuración | Preferencia de equipo y metodología editable |

## La rutina: rotación Upper / Lower sin días fijos

Las rutinas **no van atadas a un día de la semana**. Son 4 sesiones que se alternan en rotación, descansando entre sesiones según recuperación:

**Upper A → Lower A → Upper B → Lower B → vuelve a Upper A**

| Sesión | Tren | Énfasis |
|---|---|---|
| Upper A | Superior | Pecho y espalda — empuje y tracción horizontal |
| Lower A | Inferior | Pierna |
| Upper B | Superior | Dorsal y hombro — tracción y empuje vertical |
| Lower B | Inferior | Glúteo |

- Entrenar preselecciona la sesión que sigue en la rotación después de la última registrada y la marca como **«Siguiente»**.
- La interfaz no debe mostrar etiquetas de día fijo («lunes», «martes»…).

### Contenido importado del Excel

- 31 ejercicios en total: Upper A 8, Lower A 7, Upper B 8 y Lower B 8.
- Hojas del Excel: 4 de entrenamiento (Upper A, Lower A, Upper B, Lower B), más Metodología, Nutrición y Guía. Solo se importan las 4 de entrenamiento; Nutrición queda fuera por alcance.
- Bloques por sesión: Movilidad, Fuerza (60 min), Adorno (30-35 min) y Cardio solo en Upper.
- Cardio, como referencia y no como ejercicio registrable: Upper A, intervalos (~20 min: calentamiento 5, intervalo ×5 de 1 min, recuperación ×5 de 1 min, enfriamiento 5); Upper B, Zona 2 (~30 min: 5 + 20 + 5).
- Cada fila del Excel trae: patrón / ejercicio, 4 variantes, músculo, Series × Reps, notas y un enlace de búsqueda de YouTube por variante, que se copia tal cual.

## Cada ejercicio

- Nombre / patrón (por ejemplo, Tracción Horiz, Empuje Horiz, Posterior, Dorsal Pullover).
- **Músculo que trabaja**, tomado de la columna Músculo del Excel. Los 31 ejercicios ya traían músculo, así que no hace falta buscarlo fuera.
- Series × Reps (por ejemplo `3x10-12`, `3x15`), interpretado como número de series y rango de repeticiones.
- Nota y regla de **doble progresión**: subir el peso cuando se completa el rango alto con buena técnica en todas las series.
- Enlace «Ver en YouTube» de la variante elegida.
- Cuatro variantes según cómo se quiere trabajar el músculo:

| Tipo de variante | Columna del Excel |
|---|---|
| Peso libre | Peso Libre |
| Peso corporal | Calistenia |
| Máquinas | Máquina |
| Polea | Polea |

Una variante con `-` en el Excel se guarda como vacía y no se ofrece.

### Series por músculo por rutina

- Cada rutina muestra cuántas series tocan a cada músculo, sumando el número de series de cada ejercicio agrupado por músculo, con barras.
- Se ve en Entrenar, en Rutina y en Configuración.
- Agrupación de sinónimos sin reescribir el dato guardado: Pecho → Pectoral, Hombro → Deltoides, Isquiotibiales → Isquios, Lumbar → Espalda inferior.

## Vista Entrenar

- Selector desplegable (no botones) a ancho completo para elegir la sesión de la rotación. Cada opción muestra turno, nombre, énfasis y «· Siguiente» cuando le toca.
- Por ejercicio, selector desplegable a ancho completo para la variante, mostrando `Nombre · Tipo`. Antes eran botones apilados; la versión actual usa selectores nativos.
- Registro por serie en una sola columna: número de serie (S1, S2, S3…), Peso, Unidad kg / lb y Reps.
- Botón **+ Serie**, posibilidad de quitar una serie, y valores de la última sesión precargados.
- **Botón flotante de descanso**, con 60 segundos por defecto, en lugar de un control de descanso arriba. Debe mostrar la cuenta atrás y avisar al terminar.
- Botón final **Terminar y guardar sesión**.
- Aviso cuando la variante elegida coincide con la preferencia de equipo activa («según tu preferencia»).

## Vista Progreso

- **Historial histórico** de sesiones, de la más reciente a la más antigua.
- **Última sesión** destacada, con su detalle.
- **Gráfica de progreso por ejercicio**, en orden cronológico de antiguo a reciente, construida solo con sesiones registradas de verdad en el espacio.
- Estado vacío honesto: antes de la primera sesión guardada, la vista explica que ahí aparecerán la última sesión y el historial. No importar las columnas S1–S4 del Excel como sesiones pasadas: son texto libre sin fecha, con unidades mezcladas.

## Vista Rutina — editor

- Añadir, modificar y remover ejercicios de cada rutina.
- Campos editables: bloque, nombre / patrón, músculo, Series × Reps, las 4 variantes con sus enlaces y notas.
- **Selector de músculo corporal** en el editor: silueta del cuerpo de frente y de espalda con zonas tocables, más la lista completa de 22 músculos canónicos (los nombres que usa el Excel: Pectoral, Espalda, Deltoides, Tríceps, Bíceps, Delt. Post., Dorsal, Columna, Isquios, Cuádriceps, Pierna, Glúteo, Abdominales, Gemelos, Cadera, Escápula, Hombro, Pecho, Braquial, Espalda inferior, entre otros).
- Un músculo guardado fuera de la lista se conserva y se muestra como nombre personalizado hasta que el usuario elija otro.

## Vista Configuración

### Preferencia de equipo

Selector con estas opciones:

- Sin preferencia
- Peso corporal → variante Calistenia
- Peso libre → variante Peso libre
- Máquinas → variante Máquina y, si el ejercicio no tiene, Polea

Comportamiento de autoselección en Entrenar:

1. Primero, la variante de la preferencia, si el ejercicio la tiene.
2. Si no, la última variante usada en ese ejercicio.
3. Si no, la primera variante disponible.

La variante siempre se puede cambiar a mano en el selector de cada ejercicio, y los pesos y repeticiones precargados de la última sesión no cambian por la preferencia.

### Metodología editable

- Guardar internamente la metodología en un archivo Markdown, `METODOLOGIA.md`, como guía para los agentes.
- Añadir en Configuración una forma de **editar ese texto** y guardarlo.
- El contenido inicial sale de la hoja Metodología de `rutina_final.xlsx`. Editarlo en Configuración no debe ser sobrescrito por una reimportación.

## Metodología resumida

Rutina Upper / Lower optimizada para recomposición corporal:

- **Frecuencia 2× por músculo:** dividir el volumen en 2 sesiones produce más hipertrofia que hacerlo todo en 1; un músculo sintetiza proteína durante unas 48 h tras el estímulo.
- **Doble progresión:** trabajar en el rango bajo hasta lograr el rango alto con buena técnica en todas las series; entonces subir el peso.
- **Compuestos antes que aislamiento:** los multiarticulares van primero, con más energía; los aislamientos van después como adorno.
- **Déficit calórico + proteína alta:** unas 300 kcal de déficit y proteína alta (~2 g/kg de masa magra). Este principio vive en la metodología interna, no como sección de nutrición en la interfaz.
- **Cardio complementario:** intervalos en Upper A y Zona 2 en Upper B.

Volumen semanal por músculo (series): Pecho 6, Espalda horizontal 12, Dorsal vertical 9, Deltoides lateral 9, Deltoides posterior 3, Tríceps 9, Bíceps 9, Glúteo 12, Cuádriceps 12, Isquiotibiales 12, Core 9 y Gemelos 9.

## Modelo de datos

| Tabla | Campos principales |
|---|---|
| `workouts` | `id`, `name`, `day_label` (legado del Excel, no se muestra), `focus`, `warmup_note`, `cardio_json`, `position` |
| `routine_exercises` | `id`, `workout_id`, `block`, `name`, `muscle`, `sets_reps`, `variant_free`, `variant_calisthenics`, `variant_machine`, `variant_cable`, `url_free`, `url_calisthenics`, `url_machine`, `url_cable`, `notes`, `position` |
| `sessions` | `id`, `workout_id`, `workout_name`, `date`, `note`, `created_at` |
| `set_logs` | `id`, `session_id`, `routine_exercise_id`, `exercise_name`, `variant_name`, `set_number`, `weight_value`, `weight_unit` (kg por defecto), `reps` |
| `settings` | `key` (clave primaria), `value` — ahí vive `equipment_preference` con valores `none`, `bodyweight`, `free` o `machine`, y el texto de la metodología |

Reglas de datos:

- Sin fuentes externas ni refresco programado. La importación del Excel es semilla única e idempotente: solo importa si la tabla de rutina está vacía.
- Las fechas de sesión son fechas de calendario en la zona horaria del usuario; la gráfica va de antigua a reciente y el historial, al revés.

## Texto listo para replicar este espacio

```text
Crea un espacio interactivo llamado "Rutina de Gimnasio", con Material Design 3 minimalista y tema pastel (Roboto, lavanda como primario, modo claro y oscuro), todo en una sola columna a ancho completo para móvil. Solo entrenar y registrar, sin nutrición.

Importa la rutina de rutina_final.xlsx: 4 sesiones y 31 ejercicios. Las sesiones no van por día fijo: forman una rotación Upper/Lower alternada Upper A (énfasis pecho y espalda) → Lower A (énfasis pierna) → Upper B (énfasis dorsal y hombro) → Lower B (énfasis glúteo), preseleccionando la siguiente según la última sesión registrada. Bloques Movilidad / Fuerza 60 min / Adorno 30-35 min / Cardio solo en Upper, con colores pastel por bloque.

Pestañas: Entrenar, Progreso, Rutina y Configuración. En Entrenar, selectores desplegables (no botones) para la sesión y para la variante de cada ejercicio; registro por serie con peso, unidad kg/lb y reps precargados de la última sesión; botón + Serie; botón flotante de descanso de 60 segundos por defecto; y guardar la sesión. Cada ejercicio muestra su músculo (columna Músculo del Excel), Series × Reps, notas de doble progresión, enlace de YouTube y 4 variantes: Peso libre, Calistenia, Máquina y Polea. Cada rutina muestra el conteo de series por músculo con barras.

En Progreso: historial, última sesión destacada y gráfica de progreso por ejercicio, empezando vacía. En Rutina: editor para añadir, modificar y remover ejercicios, con selector de músculo mediante silueta corporal frente/espalda y lista de 22 músculos. En Configuración: selector de preferencia de equipo (Sin preferencia / Peso corporal / Peso libre / Máquinas, con fallback de máquinas a polea y luego a la última variante usada) que autoselecciona la variante en Entrenar, y editor de la metodología guardada internamente en METODOLOGIA.md a partir de la hoja Metodología del Excel.
```
