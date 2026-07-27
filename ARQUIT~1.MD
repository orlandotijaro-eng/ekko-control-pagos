# Arquitectura — Sistema de Registro y Control de Pagos
## Ekko Constructores SAS

**Propósito:** archivador digital y control de pagos. Registro de facturas de compra, liquidaciones de empleados y cuentas de cobro (documento soporte), con archivo organizado en Drive y base de datos en Google Sheets. Sin conexión con DIAN ni entidades externas.

---

## 1. Componentes

| Componente | Qué es | Dónde vive |
|---|---|---|
| **App (PWA)** | Un archivo HTML. Se abre con un link, se ancla a la pantalla de inicio del celular como app. Funciona en celular (foto/adjuntar) y computador (arrastrar archivos) | Hosting gratuito (Netlify o GitHub Pages) |
| **Flujos n8n** | El cerebro: login, OCR, guardado, consultas, ediciones | Tu contenedor Hostinger, carpeta **Ekko Constructores SAS** |
| **Google Sheets** | La base de datos | Cuenta Google **OTS** |
| **Google Drive** | El archivo físico de los documentos | Cuenta Google **OTS** |
| **Gemini** | OCR: lee la foto/PDF y extrae los datos | Tu credencial **API-OTS** |

La app **nunca** toca Google directamente. Todo pasa por n8n. Ninguna credencial queda expuesta en los celulares.

---

## 2. Base de datos (Google Sheets)

### Archivo MAESTRO (único, permanente) — lo administras tú

**Pestaña USUARIOS**

| usuario | contraseña | nombre | facturas | liquidaciones | doc_soporte | activo |
|---|---|---|---|---|---|---|
| maria1 | ****** | María Pérez | 1 | 0 | 0 | 1 |

- 1 = módulo habilitado, 0 = no lo ve en la app.
- Contraseñas asignadas por ti, el usuario no las cambia.
- `activo = 0` bloquea el ingreso sin borrar el historial del usuario.

**Pestaña CONFIGURACION**

Listas que alimentan los desplegables de la app:
- Formas de pago (efectivo, transferencia, cheque…)
- Conceptos de liquidación (cesantías, intereses, prima, vacaciones…)

**Pestañas de tarifas de retención** (las administras tú, la app solo calcula):

- **TARIFAS_RETEFUENTE**: `concepto · tarifa %` — el usuario elige el concepto, la app calcula sobre la base.
- **TARIFAS_RETEIVA**: `concepto · tarifa %` — se calcula sobre el IVA de la factura.
- **TARIFAS_RETEICA**: `ciudad · actividad/concepto · tarifa (por mil)` — el usuario elige la ciudad y le aparecen SOLO las tarifas de esa ciudad (ej. selecciona Bogotá → tarifas de Bogotá). Agregar una ciudad = agregar sus filas en esta pestaña.

En la app: el usuario marca qué retención aplica, elige el concepto/ciudad del desplegable, y la app **calcula el valor automáticamente** con la tarifa del Sheet. El valor calculado queda en un campo **editable**: si no cuadra con la factura, el usuario lo corrige y se guarda su valor, marcando el registro como **ajuste manual** (así el administrador identifica cuáles se apartaron de la tarifa). Agregas o actualizas una tarifa en el Sheet → rige desde el siguiente login. Sin tocar código.

### Archivo BD_AAAA (uno por año, creado automáticamente)

**PAGOS** — una fila por pago
`id_pago · fecha_pago · forma_pago · valor_total · usuario · fecha_registro · estado`

**FACTURAS** — una fila por factura, amarrada a su pago
`id_factura · id_pago · nit · proveedor · num_factura · fecha_factura · subtotal · iva · retefuente_tarifa · retefuente_valor · reteiva_tarifa · reteiva_valor · reteica_ciudad · reteica_tarifa · reteica_valor · total · tipo (electrónica / informal) · link_drive · usuario · estado`

Cada retención guarda **tarifa aplicada + valor final + marca de ajuste manual** (si el usuario modificó el valor calculado). Si mañana cambias una tarifa en CONFIGURACION, los registros viejos conservan la tarifa con la que se liquidaron.

**LIQUIDACIONES**
`id · empleado · cedula · concepto1..N (cesantías, intereses, etc.) · valor_total · forma_pago · link_drive · usuario · fecha_registro · estado`

**DOC_SOPORTE**
`id · tercero · identificacion · concepto · valor · retefuente · reteiva · reteica · ciudad_ica · forma_pago · link_drive · usuario · fecha_registro · estado`

**LOG** — huella de auditoría
`fecha · usuario · acción (edición / reemplazo / anulación) · registro afectado · campo · valor_anterior · valor_nuevo · link_archivo_anterior`

---

## 3. Archivo en Drive (cuenta OTS)

```
/Ekko_Archivo/
  /Facturas/2026/07/
  /Liquidaciones/2026/07/
  /DocumentosSoporte/2026/07/
  /Reemplazados/
```

- n8n archiva automáticamente según tipo, año y mes.
- Cada archivo queda con link de solo lectura ("cualquiera con el link puede ver"). El usuario ve SOLO el documento que abre desde la app; nunca navega el Drive.
- Nada se borra jamás: los archivos reemplazados van a /Reemplazados.

---

## 4. Flujos de n8n (webhooks)

| # | Flujo | Qué hace |
|---|---|---|
| 1 | **Login** | Valida usuario/contraseña contra MAESTRO. Devuelve permisos + listas de CONFIGURACION. La app guarda la sesión (no vuelve a pedir clave). |
| 2 | **Procesar OCR** | Recibe foto/PDF → Gemini extrae los campos según el tipo de documento → devuelve los datos para que el usuario confirme o corrija. |
| 3 | **Guardar** | Recibe el lote confirmado → sube archivo(s) a Drive → crea el pago con su ID → registra cada documento amarrado al pago → valida permisos otra vez en el servidor. |
| 4 | **Consultar** | Filtra por usuario y fechas (o por empleado/cédula en liquidaciones). Devuelve pagos con sus documentos y links. Si el rango cruza años, junta varios BD_AAAA. |
| 5 | **Editar / Reemplazar / Anular** | Corrige a nivel de pago (aplica a todas sus facturas) o a nivel de documento individual. Reemplaza archivos (el viejo va a /Reemplazados). Anula sin borrar. Todo queda en LOG. |
| 6 | **Cambio de año** (interno) | Primer registro del año nuevo → crea BD_AAAA con todas sus pestañas + carpetas de Drive. Automático, sin intervención. |

**Seguridad de tamaño:** si un archivo anual llegara a 200.000 filas (≈40 veces tu volumen actual), n8n te avisa. Cinturón de seguridad, no un escenario esperado.

---

## 5. Pantallas de la app

1. **Login** — usuario y contraseña. Queda logueado.
2. **Inicio** — solo los botones de los módulos que el usuario tiene en 1: Facturas / Liquidaciones / Doc. Soporte / Mis registros.
3. **Registro** — tomar foto, adjuntar archivo o arrastrar (PC). Puede agregar varias facturas al mismo pago. "Procesar" → muestra los datos leídos por el OCR → el usuario corrige, marca retención y forma de pago (desplegable) → "Guardar".
4. **Mis registros** — filtro por fechas (o empleado). Lista de pagos → toca uno → ve sus documentos → "Ver documento" abre el archivo. Botones Editar / Reemplazar documento / Anular según el caso.

---

## 6. Reglas de negocio

- La forma de pago vive en el PAGO: se corrige una vez y aplica a todas sus facturas.
- Cada quien ve y edita solo SUS registros.
- Toda modificación deja huella en LOG (quién, cuándo, qué decía antes).
- Nunca se borra nada: se anula (estado ANULADO, fuera de los resúmenes) o se reemplaza (el archivo viejo se conserva).
- Permisos validados dos veces: en la app (lo que se muestra) y en n8n (lo que se acepta).

---

## 7. Lo que falta de tu lado

1. Cuenta de hosting para el HTML (Netlify o GitHub — te guío, 5 minutos).
2. Las listas: formas de pago, tipos de retención, conceptos de liquidación.
3. Los usuarios: nombre, usuario, contraseña y permisos de cada uno.

Credenciales: **todo listo** (Sheets OTS ✓ · Drive OTS ✓ · Gemini ✓ · n8n conectado ✓).

---

## 8. IDs del sistema (creados el 24/07/2026)

- MAESTRO (título en Drive: "NEXUS MAESTRO"): `1QunGu5pnb-CzoEQ8c8iEwy8RNFSLUTC9sgghXOZDK0c`
- BD_2026: `1UpZ7KFumrfLcPyo4rvkgUq7ggW_NfB55ZPuCcLQZrjQ`
- Carpeta Ekko_Archivo: `1OI14_KkkSYTg97IkIwNYjZX_WmsoPNvr`
- Carpeta Facturas: `1ugTmX-8Cp0AMey_eOGHlZ6_ob7A2agDG`
- Carpeta Liquidaciones: `1MCivwrBV1oTjYsnpoYBOqB6ESVA-h1hP`
- Carpeta DocumentosSoporte: `1SDJdVgVgLXVEmEebJt7yZBkIcoz7kNNM`
- Carpeta Reemplazados: `1Ch91U1kXaWLJtyTUarccHefnPGFTXsmh`
- Flujo setup n8n: `kv0WyyW7CKnScb0Y` (ya ejecutado — no volver a correr)
- Ruta en Drive (informativa, los IDs no cambian al mover): Mi unidad\Orlando Tijaro Sanchez\Ekko Constructores SAS\Agente IA

**Webhooks publicados (producción):**

| Flujo | workflowId | Webhook |
|---|---|---|
| Login | `9MVPdfLrRVTrgELR` | `POST /ekko/login` (v2: agrega `centros_costo[]` y `empresa_cliente` a la respuesta) |
| OCR Documentos | `qzTW8j361Pg8jmk4` | `POST /ekko/ocr` (prompt de factura ahora pide `cufe` y `descripcion` ≤90 caracteres) |
| Guardar Documentos | `KIwDH7XfE4f70qdR` | `POST /ekko/guardar` (v4: mapea `cufe`, `centro_costos`, `descripcion`; auto-registra conceptos nuevos de liquidación) |
| Consultar Registros | `KyuIx3nimwAPavbK` | `POST /ekko/consultar` |
| Editar/Anular/Reemplazar | `SPwQjIFEAZnL7Ksy` | `POST /ekko/editar` (v3: anular resta el valor del documento del PAGOS.valor_total del pago padre; ningún campo numérico queda vacío — siempre 0 por defecto; columnas cufe/centro_costos/descripcion ubicadas justo después de fecha_factura) |
| Marca pública | `Jlp1VTIPzYkRZR0m` | `GET /ekko/marca` (sin login: devuelve solo el branding del cliente activo, para mostrarlo en la pantalla de ingreso) |
| Estado de Cuenta | `qFYjXjJ8tSQnml3s` | `POST /ekko/estado-cuenta` (por tercero: facturas con total/abonado/saldo + anticipos disponibles) |
| Registrar Abonos | `aetLPccYScAvjp0R` | `POST /ekko/abonos` (abonos a facturas existentes, genera y aplica anticipos) |

### Fase 7 (25/07/2026) — Abonos, anticipos y NIT sin DV

**NIT sin dígito de verificación.** El NIT se guarda siempre sin DV, para que un mismo tercero no aparezca duplicado. La limpieza ocurre en tres capas: el servidor (nodo `Validar y Preparar` de Guardar — es el punto único por donde pasa todo lo que se guarda), la app (al salir del campo y al confirmar), y ya se migraron los datos históricos. La regla: si viene con guion se corta ahí; si son 10 dígitos que empiezan en 8 o 9 y el último dígito coincide con el DV calculado con el algoritmo oficial (pesos 3,7,13,17,19,23,29,37,41…, módulo 11), se quita. Las cédulas no tienen DV y se preservan intactas — por eso una cédula de 10 dígitos que empieza en 1 no se toca.

**Modelo de abonos.** Una factura ya no se asume pagada de contado. Se separan dos conceptos:

- **FACTURAS** conserva su `total` fijo (el documento y su valor, una sola vez).
- **ABONOS** (`id_abono · id_pago · id_factura · nit · valor_abonado · fecha_abono · usuario · fecha_registro · estado`) registra cada salida de plata. El saldo de una factura es `total − suma(abonos activos)`.
- **ANTICIPOS** (`id_anticipo · nit · tercero · tipo · valor · id_origen · id_destino · fecha · usuario · fecha_registro · estado`) son movimientos con signo a nivel de **tercero**, no de factura: `tipo = generado` suma, `tipo = aplicado` resta. El disponible es la suma. Append-only, igual que el LOG — nunca se edita un saldo, se agrega un movimiento.

**Sobrepago.** Si un abono excede el saldo de la factura, el sistema avisa y el excedente queda como anticipo a favor del tercero, disponible para aplicar a una factura futura del mismo NIT. La aplicación del anticipo es **manual** (el sistema avisa que hay saldo a favor, pero no lo descuenta solo) para que la decisión quede en el contador y registrada.

**Cuándo se aplica un anticipo — los tres momentos.**

1. **Al registrar una factura nueva.** Apenas se digita (o la IA lee) el NIT del proveedor, la app consulta si tiene saldo a favor y muestra el aviso con el campo "Aplicar del anticipo". El efectivo a pagar se recalcula solo: total − anticipo aplicado. Internamente la app guarda la factura y enseguida aplica el anticipo contra la factura recién creada, todo bajo el mismo `id_pago`.
2. **Al abonar desde Estados de cuenta** → tercero → "Abonar a esta factura" → campo "Usar del anticipo".
3. **Al abonar dentro de un pago** → "+ Abonar a factura existente" → mismo campo.

**Tope del anticipo.** Solo se puede aplicar hasta el monto que exista a favor. La validación ocurre en cuatro capas: (1) el campo se muestra con el disponible; (2) al escribir un valor mayor avisa el máximo; (3) al confirmar se bloquea; (4) el servidor rechaza con "el anticipo disponible de X es Y". Además, el disponible que ve la app **descuenta lo ya comprometido en el mismo pago**: si un abono ya reservó todo el anticipo, el siguiente documento del mismo proveedor ni siquiera ofrece el campo. Sin esto, se podía comprometer el mismo saldo dos veces y el error solo aparecía al guardar.

Aplicar el anticipo es **siempre opcional y parcial**: el campo arranca en cero, se elige a cuál factura aplicarlo y por cuánto, y lo que no se use queda disponible. El anticipo aplicado **no cuenta como salida de caja** (no infla el valor del pago).

**Cómo entra el dinero al sistema.**

- Al registrar una factura, `datos.valor_abonado` indica cuánto se está pagando en ese momento. Si no se envía, se asume de contado (se abona el total). Si se envía `0`, la factura queda a crédito con saldo completo.
- `POST /ekko/abonos` registra abonos posteriores contra facturas ya existentes, sin foto ni OCR. Puede crear un pago nuevo o sumarse a un `id_pago` existente (así un mismo pago puede incluir facturas nuevas y abonos a facturas viejas).
- Cada abono acepta `valor_abonado` (plata nueva) y/o `usar_anticipo` (se cubre con saldo a favor). **El PAGO solo registra la plata nueva** — aplicar un anticipo no genera salida de caja.

**Compatibilidad — fecha de corte.** Las facturas registradas antes de `2026-07-25T15:24:00Z` (cuando entró a operar el sistema de abonos) no tienen filas en ABONOS y se asumen pagadas de contado. Las registradas después se calculan estrictamente: sin abonos = saldo completo pendiente. Sin esta fecha de corte, una factura nueva a crédito aparecería como pagada — es un error que se detectó y corrigió en pruebas.

**Ciclo verificado de punta a punta:** factura $1.000.000 con abono inicial de $300.000 → saldo $700.000 (parcial) → abono de $900.000 → aplica $700.000 y genera $200.000 de anticipo con advertencia → factura nueva de $500.000 a crédito → abono de $100.000 en efectivo + $200.000 del anticipo → saldo $200.000, anticipo consumido a cero.

Nota: los cuerpos (`body`) de cada webhook usan el campo `tipo_documento` (no `tipo`) para distinguir `factura` / `liquidacion` / `doc_soporte`.

### Fase 6 (25/07/2026) — CUFE, centro de costos, descripción, marca configurable

- **FACTURAS** ganó columnas `cufe`, `centro_costos`, `descripcion` (texto, ≤90 caracteres el último, generado por IA o manual).
- **LIQUIDACIONES** y **DOC_SOPORTE** ganaron columna `centro_costos`.
- Nueva pestaña **CENTRO_COSTOS** en MAESTRO (columnas `Código`, `Centro Costos`), alimenta un desplegable en la app; Login la devuelve como `centros_costo[]`.
- **CONFIGURACION** ganó 4 filas de marca configurable: `EMPRESA_CLIENTE_NOMBRE`, `EMPRESA_CLIENTE_INICIALES`, `EMPRESA_CLIENTE_LOGO_URL`, `EMPRESA_CLIENTE_COLOR` — Login las devuelve como `empresa_cliente: {nombre, iniciales, logo_url, color}`. Permite reasignar el sistema a otro cliente sin tocar código.
- **Regla de datos:** ningún campo numérico queda vacío nunca — si falta un valor (p. ej. una retención no aplicada), se guarda `0`. Solo los campos de texto pueden quedar en `''`. Aplicado en Guardar y en Editar (`Preparar Fila HTTP` clasifica cada columna como numérica/booleana/texto por hoja).
- **Anular resta del pago:** al anular una factura, liquidación o doc. soporte, su valor se resta de `PAGOS.valor_total` del pago al que pertenece (nunca queda en negativo). Anular un pago completo no toca esta lógica (no tiene "padre").
- Archivo MAESTRO (título en Drive: "NEXUS MAESTRO").
- **Orden de columnas en FACTURAS:** por pedido del usuario, `cufe`, `centro_costos` y `descripcion` se movieron de las últimas columnas (Y-AA) a justo después de `fecha_factura` (G-I). Se migraron las 3 filas existentes sin pérdida de datos. Nota interna: la primera migración leyó los valores en formato de texto colombiano (ej. "1.899.160,00") y una prueba posterior los sobrescribió con ceros; se detectó y corrigió de inmediato restaurando los valores numéricos reales — no quedó pendiente ningún dato incorrecto en el sistema.
- **Pantalla de login:** encabezado con degradado de colores (gris/azul/verde/rojo como cinta decorativa), logo de Nexus, título "Sistema de Archivo y Control de Pagos" y subtítulo dinámico "Licenciado a {cliente}" (leído en vivo desde CONFIGURACION vía el endpoint público `/ekko/marca`, sin necesidad de iniciar sesión).

## 9. Orden de construcción

1. ✅ Crear el Sheet MAESTRO y el BD_2026 con su estructura.
2. ✅ Flujo Login.
3. ✅ Flujo OCR + Guardar (Facturas, Liquidaciones y Doc. Soporte). v3: auto-registra en CONFIGURACION los conceptos de liquidación nuevos ("Otro").
4. ✅ App HTML (PWA): login, los 3 módulos de registro por lotes bajo un mismo pago, confirmación OCR con retenciones editables.
5. ✅ Consulta con visor de documentos (link a Drive).
6. ✅ Módulos Liquidaciones y Doc. Soporte en la app.
7. ✅ Editar / Reemplazar / Anular + LOG, con botón de edición a nivel de pago (forma de pago / fecha). v3: anular resta del pago padre.
8. ⬜ Cambio de año automático + alerta de tamaño (pendiente — hoy solo existe BD_2026).
9. ✅ Pruebas de punta a punta (simulación de la app + ejecuciones reales de los 5 webhooks, incluida Fase 6).
10. ✅ Fase 6: CUFE, centro de costos, descripción, registro manual con campos obligatorios, marca configurable (Nexus/cliente) y nueva paleta de color.

## 10. La app (PWA)

Archivos (en tu carpeta de Ekko, listos para subir a Netlify o GitHub Pages):

- `index.html` — la app completa (una sola página).
- `manifest.json` — permite "agregar a pantalla de inicio" en el celular.
- `sw.js` — para que abra rápido y funcione como app instalada.
- `icon-192.png` / `icon-512.png` — ícono de la app.

Cómo funciona: login (queda guardado en el celular, no vuelve a pedir clave hasta que alguien toque "Salir"), pantalla de inicio con los módulos según los permisos del usuario, registro por lotes (puede agregar varias facturas al mismo pago antes de guardar), formulario de confirmación con las retenciones calculadas automáticamente desde CONFIGURACION pero siempre editables, y "Mis registros" con filtro por fechas/búsqueda, ver documento, editar, anular y reemplazar archivo.

**Marca (Fase 6):** la pantalla de login está marcada como "Nexus Corporation Business SAS — desarrollador del sistema" y no menciona ningún cliente por nombre. Después de iniciar sesión, la pantalla de inicio muestra el nombre/color/logo del cliente activo (hoy Ekko Constructores SAS) leídos de CONFIGURACION — si el sistema se entrega a otra empresa, basta con cambiar esas filas en el Sheet, sin tocar código.

**Registro manual (Fase 6):** en "Agregar documento" hay un botón "Registro manual" para cuando la foto no se lee bien con la IA; abre el formulario en blanco (tras tomar/adjuntar la foto para archivarla) y exige NIT/cédula, proveedor, valor base, valor pagado y descripción (factura) o identificación, tercero, concepto y valor (documento soporte) antes de dejar guardar. Si la lectura automática falla, la app ahora ofrece continuar de forma manual con la misma foto en vez de solo mostrar un error.

**Pago mixto (Fase 7).** Un mismo pago puede incluir facturas nuevas (con foto) y abonos a facturas que ya existían. En la pantalla de registro hay dos botones: "+ Agregar documento" y "+ Abonar a factura existente". Al abonar **no se digita el NIT**: la app muestra los terceros que tienen saldo pendiente, se elige uno, luego una de sus facturas pendientes (con barra de avance y saldo), y por último el monto. Al guardar, la app crea el pago con los documentos nuevos y enlaza los abonos a **ese mismo `id_pago`**, así queda un solo pago en la contabilidad.

**Dos pestañas en estados de cuenta (Fase 7):** "Con saldo por pagar" lista los terceros a los que se les debe; "Mayores valores pagados" lista los que tienen anticipo a favor por pagos que excedieron sus facturas.

**Abonos y estados de cuenta en la app (Fase 7):** al registrar una factura hay una casilla "Pago parcial o a crédito" que abre el campo "valor que paga ahora" y avisa en vivo el saldo que quedará. El resumen del lote muestra lo que realmente sale de caja, no lo facturado. En la pantalla "Estados de cuenta" (visible para quien tenga permiso de facturas) se ve el resumen general — facturado, abonado, saldo por pagar y anticipos a favor — y la lista de terceros ordenada por saldo; al tocar un tercero se abren sus facturas con barra de avance, etiqueta de estado (pagada/parcial/pendiente) y botón "Abonar a esta factura" solo en las que tienen saldo. Si el tercero tiene anticipo a favor, el formulario de abono ofrece aplicarlo. Si el abono supera el saldo, la app avisa antes de guardar que el excedente quedará como anticipo.

**Buscador de terceros al registrar factura (Fase 7):** los campos NIT y Proveedor tienen una lista de ayuda que aparece mientras se escribe (no es un panel aparte): muestra los terceros ya registrados que coinciden, con etiquetas de "debe" o "a favor" si aplica. Si el usuario selecciona uno, se llenan NIT y proveedor automáticamente. Si escribe algo que no coincide con nadie, la lista lo avisa ("se creará al guardar la factura") y no bloquea nada — el tercero nuevo queda creado solo al guardar, sin formulario aparte. Un tercero cuyo único registro fue anulado deja de aparecer en esta lista (el backend de Estado de Cuenta ya excluye facturas/abonos/anticipos anulados al armar la lista de terceros); si luego se le vuelve a facturar, simplemente se escribe su NIT de nuevo y queda como un registro nuevo. La lista se refresca automáticamente después de anular, editar, guardar un pago o registrar un abono, para no mostrar datos desactualizados dentro de la misma sesión.

**Anular con abonos y anticipos (Fase 9):** anular una factura que tiene abonos ya no resta el valor facturado del pago (ese era un bug); ahora recorre cada abono de la factura —pueden estar repartidos en varios pagos, si se pagó en cuotas separadas— y le resta a cada pago exactamente lo que ese abono aportó en efectivo. Si alguno de esos abonos generó un anticipo a favor del tercero, ese anticipo se revierte automáticamente siempre que siga disponible; si ya se gastó (aplicado a otra factura), la anulación se bloquea con un mensaje pidiendo revertir primero esa aplicación, para no dejar el saldo del tercero descuadrado. También se puede anular un abono individual (sin tocar el resto de la factura) desde el detalle de cada factura en Estados de Cuenta — el saldo de la factura sube de nuevo y, si ese abono en particular generó o usó un anticipo, se revierte con la misma protección. Verificado con ejecuciones reales: factura pagada en dos pagos distintos, anticipo generado y luego aplicado a otra factura (bloqueo y desbloqueo), y abono individual con anticipo mezclado.

**Campos nuevos (Fase 6):** CUFE (facturas electrónicas), centro de costos (los tres tipos de documento, alimentado desde la hoja CENTRO_COSTOS) y descripción ≤90 caracteres (facturas, generada por la IA o escrita a mano).

**Fix OCR — CUFE y Descripción vacíos (Fase 9):** el workflow "Ekko - 2 OCR Documentos" tenía una versión más nueva (borrador) con el prompt correcto pidiéndole a Gemini el CUFE y la descripción, pero esa versión nunca se había publicado; la versión activa en producción era una anterior sin esos dos campos en el prompt, por eso siempre llegaban vacíos. Se publicó la versión correcta, sin cambios de código. Pendiente que confirmes escaneando una factura real.

**ReteIVA fuera de documento soporte (Fase 9):** se quitó el bloque de ReteIVA del formulario de documento soporte (no aplica a ese tipo de documento) y también del prompt de OCR para ese tipo, para que Gemini ya no lo pida. El campo sigue viajando como 0 hacia el backend por compatibilidad, pero no se muestra ni se le pide nada al usuario ni a la IA.

**Colores por campo (Fase 9):** los formularios de confirmación (factura, documento soporte, liquidación) tienen ahora fondos claros distintos por grupo de campo (tercero, documento, tipo/CUFE, centro de costos, descripción, base, IVA, retenciones, total) para que sea más fácil distinguir cada dato sobre fondo blanco. El mismo criterio se extendió al resto de la app: la tarjeta de usuario/contraseña en la pantalla de inicio, las tarjetas de documento del lote, las tarjetas de pago en consulta, las tarjetas de tercero en estados de cuenta y los íconos de módulo en la pantalla de inicio — todos con tintes pastel ligeros y un borde de color que identifica el tipo, sin oscurecer el diseño general.

**Consultas filtradas (Fase 10):** para que la aplicación no se demore ni se caiga cuando haya miles de registros, las dos pantallas de consulta ya no cargan todo de entrada. "Mis registros" exige elegir un **mes** (viene precargado el mes actual) y opcionalmente un tercero; la app convierte ese mes al rango de fechas, así que el backend no cambió. "Estados de cuenta" exige escribir al menos 3 letras del nombre o el NIT del tercero — el saldo de un tercero es acumulado histórico, por eso ahí el filtro correcto es el tercero y no el mes; existe además un botón "Ver todos los terceros" con advertencia, por si se necesita la lista completa.

**Soporte del pago (Fase 10):** en la pantalla de registro hay un tercer botón, "+ Guardar soporte de pago", que funciona igual que "Agregar documento" pero **sin lectura de IA**: solo archiva la imagen. Es **opcional** a propósito, porque en pagos en efectivo muchas veces no hay recibo. Es **un solo soporte por pago**, no uno por documento: si un pago de $250.000 cubre dos facturas y un abono, los tres comparten el mismo comprobante, que es lo que realmente ocurrió en el banco. El archivo se guarda en la carpeta de Drive "Comprobantes de Pago" con el nombre `comprobante_{id_pago}` y el enlace queda en la nueva columna `comprobante_link` (columna H) de la hoja PAGOS. Lo maneja el workflow **Ekko - 9 Soporte de Pago** (`POST /ekko/soporte-pago`). Si el soporte falla al subir, el pago ya quedó guardado y la app lo avisa sin perder el registro.

**Bug corregido — documentos duplicados en la consulta (Fase 10):** al probar lo anterior se detectó que "Mis registros" mostraba cada documento **repetido tantas veces como usuarios activos hubiera** en la hoja USUARIOS. La causa: en el workflow 4 las lecturas de PAGOS/FACTURAS/LIQUIDACIONES/DOC_SOPORTE no tenían `executeOnce`, así que se ejecutaban una vez por cada fila de usuario que les llegaba. Se activó `executeOnce` en las cuatro lecturas (siguen trayendo datos frescos en cada consulta; `executeOnce` solo evita la repetición dentro de una misma ejecución) y se agregó una deduplicación de respaldo por número de fila. Verificado: antes salían 2 copias de la misma factura, ahora sale 1.

**Enlace de FACTURAS a PAGOS (Fase 10):** cuando un solo pago cubre varias facturas, en la hoja FACTURAS cada fila tiene ahora una columna **AB (`ver_pago`)** con un enlace "Ver pago" que salta directamente a la fila de ese pago en la pestaña PAGOS. Lo escribe automáticamente el workflow 3 al guardar cada factura, en una rama paralela: si esa escritura fallara, la factura igual queda guardada y el usuario no ve ningún error. La fórmula usa `COINCIDIR` sobre `PAGOS!A:A`, así que el enlace sigue siendo correcto aunque después se reordenen filas en PAGOS. Se escribe con `USER_ENTERED` **solo en esa columna** (vía `values:batchUpdate`), deliberadamente: cambiar el formato de escritura de toda la hoja habría hecho que Sheets reinterpretara las fechas de texto a fecha real y eso rompería los filtros por fecha de las consultas. Nota: **no se deben arrastrar fórmulas a mano por miles de filas** en las hojas que n8n escribe — el *append* considera una fórmula como contenido y empezaría a insertar los registros nuevos después de la última fórmula, dejando huecos y descuadrando todo. El `gid` de PAGOS (`1120954313`) está incrustado en el código del nodo "Preparar Enlaces Pago"; si algún día se recrea esa pestaña, hay que actualizarlo.

**Pendiente de tu lado:** escoger dónde hospedar estos archivos (Netlify o GitHub Pages, gratis) — te guío cuando quieras hacerlo. Mientras tanto puedes abrir `index.html` directamente en el navegador para probarlo.
