# Especificación — Control de Gastos

> Documento de replicación. Pásale este archivo completo a otro Muse (o úsalo como prompt) para recrear este espacio en otro entorno, con la misma estructura y funciones, pero **sin los movimientos personales**: el espacio nuevo debe empezar vacío y llenarse con los recibos y estados de cuenta de quien lo cree.

- **Nombre:** Control de Gastos
- **Slug:** `control-de-gastos`
- **Tipo:** Aplicación interactiva (espacio / space), no página estática
- **Fecha de creación:** 3 de diciembre de 2026
- **Propósito:** Catalogar los gastos por tipo, por día y por tarjeta o medio de pago, a partir de los recibos que llegan a Gmail, con actualización diaria automática

![Icono del espacio](.src/media/control-icono.webp)

## Imágenes

### Vista móvil

![Vista móvil de Control de Gastos](.src/media/control-vista-movil.png)

### Vista de escritorio

![Vista de escritorio de Control de Gastos](.src/media/control-vista-escritorio.png)

## Qué debe hacer

El usuario ve cuánto gastó en el mes, en qué y con qué tarjeta, sin capturar todo a mano. Los recibos que ya llegan a su correo se importan solos una vez al día; lo que no deja recibo por correo se agrega a mano.

Funciones obligatorias:

- **Actualización diaria desde Gmail**, en la mañana, parecida al resumen diario de correo: busca recibos nuevos y los guarda sin duplicar.
- **Catálogo por tipo de gasto, por día y por tarjeta / medio de pago.**
- **Resumen del mes** con el total gastado y, por separado, los ingresos.
- **Resumen por categoría** y **resumen por tarjeta / medio**, con filtros que se cruzan (ver «Filtros cruzados»).
- **Lista de movimientos agrupada por día**, del más reciente al más antiguo, con el total de gastos de cada día.
- **Agregar, editar y borrar movimientos a mano**, para corregir una clasificación automática o registrar un cargo sin recibo por correo.
- **Botón «Actualizar ahora»** para correr la importación de Gmail sin esperar a la corrida diaria, con el estado de la sincronización visible.
- **Recordatorios de pago de tarjetas** (ver «Tarjetas y recordatorios»).

## Diseño — regla general para todos los espacios

**Usar Material Design al generar espacios.** En este espacio, concretamente:

- Material Design, minimalista, con **tema de colores pastel**.
- Fondo crema claro (`#faf8f3`), superficies blancas, acento verde pastel (`#5b8c5a`), texto verde oscuro (`#2e3a2e`) y radios de 16 px, con elevación suave.
- Modo claro y oscuro según la preferencia del sistema: en oscuro, fondo `#161a15`, superficies `#21261f` y acento `#8fbc8a`.
- Cada categoría tiene un color pastel propio en el resumen y en la lista.
- Montos en formato de moneda `es-MX`, con dígitos tabulares.

## Fuentes e importación

### Gmail (fuente diaria)

La corrida diaria y el botón «Actualizar ahora» lanzan la misma acción, `refreshExpenses`: un agente con el conector de Gmail del usuario busca recibos desde la última fecha escaneada (con 2 días de traslape; en la primera corrida, los últimos 45 días), lee el cuerpo de cada correo que documenta un movimiento real y guarda las filas con `saveExpenses`.

Remitentes y temas que se buscan:

- Recibos de Uber y Uber Eats.
- Recibos de pago de PayPal.
- DiDi y DiDi Card.
- Klar.
- Alertas de Hey Banco.
- Wise y Deel (ingresos).
- Cualquier otro recibo, factura, confirmación de pago o cargo, incluidas suscripciones como Audible, MUBI, Uber One o AWS.

Reglas de importación:

- Solo correos que documenten un movimiento real: un cargo, un pago, un recibo de compra, viaje o pedido, o una transferencia recibida. Se ignoran promociones, ofertas, avisos de seguridad, newsletters y recordatorios sin monto cobrado.
- **No registrar el saldo total de un estado de cuenta como gasto**: duplicaría los cargos individuales. El estado de cuenta solo sirve para identificar la tarjeta.
- Si un mismo movimiento llega en dos correos (por ejemplo, el recibo de Uber y el recibo de PayPal del mismo viaje, por el mismo monto y fecha), se registra **una sola vez**, con el método de pago real.
- La deduplicación es por id de mensaje de Gmail: una corrida nueva nunca duplica un recibo ya guardado.
- Los ingresos (Deel, Wise, transferencias recibidas) se guardan con tipo `ingreso`, para que nunca inflen los totales de gasto.

### Estados de cuenta en PDF (importación puntual)

Además del correo, los movimientos de un mes se pueden importar desde el estado de cuenta en PDF de cada tarjeta, como se hizo con los estados de noviembre de 2026 de Hey Banco, Klar y DiDi Card. El estado aporta los cargos individuales del periodo, la fecha de corte, la fecha límite de pago y el límite de crédito de esa tarjeta.

### Regla clave: el pago de una tarjeta no es un gasto

El pago de una tarjeta **no se cuenta como gasto**: no es un gasto extra, es el cúmulo de las compras individuales ya registradas. Registrarlo sumaría dos veces lo mismo.

Al aplicar esta regla en noviembre de 2026 se borraron 4 filas de «Pago de tarjeta» por $70,925.67 en total: Hey Banco $13,022.11 y $4,812.69, y Klar $24,293.12 y $28,797.75.

## Categorías

| Categoría | Incluye |
|---|---|
| Transporte | Viajes de Uber y transporte en general |
| Comida a domicilio | Pedidos de Uber Eats y similares |
| Súper y despensa | Pedidos de supermercado (Costco, Walmart…), aunque lleguen por Uber Eats |
| Suscripciones | Audible, MUBI, Uber One, AWS y similares |
| Servicios | Servicios y pagos recurrentes |
| Compras | Compras en tiendas |
| Transferencias | Transferencias que no son ingreso |
| Ingresos | Dinero recibido (siempre con tipo `ingreso`) |
| Otro | Todo lo que no encaja en las anteriores |

Si un movimiento usa una categoría distinta, esa categoría se suma a los filtros disponibles.

## Interfaz y comportamiento

### Selector de mes y totales

- Selector de mes: por defecto, el mes más reciente con movimientos.
- Total principal: «Gastado en \<mes\>», en MXN; si hay montos en otra moneda, se listan por separado, sin mezclarlos.
- Los ingresos del mes se muestran aparte, con su propio total.
- Si hay un filtro activo, el total lo refleja y la vista avisa que es un resumen filtrado, con opción de quitar los filtros.

### Filtros cruzados

Hay dos filtros que se combinan, el de categoría y el de tarjeta / medio:

- Al **seleccionar una tarjeta**, el resumen por categoría se actualiza y solo muestra los gastos de esa tarjeta.
- Al **seleccionar una categoría**, el resumen por tarjeta / medio se actualiza y solo muestra los gastos de esa categoría.
- El total del mes sigue **ambos** filtros a la vez.
- Los filtros se aplican igual a la lista de movimientos por día.

Cómo se selecciona cada filtro:

- En la sección «Por tarjeta / medio», tocar una tarjeta filtra por ella; tocarla de nuevo quita el filtro.
- En el resumen por categoría, tocar una categoría la selecciona; tocarla de nuevo la deselecciona.
- Debajo hay chips con todas las categorías y chips con todas las tarjetas / medios presentes en el mes, para filtrar directamente.

### Lista por día

- Movimientos agrupados por día, del más reciente al más antiguo, con la fecha y el total de gastos de ese día.
- Cada fila muestra comercio, detalle si lo hay, categoría, tarjeta / medio y monto: con signo `−` para gastos y `+` para ingresos.
- Cada fila se puede editar (categoría, comercio, detalle, monto, fecha, tipo y medio de pago) o borrar.

### Agregar a mano

Formulario con: tipo (gasto o ingreso), categoría, comercio, detalle opcional, monto, moneda, fecha y tarjeta / medio de pago, con sugerencias tomadas de los medios ya usados. Es la vía para los cargos en tienda o con tarjeta que no mandan recibo por correo.

### Estado de sincronización

- La vista muestra cuándo corrió la última importación, hasta qué fecha de Gmail se escaneó, cuántos movimientos agregó y una nota breve de qué se revisó.
- Si una actualización lleva más de 25 minutos en curso sin guardar, se reporta como «interrumpido» y se ofrece reintentar, en lugar de quedarse en «actualizando» para siempre.

### Widget

- Muestra «Gastado este mes» en MXN, el total de hoy, el número de gastos del mes y, en tamaño grande, el último movimiento (comercio y monto).
- Sin movimientos, muestra «Sin movimientos aún».

## Tarjetas y recordatorios

Tarjetas conocidas del usuario, con los datos confirmados en sus estados de cuenta y en la app a diciembre de 2026:

| Tarjeta | Corte | Fecha límite de pago | Datos confirmados |
|---|---|---:|---|
| DiDi Card | 26 | 11 de diciembre de 2026 | Límite $57,400; saldo de noviembre $4,358; pago mínimo $717.50 |
| Hey Banco verde *4669 | 25 de noviembre de 2026 | 15 de diciembre de 2026 | Deuda $17,655.05; crédito disponible $47,646.10; límite implícito $65,301.15; pago para no generar intereses $0.00; estatus «Pago cumplido» |
| Banco Plata | — | 21 de diciembre de 2026 | $2,957.75 de pago mínimo, más compras a meses sin intereses |
| Klar | 27 | No confirmada en su estado de cuenta | No inventar una fecha de pago: avisar del corte y pedir revisar la app |

Recordatorios:

- El usuario pidió que se le avise cuando el pago de una tarjeta esté próximo **el siguiente mes**.
- Hay una tarea mensual que corre los días 8 y 18 a las 09:27 (America/Mexico_City): antes de avisar, revisa en Gmail si hay estados de cuenta más recientes que actualicen montos y fechas, y solo avisa de las tarjetas cuya fecha límite caiga en los próximos 10 días, con fecha límite, monto para no generar intereses y pago mínimo cuando estén disponibles.
- Si ninguna tarjeta cae en ese plazo, ese día no se manda recordatorio.
- El recordatorio solo avisa: no paga nada ni contacta a los bancos.

## Modelo de datos

Tabla principal, `expenses` (una fila por movimiento):

| Campo | Tipo | Notas |
|---|---|---|
| `id` | Entero, clave primaria | Autoincremental |
| `gmail_message_id` | Texto, nullable, único | Id del correo de origen; `null` en filas manuales |
| `kind` | Texto: `gasto` o `ingreso` | Por defecto `gasto` |
| `category` | Texto | Una de las categorías de arriba |
| `merchant` | Texto | Comercio o remitente del movimiento |
| `detail` | Texto, nullable | Dato útil breve del recibo: restaurante, concepto, número de transferencia |
| `amount_cents` | Entero | Monto en centavos de la moneda indicada |
| `currency` | Texto de 3 letras | Por defecto `MXN` |
| `expense_date` | Fecha (texto `YYYY-MM-DD`) | Fecha en que ocurrió el movimiento, según el recibo |
| `payment_method` | Texto | Tarjeta o medio de pago; por defecto `Sin especificar` |
| `source` | Texto: `correo` o `manual` | Origen de la fila |
| `created_at` | Timestamp | Instante de importación o captura |

Tabla de control, `sync_state` (una sola fila):

| Campo | Notas |
|---|---|
| `last_run_at` | Cuándo corrió la última importación |
| `last_scanned_date` | Hasta qué fecha de Gmail se escaneó |
| `status` | `pendiente`, `en curso`, `completado` o `interrumpido` |
| `last_added` | Movimientos agregados en la última corrida |
| `note` | Nota breve de qué se revisó |

Reglas de datos:

- Orden por defecto: por fecha del movimiento, de la más reciente a la más antigua.
- La agrupación por día y por mes usa la fecha del movimiento en America/Mexico_City.
- Ninguna fila se reescribe desde el código al leer: los datos solo cambian por una importación, una captura manual, una edición o un borrado.
- **No sembrar movimientos de ejemplo** como si fueran del usuario. El espacio empieza vacío, con un estado vacío claro que explica que ahí aparecerán los recibos de Uber, Uber Eats, PayPal, las tarjetas y los ingresos, y que se puede agregar un gasto a mano.

Acciones del espacio:

| Acción | Para qué |
|---|---|
| `getState` | Devuelve todos los movimientos y el estado de sincronización |
| `saveExpenses` | Guarda los movimientos extraídos de Gmail, sin duplicar por id de mensaje, y marca la sincronización como completada |
| `refreshExpenses` | Lanza la tarea que relee Gmail desde la última sincronización y guarda con `saveExpenses` |
| `addExpense` | Agrega un movimiento capturado a mano |
| `updateExpense` | Edita un movimiento, para corregir una clasificación automática |
| `deleteExpense` | Borra un movimiento por id |

Automatizaciones ligadas:

- Corrida diaria de `refreshExpenses` (acción del espacio, una vez al día en la mañana).
- Recordatorio mensual de pago de tarjetas, los días 8 y 18 (ver «Tarjetas y recordatorios»).

## Análisis que el espacio debe poder responder

Con los movimientos catalogados por día y tarjeta se pueden responder preguntas sobre un periodo concreto. Ejemplo ya resuelto con estos datos: el gasto del viaje a Campeche del 24 de noviembre al 1 de diciembre de 2026 fue de **$18,171.36**, sumando $9,195.86 de compras y restaurantes de los días 26 y 30 de noviembre en Campeche y $8,975.50 de la renta de Europcar (contrato AF74059) que cerró el 1 de diciembre. Como el espacio no guarda la ciudad de cada compra, un cálculo así debe distinguir lo que el comercio confirma (en ese viaje, $1,152.14 en comercios de Campeche y Champotón) de lo que se infiere por la fecha.

## Lo que no debe incluir

- El pago de una tarjeta contado como gasto (ver la regla clave en «Fuentes e importación»).
- El saldo total de un estado de cuenta registrado como gasto.
- Movimientos de ejemplo presentados como gastos reales del usuario.
- Sincronización directa con los bancos: no hay una conexión bancaria; la información entra por los recibos de Gmail y por los estados de cuenta en PDF que el usuario comparte.

## Texto listo para replicar este espacio

```text
Crea un espacio interactivo llamado "Control de Gastos", con Material Design minimalista y tema de colores pastel (fondo crema, acento verde pastel, modo claro y oscuro). Sirve para catalogar mis gastos por tipo, por día y por tarjeta o medio de pago.

Actualízalo una vez al día en la mañana leyendo los recibos de mi Gmail (Uber, Uber Eats, PayPal, DiDi Card, Klar, Hey Banco, Wise y Deel, y cualquier otro recibo o cargo), con un botón "Actualizar ahora" que corre la misma importación y muestra el estado de la sincronización. Solo registra correos que documenten un movimiento real; ignora promociones y avisos. Deduplica por id de mensaje de Gmail, no dupliques un movimiento que llega en dos correos, no registres el saldo de un estado de cuenta como gasto y nunca cuentes el pago de una tarjeta como gasto, porque es el cúmulo de las compras ya registradas. Los ingresos se guardan aparte y no inflan los gastos.

Categorías: Transporte, Comida a domicilio, Súper y despensa, Suscripciones, Servicios, Compras, Transferencias, Ingresos, Otro.

Vista: selector de mes; total gastado del mes y total de ingresos; resumen por categoría y resumen por tarjeta / medio con filtros cruzados (al elegir una tarjeta, el resumen por categoría solo muestra esa tarjeta; al elegir una categoría, el resumen por tarjeta solo muestra esa categoría; el total sigue ambos filtros); chips para filtrar por categoría y por tarjeta; lista de movimientos agrupada por día con el total de cada día; y formulario para agregar, editar y borrar movimientos a mano.

Datos: tabla expenses con id, gmail_message_id único nullable, kind (gasto/ingreso), category, merchant, detail, amount_cents, currency, expense_date, payment_method, source (correo/manual) y created_at; y tabla sync_state con la última corrida, la fecha escaneada, el estado y cuántos se agregaron. Empieza vacío, sin movimientos de ejemplo.
```
