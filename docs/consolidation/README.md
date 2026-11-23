# Consolidación V1.4 — baseline funcional vigente

**Estado: VIGENTE.** DC01 se aprobó el 24/10/2026 (sección G). La V1.4 consolidada es la baseline funcional de PROC-REP.

| Ítem | Valor |
|---|---|
| Rama | `consolidacion/v1.4` de `rt-rma-app` (sin merge a `main`) |
| Punto de partida | Tag `v1.4-pre-consolidacion`: la V1.4 tal como estaba, sin commitear, sobre `main` `6c82639` |
| Decisiones | Del 23/10/2026, confirmadas por el responsable de producto |
| Commit aprobado | `b6cc3a5` (`b6cc3a53587376213cb3bbdaea66e13b5488e5c3`) |
| Etiqueta | `v1.4-baseline`, sobre el commit de cierre de DC01 |

No se modificó `rt-rma-mvp` ni el código del producto, no hubo push ni despliegue y no se tocó `main`.

Después de la auditoría focalizada sobre `f70d4f5` se aplicó una **corrección final, solo documental** (sección F), y sobre ese resultado se aprobó DC01.

| Documento | Contenido |
|---|---|
| `business/decisions/decision-log-v1.4.yaml` | Registro de decisiones, incorporaciones de UAT (DC16) y pendientes. Fuente de la trazabilidad. |
| [`matriz-trazabilidad-v1.4.md`](matriz-trazabilidad-v1.4.md) | Matriz decisión → regla → Feature → nodo → Scenario → estado de implementación, generada desde el registro. |
| [`diseno-logico-v1.4.md`](diseno-logico-v1.4.md) | Entidades, relaciones, estados, eventos, invariantes y transacciones de cada funcionalidad nueva o ampliada. |
| [`sincronizacion-dc02.md`](sincronizacion-dc02.md) | Copia generada con el hash del commit de origen y su verificación. |
| `docs/audits/repair-management-v1.4-transversal-audit.md` | Estado de cada hallazgo después de la consolidación. |

## A. Resumen

### Alcance, antes y después

| | Antes (`v1.4-pre-consolidacion`) | Consolidada |
|---|---|---|
| Nodos (funcionales) | 73 (69) | 76 (71) |
| Aristas | 135 | 142 |
| Reglas | 38 | 49 |
| Features | 9 | 11 (2 TRANSVERSALES) |
| Scenarios | 44 (3 HP, 36 VAR, 5 EXC) | 51 (3 HP, 43 VAR, 5 EXC) |

### Reglas

| Tipo de cambio | Reglas |
|---|---|
| Nuevas (11) | BR-REP-039 permisos · 040 administración y auditoría de configuración · 041 política de garantía y garantía por Detalle · 042 firmas · 043 consentimiento · 044 comunicaciones asistidas · 045 check-in de entrega · 046 ingreso inicial simplificado · 047 reparación «Otros» · 048 catálogo de equipos de Ventas · 049 stock operativo |
| Reemplazadas en parte (8) | BR-REP-009 (DC05) · 014 (DC07, DC08) · 016 (DC09) · 017 (DC10, DC11, fórmula única) · 018 (DC04, texto del MVP) · 021 (DC14) · 022 (DC20) · 025 (DC12) |
| Corregida (1) | BR-REP-003: el técnico, no Recepción, redefine (DC06) |
| Ampliadas (16) | BR-REP-004 · 011 · 012 · 015 · 019 · 020 · 023 · 024 · 027 · 028 · 030 · 031 · 033 · 034 · 036 · 038 |
| Solo renombre de estados (2) | BR-REP-006 · 008 |
| Sin cambios (11) | BR-REP-001 · 002 · 005 · 007 · 010 · 013 · 026 · 029 · 032 · 035 · 037 |

El renombre de estados es DC17: PENDIENTE pasa a DEFINIDO y EN_PROCESO a EN_PROGRESO.

### Proceso

**Nodos nuevos:**

- PROC-REP-036: vigencia de la garantía de origen (DC15B).
- PROC-REP-269: entrega bloqueada hasta el check-in (UAT-009).
- EVT-REP-998: ingreso en garantía no admitido.

**Aristas nuevas:**

- 180 → 212, reemplaza a 180 → 181 (cambio del MVP, DC04).
- 035 → 036, reemplaza a 035 → 040.
- 036 → 040 [Vigente] y 036 → 040 [Vencida, excepción autorizada].
- 036 → EVT-REP-998 [Vencida, sin excepción].
- 265 → 269 [Saldo en 0, falta el check-in] y 269 → 265 [Revalidar].
- 211 → 300 [Desistimiento solicitado de un Detalle ya interrumpido] y 211 → 305 [Desistimiento total solicitado, sin Ejecución activa] (DC07).

**Nodos modificados (28):** 030, 032, 035, 040, 046, 047, 060, 070, 120, 150, 180, 185, 200, 211, 212, 213, 245, 260, 265, 266, 267, 270, 271, 280, 300, 305, 306 y EVT-REP-999.

**Solo renombre:** 080, 125, 186 y 235.

**`actores_alternativos`:** 150 (RECEP), 213 (COORD), 267 (ADMIN) y 270 (RECEP).

### Features

- FEAT-REP-010, «Administración de configuración», y FEAT-REP-011, «Seguridad, roles y permisos», son nuevas y **TRANSVERSALES**. El schema admite ahora `kind: TRANSVERSAL` con `governed_nodes`, de forma retrocompatible.
- Se amplían las nueve Features existentes.
- El repositorio no tiene User Stories, que viven en los specs del producto. El alcance se expresa en `scope.includes/excludes`.

### Scenarios

**Nuevos:**

| ID | Caso | Decisión |
|---|---|---|
| VAR-REP-037 | Liberación de una Orden tomada por otro técnico con una Ejecución en curso | DC04, UAT |
| VAR-REP-038 | Garantía vencida sin excepción | DC15B |
| VAR-REP-039 | Garantía vencida con excepción autorizada | DC15B |
| VAR-REP-040 | Anulación de un Pago | DC10 |
| VAR-REP-041 | Cortesía total con Pagos previos | DC11 |
| VAR-REP-042 | Cancelación de un Detalle en ejecución | DC07B |
| VAR-REP-043 | Desistimiento total guiado | DC07C |

**Modificados:**

- HP-REP-001/002/003: 180 → 212 → 181.
- HP-REP-001: además registra el check-in antes de entregar.
- HP-REP-003: además valida la vigencia.
- VAR-REP-031 y VAR-REP-034: registran el check-in antes de la validación de entrega.

**Solo renombre:** VAR-REP-003, 028 y 029; EXC-REP-003, 004 y 005.

### Cambios propios del MVP incorporados

Los cambios que el MVP había hecho sobre V1.3 entraron como cambios identificados, sin copiar archivos:

1. `actores_alternativos`: en el schema, en el validador, en el visor y en 150/270 (DC03).
2. 180 → 212, el nombre de 212, los textos de 212/213 y BR-REP-018, y la liberación antes del primer Detalle (DC04).
3. 245 «Consolidar puntaje» y BR-REP-009 (DC05).
4. Los permisos de Recepción en FEAT-REP-004/008 (DC03).
5. El test de mecánica multidetalle del MVP (212 [Sí] → 181 forma parte del recorrido base).

En BR-REP-003, BR-REP-006 y EXC-REP-002 se conservó la redacción de V1.4, que es más completa. Las diferencias del MVP en esos tres puntos eran de redacción, no de contenido.

### Desvíos respecto de la propuesta del 23/10

1. **Casos dentro de un nodo.** La reutilización del Equipo por IMEI, el ajuste por Detalle, la versión nueva de un documento y el checklist con faltantes se resuelven dentro de un nodo o de una acción transversal. Por la convención del repositorio quedan como **casos funcionales** (ver más abajo), no como Scenarios. Por eso los IDs VAR-REP-037 a 043 se asignaron por orden de bloque.
2. **Check-in.** La UAT confirmó el check-in de entrega. Se modeló como el nodo PROC-REP-269, análogo a 266, más la acción transversal «Registrar check-in».
3. **Garantía vencida.** Se agregó el fin EVT-REP-998. La garantía vencida sin excepción no crea una Orden y no corresponde pasar por PROC-REP-268.
4. **Validador de Scenarios.** Ahora acepta cualquier nodo final para un Happy Path. Los tests siguen exigiendo que los tres Happy Paths terminen en EVT-REP-999.
5. **Reglas nuevas por DC16.** Se agregaron BR-REP-045 a 049, que la propuesta no preveía.

Estas elecciones se registraron para revisión en ABI-02, que se cerró al aprobar DC01.

## B. Matriz de trazabilidad

Ver [`matriz-trazabilidad-v1.4.md`](matriz-trazabilidad-v1.4.md). Es la misma información que el registro, en forma de tablas.

## C. Validaciones

`npm run validate:v1.4` corre la cadena completa:

- proceso, Features y referencias;
- Scenarios y mapeo Feature–Scenario;
- tests de Scenarios, de cierre comercial y de decisión del cliente;
- **`test:consolidation:v1.4`** (nuevo): una verificación por cada decisión y casos negativos de los validadores;
- **`validate:decisions:v1.4`** (nuevo): registro de decisiones, cobertura de lo nuevo, referencias en el texto y matriz al día;
- **`test:functional-copy`** (nuevo, DC02).

También pasan:

- `test:cliente-externo:v1.4`;
- los tres tests del explorador interactivo;
- la regresión V1.3 (`validate:v1.3`).

Las vistas generadas (`generated/`) se regeneraron.

**Diferencias esperadas respecto del estado previo:**

- **Tests de identidad contra V1.3** (`test-scenarios.ts`): ahora comparan aplicando el renombre DC17 y declaran cada regla, nodo, arista y Scenario que cambia, con su motivo. Todo lo no declarado sigue identico a V1.3.
- **Conteos fijos** (44 Scenarios, salidas de 211 y 265, visitas de 265): actualizados a la consolidación.
- **Mecánica multidetalle:** VAR-REP-037 es la única excepción declarada.
- **Textos que la consolidación reemplazó a propósito** (BR-REP-025 sobre el checklist, BR-REP-038 sobre quién devuelve, BR-REP-019): sus aserciones se actualizaron.
- **Replay comercial:** suma check-in, anulación y cortesía, y verifica la entrada a 266 en lugar de la salida.
- **Avisos del validador de referencias:** se mantienen los dos anteriores (FEAT-REP-005/BR-REP-007 y FEAT-REP-007/BR-REP-016, AUD-V14-007) y no hay nuevos.

## D. Decisiones abiertas

Están en `open_items` del registro y en la matriz. Ninguna se completó con una regla inventada.

| Impacto | IDs |
|---|---|
| Bloquean la aprobación | Ninguno abierto. ABI-01 (aprobación final) y ABI-02 (revisión de las elecciones de modelado) se cerraron con DC01 |
| Bloquean implementar la funcionalidad afectada | ABI-13 proveedor de WhatsApp de la etapa 2 (fuera de la macroiteración integral) · 38 política RMA inicial de cada Tipo de Reparación · 39 plazo de garantía sin check-in exigible fuera de RMA |
| Bloquean la migración a PostgreSQL | ABI-16 (AUD-V14-005, versiones de la definición) · 24 DNI duplicados históricos |
| Posteriores | ABI-11, 14, 15, 17, 19 a 21, 27 a 30 (29: solo los medios de devolución), 36 (motivo de la interrupción en una liberación ajena), 40 dinero no retirado y devoluciones posteriores a ENTREGADA · 41 hasta cuándo se corrigen los datos del ingreso, salvo el IMEI (DEC-AJ-06) · 42 qué dato del catálogo de Ventas es el Tipo de Equipo · 43 modelos que faltan en el catálogo técnico (línea iPhone 18), salvo el alta desde Configuración (DEC-AJ-12) |
| Cerrados después de la baseline | ABI-04, 18, 26 y 33, por las decisiones de la iteración 1; ABI-03, 05 a 10, 12, 22, 23, 25, 31, 32, 34, 35 y 37, por las de la macroiteración integral (sección H); ABI-53, por DEC-AJ-14 (ajustes funcionales, iteración 2) |

ABI-13 y ABI-29 se cerraron en parte: DEC-MI-08 decidió la etapa 1 de WhatsApp y DEC-MI-15 los motivos de cancelación y de interrupción; lo que no se decidió sigue en el mismo pendiente. ABI-38 a 41 se abrieron el 12/11/2026 con lo que esas decisiones no definen; ABI-42, el 15/11/2026, con lo que DEC-MI-16 no define; ABI-43 a 45, el 16/11/2026, con lo que las decisiones de UX de Recepción no definen; ABI-44 y 45 se cerraron ese mismo día con DEC-UX-14 y 13. ABI-53 se abrió el 19/11/2026 con lo que Configuración v2 no define; ABI-38 y 39 siguen abiertos: DEC-CFG-06 solo decide cómo se conservan y se inicializan los valores que hoy se aplican. ABI-41 se cerró en parte el 23/11/2026: DEC-AJ-06 decidió que el IMEI real se registra hasta la entrega, con motivo y auditoría; sigue abierto para los demás datos del ingreso. El mismo día, en la iteración 2 de los ajustes funcionales, DEC-AJ-14 cerró ABI-53 (jerarquía de insumos y compatibilidad con modelos) y DEC-AJ-12 cerró en parte ABI-43: Administración da de alta modelos desde Configuración; sigue abierto para la carga de la línea iPhone 18 y de los modelos posteriores a la exportación de Ventas.

Las mejoras que se postergaron (MEJ-01 a 04, de la auditoría M1, M3, M4 y M6) están en `improvements` del registro y en la matriz.

## E. Sincronización DC02

Ver [`sincronizacion-dc02.md`](sincronizacion-dc02.md).

## F. Corrección final previa a DC01

Resuelve los cuatro bloqueantes de la auditoría focalizada del 23/10/2026 sobre `f70d4f5`. Es solo documental: no agrega nodos, aristas ni estados y no cambia el código del producto.

| Ítem | Resolución |
|---|---|
| B1 · Check-in repetido | BR-REP-045 y los casos funcionales ya no dan por aprobado volver a registrar el check-in. Queda como comportamiento técnico de la implementación en UAT-I01 y como pendiente ABI-32: cuándo se puede corregir y cómo afecta al comprobante final. |
| B2 · Condición del check-in | BR-REP-045, PROC-REP-265, 269 y 270, FEAT-REP-008, BR-REP-017, los Scenarios y el diseño lógico dicen lo mismo: «con trabajos realizados y garantía aplicable». El criterio exacto de garantía aplicable quedó en ABI-02 y, al cerrarlo, se separó en ABI-37, con la interpretación provisional de la implementación, que no es una regla aprobada. |
| B3 · Garantía vencida | ABI-33 (garantía parcialmente vigente), ABI-34 (continuación como reparación paga vinculada al reclamo) y ABI-35 (registro del reclamo rechazado), vinculados a PROC-REP-036, EVT-REP-998 y FEAT-REP-001. Bloquean implementar DC15B, no aprobar DC01. |
| B4 · Liberación ajena | BR-REP-018, BR-REP-039, PROC-REP-212, PROC-REP-213, FEAT-REP-004 y VAR-REP-037: la liberación incluye la interrupción de una Ejecución en curso como excepción específica, sin permiso general para interrumpir, y queda auditada. El motivo exacto de esa interrupción queda en ABI-36. |
| M2 | BR-REP-041 y el diseño lógico dicen «check-in registrado como no realizado». |
| M5 | Dos casos funcionales nuevos: liberar antes del primer Detalle y liberar una Orden ajena sin Ejecución en curso. |
| M7 | Evidencia de cada incorporación de UAT, con la diferencia entre decisión confirmada y aceptación UAT formal (ver abajo). |
| M8 | ABI-09 conserva que la UAT aprobó aplicar descuentos desde Recepción. |
| M9 | BR-REP-024, 040, 044, 045 y 047 dejan de describir detalles de almacenamiento o de interfaz; lo retirado quedó en `technical_only` o en las notas de DC23 y DC25. |
| M1, M3, M4, M6 | Postergadas como MEJ-01 a 04. |

### Evidencia de aprobación de las incorporaciones de UAT (DC16)

- **CONFIRMADO** en `uat_items` significa decisión de negocio confirmada por el responsable funcional. **No es aceptación UAT formal**: los 16 `UAT-REP-XXX` de `rt-rma-mvp` siguen en PENDING (`consolidation.formal_uat_acceptance`).
- `approval_evidence`: pedidos y decisiones del responsable funcional, por título y fecha. No están versionados en los repositorios.
- `confirmed_by`: decisiones de este registro que lo confirman, versionadas.
- `implemented_in`: commits de `rt-rma-mvp` que lo implementaron. Prueban la implementación, no la aprobación.

`validate:decisions:v1.4` exige commits para todo ítem CONFIRMADO y que la aceptación formal esté declarada.

## G. Aprobación de la baseline (DC01)

| Ítem | Valor |
|---|---|
| Decisión | DC01, APROBADA |
| Fecha | 24/10/2026 |
| Responsable | Ismael Darruiz, responsable de producto |
| Commit aprobado | `b6cc3a5` de `consolidacion/v1.4` |
| Etiqueta | `v1.4-baseline`, sobre el commit de cierre |
| Registro | `consolidation.approval` en `business/decisions/decision-log-v1.4.yaml` |

El commit de cierre solo agrega gobierno; el contenido funcional es el del commit aprobado:

- estado VIGENTE y datos de la aprobación;
- `status: approved` en el proceso y en las 49 reglas de V1.4, como en V1.2;
- ABI-01 y ABI-02 cerrados con su resolución;
- ABI-37 separado de ABI-02 antes del cierre: el criterio de garantía aplicable del check-in. Bloquea implementar la política de garantía, no la aprobación.

Las Features y los Scenarios conservan `status: draft`. En este repositorio ese campo describe su propio ciclo de definición, igual que con V1.2.

La aprobación **no** aprueba:

- los casos de UAT pendientes: UAT-I18 sigue PENDIENTE y UAT-I19 NO_FUNCIONAL;
- la aceptación UAT formal, que sigue PENDIENTE;
- ninguno de los pendientes abiertos, ABI-03 a 37.

## H. Decisiones posteriores a la baseline

Se agregan al registro sin cambiar la aprobación de DC01. Cada una cita sus reglas, nodos, Features y Scenarios, y la matriz las incluye.

| Decisión | Fecha | Qué decide | Cierra |
|---|---|---|---|
| DC31 | 09/11/2026 | Cancelar Detalles no cancela la Orden; la cancelación de la Orden es explícita y terminal | - |
| DEC-IT1-01 | 11/11/2026 | La excepción de garantía vencida la autorizan Recepción, Coordinación RMA o Administración; el Técnico no | ABI-04 |
| DEC-IT1-02 | 11/11/2026 | Cortesía total o parcial, con el mismo Ajuste Comercial; la otorgan, modifican o quitan esos tres roles | ABI-26 y la parte de cortesía de ABI-09 |
| DEC-IT1-03 | 11/11/2026 | La vigencia de la garantía RMA y su excepción son por Detalle reclamado | ABI-33 |
| DEC-IT1-04 | 11/11/2026 | Al interrumpir para cancelar: reversibilidad Sí o No y descripción obligatoria del estado del trabajo | ABI-18 |
| DEC-IT1-05 | 11/11/2026 | Solicitud de desistimiento e interrupción con cancelación efectiva, cada una con su responsable | - |

Las DEC-IT1 se aprobaron para cerrar la iteración 1 de `rt-rma-mvp` (rama `feat/iteracion-1-alineacion-v14`).

### Decisiones de la macroiteración integral (12/11/2026)

Aprobadas por el responsable de producto para la macroiteración integral de `rt-rma-mvp` (rama `feat/macro-integral`). Su estado de implementación está en el registro (`implementation`) y en la sección J. No agregan nodos, aristas ni estados: cambian el texto de las reglas, de los nodos, de las Features y de VAR-REP-038.

| Decisión | Qué decide | Cierra | Abre |
|---|---|---|---|
| DEC-MI-01 | Garantía por Tipo de Reparación: plazo con check-in realizado y no realizado (90 y 30 días iniciales) y política para trabajos dentro de una garantía RMA (nuevo plazo, tiempo restante o sin garantía). El ajuste manual prevalece. El check-in se exige solo si algún trabajo realizado tiene garantía mayor a cero | ABI-03, 37 | ABI-38, 39 |
| DEC-MI-02 | Registro independiente de reclamos de garantía; un reclamo rechazado puede continuar como Orden CLIENTE_EXTERNO paga vinculada, sin duplicados | ABI-34, 35 | - |
| DEC-MI-03 | DESCUENTO y CORTESIA por Recepción, Coordinación RMA y Administración; ajustes por Orden o por Detalle sin prorrateo; un ajuste por debajo de lo cobrado deja saldo a favor | ABI-09, 10 | - |
| DEC-MI-04 | Recepción y Administración registran recepción física, no recibido, devolución sin reparar y entrega | ABI-06 | - |
| DEC-MI-05 | El check-in se corrige antes de la entrega con motivo; versiones conservadas, rige la última, comprobante nuevo | ABI-32 | - |
| DEC-MI-06 | Firma opcional en todos los documentos, en pantalla o foto del documento firmado | ABI-08 | - |
| DEC-MI-07 | Corrección de los datos del ingreso por Recepción, Coordinación RMA y Administración, con motivo y auditoría; confirma UAT-I18 | ABI-25 | ABI-41 |
| DEC-MI-08 | WhatsApp asistido con cinco plantillas iniciales, mensaje editable y confirmación manual; consentimiento expreso y revocable para marketing | ABI-31 y la etapa 1 de ABI-13 | - |
| DEC-MI-09 | Compras: Solicitud → Orden de compra → Recepciones parciales → Ingreso de stock, en un proceso propio fuera de PROC-REP | ABI-12 | - |
| DEC-MI-10 | Lote por tipo de insumo, serie cuando corresponda; movimientos de reserva, consumo, devolución y desperdicio | ABI-22 | - |
| DEC-MI-11 | Equipo por IMEI, después por número de serie, si no identidad nueva; nunca por similitud; corrección auditada | ABI-05 | - |
| DEC-MI-12 | Permisos configurables por rol; rol habilitante registrado; los permisos implementados son la configuración inicial; siempre un administrador | ABI-23 | - |
| DEC-MI-13 | Catálogos administrados con permisos, auditoría y referencias históricas | - | - |
| DEC-MI-14 | Retiro demorado a los 30 días de avisar el equipo listo, configurable; alerta sin cerrar la Orden ni disponer del equipo | ABI-07 | ABI-40 |
| DEC-MI-15 | Catálogos separados de motivos de cancelación y de interrupción; «Otro» con descripción; versión histórica | ABI-29, salvo los medios de devolución | - |
| DEC-MI-16 | El Tipo de Equipo del checklist viene del catálogo de Ventas de Gestión RT; RMA configura solo las preguntas y la Orden conserva el tipo elegido (aprobada el 15/11/2026, completa DC12) | - | ABI-42 |

Fuera del alcance: la vinculación o integración de equipos con Gestión RT (salvo la lectura del catálogo de tipos de equipo, DEC-MI-16), la integración con ventas de Gestión RT, el proveedor automático de WhatsApp, los envíos automáticos de marketing, el gemelo digital y Odoo.

Dos lecturas que conviene confirmar: DEC-MI-04 no nombra la regularización de PROC-REP-271, que se trata como el registro de uno de sus eventos, con el permiso de la configuración inicial (DEC-MI-12); y DEC-MI-05 no dice quién corrige el check-in, que también parte de esa configuración inicial.

### Decisiones de la iteración de UX de Recepción (16/11/2026)

Aprobadas por el responsable de producto para la iteración de mejoras funcionales y de UX de Recepción de `rt-rma-mvp` (rama `feat/ux-recepcion`). No agregan nodos, aristas ni estados: cambian el texto de BR-REP-017, 022, 046 y 048 y dónde se ofrecen acciones existentes.

| Decisión | Qué decide | Abre |
|---|---|---|
| DEC-UX-01 | Los modelos del catálogo técnico vienen de Ventas; se completan con una exportación nueva, sin inventar ni duplicar | ABI-43 |
| DEC-UX-02 | Sin IMEI, el identificador interno del Equipo, visible en la Orden y en el comprobante; el IMEI real se asocia después | - |
| DEC-UX-03 | Un solo campo de Observaciones del equipo en la recepción; las Órdenes anteriores conservan sus datos | - |
| DEC-UX-04 | Trabajo inicial opcional desde el alta, con el mismo comando y controles | - |
| DEC-UX-05 | Imprimir el comprobante con el mismo PDF, sin emitir otro | - |
| DEC-UX-06 | Comprobante con DNI (o «sin DNI»), identificador, observaciones y espacio para firmar; aviso previo sin bloquear | - |
| DEC-UX-07 | Firma opcional ofrecida junto al comprobante de ingreso | - |
| DEC-UX-08 | Recargo porcentual por medio de pago (Transferencia 2 %), copiado en cada pago y cobrado aparte del saldo | ABI-44 y ABI-45 (cerrados por DEC-UX-14 y 13) |
| DEC-UX-09 | Cancelar el trabajo en cada trabajo; cancelar la Orden en Más acciones | - |
| DEC-UX-10 | Resultado técnico derivado, sin estados nuevos | - |
| DEC-UX-11 | Acceso directo al WhatsApp asistido desde la Orden | - |
| DEC-UX-12 | Cabecera con número, nombre y teléfono del cliente y acciones | - |
| DEC-UX-13 | El recargo se incorpora al importe final de cada Detalle, en proporción a sus importes; sin línea aparte en el comprobante (cierra ABI-45) | - |
| DEC-UX-14 | La devolución reintegra la parte proporcional del recargo de su pago (cierra ABI-44) | - |

DEC-UX-03 y DEC-UX-04 se revisaron el 16/11/2026: el texto único lleva una marca explícita y no se copia al estado físico; el alta y el trabajo inicial son una sola operación.

### Decisiones de Configuración v2 (19/11/2026)

Aprobadas por el responsable de producto para la iteración Configuración v2 de `rt-rma-mvp` (rama `feat/configuracion-v2`): D1 a D8, los ajustes de la revisión y DF-1 a DF-5 de `docs/configuracion-discovery.md` de ese repositorio. No agregan nodos, aristas ni estados: cambian el texto de BR-REP-033, 039, 040, 041, 044 y 049, y lo que la pantalla deja de mostrar se conserva con su valor y sus reglas. Su implementación está en el registro (`implementation`) y en la matriz.

| Decisión | Qué decide | Abre |
|---|---|---|
| DEC-CFG-01 | Códigos generados por el sistema en catálogos, compras, reclamos y checklist; únicos sin distinguir mayúsculas, inmutables, con huecos admitidos; los existentes no cambian y el informado por un cliente anterior se respeta | - |
| DEC-CFG-02 | Permisos solo por rol; cada acción y consulta exige su permiso en el servidor; los roles fijos pasan a su permiso con el mismo predeterminado | - |
| DEC-CFG-03 | Un permiso por catálogo operativo y otro para los precios, al inicio solo de Administración; lo sensible queda fijo para Administración; cada acción requiere su consulta y ningún permiso queda sin roles | - |
| DEC-CFG-04 | Compras por acción (solicitar, crear, confirmar, cancelar confirmadas, recibir, proveedores) con los roles que tenía la gestión de Compras (DF-4); el creador descarta su borrador (DF-5) | - |
| DEC-CFG-05 | Configuración por funcionalidad, cada sección con su permiso; altas breves sin campos de código | ABI-53 |
| DEC-CFG-06 | Tipos con solo la garantía con y sin check-in; el plazo genérico y la política RMA se conservan sin pantalla (DF-1, DF-2) | - |
| DEC-CFG-07 | El plazo del retiro demorado sale de la pantalla y sigue rigiendo | - |
| DEC-CFG-08 | Solo las plantillas de ingreso y de equipo listo para retirar, en Configuración y en la Orden; las demás se conservan (DF-3) | - |

### Decisiones de ajustes funcionales del feedback de UAT (23/11/2026)

Aprobadas por el responsable de producto para la iteración de ajustes funcionales de `rt-rma-mvp` (rama `feat/ajustes-funcionales-uat`): D-01 a D-09 de `docs/ajustes-funcionales-discovery.md` de ese repositorio; DEC-AJ-NN corresponde a D-NN. No agregan nodos, aristas ni estados. PROC-REP-260 deja de ser obligatorio sin cambiar el grafo: la secuencia 250 → 260 → 265 se recorre con o sin aviso, y el aviso se registra solo si se dio. Cambian el texto de BR-REP-017, 022, 023, 028, 031 a 033, 039 a 041 y 044 a 046; de PROC-REP-030, 032, 045, 056, 060, 260, 265, 269, 270 y 280; de FEAT-REP-001, 002, 008, 010 y 011; de VAR-REP-001 y de un dato de HP-REP-003. Su implementación está en el registro (`implementation`) y en la matriz.

| Decisión | Qué decide | Cierra |
|---|---|---|
| DEC-AJ-01 | Permiso de consulta configurable «Consultar la información técnica de la Orden» (Técnico, Coordinación RMA y Administración); sin él, el detalle de la Orden oculta antecedentes, ejecuciones, insumos e historial técnico. Es presentación | - |
| DEC-AJ-02 | Confirma BR-REP-032: el trabajo adicional espera la autorización del cliente solo en CLIENTE_EXTERNO | - |
| DEC-AJ-03 | Avisar al cliente deja de ser obligatorio para entregar, en toda entrega al cliente; el camino RT_INTERNO no cambia; el retiro demorado corre desde que la Orden está lista para retirar; el envío confirmado de «equipo listo para retirar» registra el aviso | - |
| DEC-AJ-04 | Un solo «Comprobante de entrega y garantía» con los términos y condiciones, sin certificado aparte para las entregas nuevas; el check-in faltante se registra en la misma confirmación de la entrega; el cobro sigue aparte, con saldo exactamente 0 | - |
| DEC-AJ-05 | Ingreso sin trabajos estandarizados por el camino de revisión técnica, con «Trabajo solicitado» en texto libre; el comprobante de recepción confirma la custodia en el mismo acto | - |
| DEC-AJ-06 | «IMEI no disponible»: el equipo se identifica con su identificador interno (DEC-UX-02); el IMEI real se registra después, hasta la entrega, con motivo y auditoría | ABI-41 para el IMEI |
| DEC-AJ-07 | Pregunta obligatoria al ingresar sobre la verificación de funcionalidades (Sí o No, observaciones opcionales); informativa, se muestra en el check-in de entrega y no cambia la garantía | - |
| DEC-AJ-08 | «Crear y generar el comprobante» con el canal presencial preseleccionado; Imprimir como acción principal del visor | - |
| DEC-AJ-09 | Datos de la empresa y términos y condiciones versionados, administrados por Administración; la garantía real de cada trabajo en los documentos (P-04); «¿Retira otra persona?» con nombre, apellido y teléfono, sin vínculo ni DNI y sin efecto sobre la garantía (P-05) | - |

### Decisiones de ajustes funcionales, iteración 2 (23/11/2026)

Aprobadas por el responsable de producto para la iteración 2 (bloques 5 a 8) de los ajustes funcionales de `rt-rma-mvp` (rama `feat/ajustes-funcionales-uat`): D-10 a D-14 de la sección 11.1 de `docs/ajustes-funcionales-discovery.md` de ese repositorio; DEC-AJ-NN corresponde a D-NN y agrupa sus puntos. D-12.2, D-13.1, D-14.3 y D-14.4 se aprobaron modificadas respecto de la propuesta: rige el texto aprobado. Cada decisión separa en sus notas las «precisiones de implementación» que definió la coordinación del desarrollo para cerrar huecos del texto aprobado. No agregan nodos, aristas ni estados. Cambian el texto de BR-REP-015, 016, 031, 039, 040 y 047 a 049; de PROC-REP-030, 070, 075, 080, 127, 185, 270 y 280; de FEAT-REP-001, 002, 003, 005, 007, 008, 010 y 011, y de VAR-REP-041. BR-REP-002, 005 y 006, PROC-REP-210 y EXC-REP-001 y 003 conservan el texto de V1.3, que las pruebas exigen sin cambios: lo que DEC-AJ-14 agrega a la factibilidad, la reserva y los movimientos está en BR-REP-049 y en PROC-REP-080 y 185. Ninguna está implementada todavía (registro, `implementation`, y matriz).

| Decisión | Qué decide | Cierra |
|---|---|---|
| DEC-AJ-10 | Un solo Ajuste Comercial (DESCUENTO o CORTESÍA) con una acción única y permisos por clase (cambiar o quitar exige los dos); corregir y revertir sin borrar registros, con el permiso «Revertir un ajuste comercial», inicialmente solo de Administración; nunca después de la entrega; evidencia del precio original, el importe y el final, y de los recálculos; comprobantes con el ajuste por trabajo | - |
| DEC-AJ-11 | Stock mínimo opcional por insumo, comparado con el disponible (suficiente, bajo mínimo, bajo mínimo con reposición solicitada); indicador y filtro en Inventario, aviso en Inicio y sugerencia de reposición sin duplicar solicitudes ni comprar automáticamente | - |
| DEC-AJ-12 | Tipo de Reparación, Modelo de equipo y Precio separados: precio único o por modelo, sin respaldo genérico; sin precio de catálogo, precio manual justificado y autorizado (D-12.2 modificada); la marca del insumo no cambia el precio; el Detalle copia nombre, modelo y precio; Administración da de alta modelos; cambio de modelo antes y después de autorizar | ABI-43 en parte |
| DEC-AJ-13 | Importación de precios por modelo desde Excel, CSV o celdas pegadas (D-13.1 modificada), como matriz por códigos; solo tipos y modelos existentes, celdas vacías sin efecto; vista previa y todo o nada; primero iPhone | - |
| DEC-AJ-14 | Cada insumo es un SKU real con categoría, subcategoría, fabricante, variante y modelos compatibles; la marca o calidad no crea otro Tipo ni cambia el precio (D-14.3 modificada); la pieza concreta se elige antes de reservar y se sustituye con trazabilidad (D-14.4 modificada); sin mover existencias | ABI-53 |

## I. Macroiteración de desarrollo funcional (12/11/2026)

Implementación en `rt-rma-mvp` (rama `feat/macro-v14`) sin decisiones nuevas: solo lo que la baseline y el registro ya definen. El estado de cada decisión está en el registro (`implementation`) y en la matriz.

| Módulo | Implementado | Queda pendiente de una decisión |
|---|---|---|
| Evaluación técnica | BR-REP-035/036 (182 → 183 → 184), VAR-REP-019, descarte técnico, reparaciones adicionales del técnico (PROC-REP-128, BR-REP-037) | - |
| Desistimiento total | DC07C y VAR-REP-043: solicitud con una Ejecución activa y cancelación conjunta al interrumpir | - |
| Garantías | - | ABI-03, ABI-34, ABI-35, ABI-37 |
| Comercial | - | ABI-09, ABI-10; los DNI duplicados históricos (ABI-24) exigen revisar datos reales |
| Configuración | DC23 y DC23AUD para Tipos de Reparación y Mesas de trabajo, con auditoría e historial de precios | Delegación por permisos (DC08); políticas de garantía (ABI-03); plantillas (ABI-13) |
| Antecedentes del equipo | Consulta por IMEI o número de serie (BR-REP-022) | Reutilización confirmada y equipos sin IMEI (ABI-05) |
| Comunicaciones | - | ABI-13 (plantillas y disparadores) y ABI-31 (consentimiento) |
| Compras y lotes | - | ABI-12 |
| Usuarios con varios roles | - | Sin pendiente que lo bloquee (DC27A); no entró en la macroiteración |
| Recepción y documentación | - | Checklist (DC12) sobre la configuración; firma (DC26, ABI-08); consentimiento (ABI-31); custodia (ABI-06) |
| Reportes | Primera versión operativa, sin umbrales ni indicadores nuevos (DC29) | Diseño completo (ABI-15) |

La columna de pendientes describe el estado al cerrar `feat/macro-v14`. Las decisiones de la macroiteración integral (sección H) resolvieron después casi todos esos pendientes, que pasan a implementarse en `feat/macro-integral`:

| Módulo | Decidido el 12/11/2026 | Sigue abierto |
|---|---|---|
| Garantías | DEC-MI-01 (ABI-03, 37) y DEC-MI-02 (ABI-34, 35) | ABI-38 política RMA inicial de cada Tipo; ABI-39 plazo sin check-in exigible fuera de RMA |
| Comercial | DEC-MI-03 (ABI-09, 10) | ABI-24 (DNI duplicados, datos reales); ABI-40 dinero no retirado y devoluciones posteriores a ENTREGADA |
| Configuración | DEC-MI-12 (delegación por permisos, ABI-23), DEC-MI-13 (catálogos), DEC-MI-01 (políticas de garantía), DEC-MI-08 (plantillas) y DEC-MI-15 (motivos) | ABI-29, solo los medios de devolución |
| Antecedentes del equipo | DEC-MI-11 (ABI-05) | - |
| Comunicaciones | DEC-MI-08 (ABI-31 y la etapa 1 de ABI-13) y DEC-MI-14 (recordatorio y retiro demorado, ABI-07) | ABI-13, solo el proveedor de la etapa 2, fuera de alcance |
| Compras y lotes | DEC-MI-09 (ABI-12) y DEC-MI-10 (ABI-22) | - |
| Usuarios con varios roles | DEC-MI-12 | - |
| Recepción y documentación | DEC-MI-06 (ABI-08), DEC-MI-04 (ABI-06), DEC-MI-05 (ABI-32) y DEC-MI-07 (ABI-25, UAT-I18) | ABI-41 hasta cuándo se corrigen los datos del ingreso |

## J. Macroiteración integral (13/11/2026)

Implementación en `rt-rma-mvp` (rama `feat/macro-integral`) de las decisiones DEC-MI-01 a 16 y DC12. DEC-MI-16 se aprobó el 15/11/2026, durante la implementación. El estado de cada decisión está en el registro (`implementation`) y en la matriz.

| Módulo | Implementado | Commit | Sigue abierto |
|---|---|---|---|
| Roles y permisos | DEC-MI-12, DC27A, DC27B, DC08, DC03, DP-01, DP-02, DC10, DC18B y DEC-MI-04: varios roles por usuario, permisos por rol configurables con los predeterminados, rol habilitante en el historial, consultas de Órdenes e inventario configurables, nunca sin un Administrador | `c47903e`, `c973bb0` | - |
| Comercial | DEC-MI-03 y DC09: ajuste por Orden o por Detalle, saldo a favor y devolución antes de entregar | `85f42cf` | ABI-24, ABI-40 |
| Garantías | DEC-MI-01, DC15A, DEC-MI-05 y DEC-MI-07: plazos por Tipo, política RMA, check-in con motivo, corrección del ingreso auditada | `cc46121`, `7a79d97` | ABI-38, ABI-39, ABI-41 |
| Reclamos | DEC-MI-02: reclamo rechazado y continuación paga vinculada | `75948ac` | - |
| Motivos y retiro demorado | DEC-MI-15, DEC-MI-14 y los parámetros de DEC-MI-13 | `ac7a56d` | ABI-29 (medios de devolución), ABI-40 |
| Comunicaciones | DEC-MI-08, DC25 (etapa 1) y DC30 | `b4dd52c` | ABI-13, solo el proveedor de la etapa 2 |
| Firmas | DEC-MI-06 y DC26 | `6a199dc` | - |
| Identidad del equipo | DEC-MI-11 y DC20 | `c4ca1fd` | - |
| Catálogos | DEC-MI-13, DC23 y DC23AUD: Tipos, Mesas, políticas de garantía, permisos, motivos, parámetros, plantillas, insumos con control y precio, proveedores y checklist, con auditoría | `5c0536d`, `8699dbd`, `3434453`, `c8cd64f` | - |
| Compras | DEC-MI-09 y DC24: solicitudes manuales o sugeridas y confirmadas, órdenes de compra sin aprobación, recepciones parciales con ingreso de stock, último costo e histórico | `3434453` | - |
| Lotes y desperdicio | DEC-MI-10 y DC24LOT: control por lote o serie, stock sin lote identificado para el existente, desperdicio y devolución | `8699dbd` | - |
| Checklist de recepción | DC12 y DEC-MI-16: tipos de equipo copiados del catálogo de Ventas (solo lectura, sin alta ni edición en RMA), preguntas por tipo con vigencia y orden, checklist opcional con copia del tipo y de las preguntas y versiones, advertencia por información faltante que no bloquea | `c8cd64f`, `ef79e45` | ABI-42 |

**Dependencia pendiente (DEC-MI-16, ABI-42).** La tabla de Ventas que RMA ya lee (`raw_TipoProducto`, con el mismo origen de solo lectura de BR-REP-048) no tiene una entidad Tipo de Equipo: `tp_categoria` mezcla línea de marca y tipo, `tp_subcat_1` y `tp_gp` incluyen la condición nuevo o usado, y `tp_id` es el producto completo. La implementación copia los tipos desde la columna que se configure (`RMA_TIPO_EQUIPO_CAMPO`), que queda sin definir: hasta que Gestión RT indique la columna, o una tabla de tipos con identificador estable, no hay tipos y el checklist no se ofrece ni se pide.

## Glosario de entidades, estados y actores

**Actores** (`business/actors/actors.yaml`, sin cambios): ACT-ADMIN Administración, ACT-RECEP Recepción, ACT-TECH Técnico, ACT-COORD Coordinador RMA, ACT-CLIENT Cliente, ACT-SYSTEM Sistema.

- Un nodo declara su actor principal y, cuando corresponde, `actores_alternativos`. Son los responsables predeterminados.
- El permiso efectivo es configurable (BR-REP-039).
- Un usuario puede tener varios roles.

**Entidades principales:**

| Entidad | Qué es |
|---|---|
| Orden de Reparación | Unidad de gestión; un equipo físico. |
| Detalle de Reparación | Unidad técnica de trabajo, con definición vigente e historial de definiciones. |
| Ejecución | Trabajo de un técnico sobre un Detalle. |
| Toma | Participación activa de un técnico en la Orden. |
| Mesa de trabajo | Nombre visible de la Estación: es la misma entidad. |
| Insumo, Movimiento de insumo | Stock y sus movimientos. |
| Cliente | Identificador interno, DNI opcional, nombre y apellido en un campo, clasificación Minorista/Mayorista. |
| Equipo | Identidad física: identificador interno, IMEI y número de serie. |
| Producto del catálogo de Ventas | Referenciado por `tp_id`. |
| Ajuste Comercial | CORTESIA o DESCUENTO, por Orden o por Detalle. |
| Pago, Anulación de pago, Devolución de dinero | Movimientos financieros de la Orden. |
| Documento y Versión de documento | ING, AUT, recepción, final y garantía. |
| Evidencia de firma | Firma en pantalla o archivo firmado, ligada a una versión. |
| Evento de custodia | Recepción confirmada, no recibido, regularización, devolución o entrega. |
| Check-in | Verificación de funciones básicas: realizado o no realizado. |
| Garantía del Detalle | Política aplicada, sugerido, definitivo, ajustes y vencimiento. |
| Solicitud de desistimiento, Cancelación | La cancelación tiene tipo: administrativa, descarte técnico o desistimiento del cliente. |
| Permiso, Rol, Cambio de configuración | Seguridad y auditoría de la configuración. |
| Consentimiento, Envío asistido, Plantilla de mensaje | Comunicaciones con el cliente. |

**Estados del Detalle** (DC17): DEFINIDO, EN_PROGRESO, COMPLETO y CANCELADO.

- Condiciones de un DEFINIDO: BLOQUEADO_POR_RECURSOS y REQUIERE_DEFINICION.
- Autorización del cliente, en una dimensión aparte: PENDIENTE_AUTORIZACION, AUTORIZADO y RECHAZADO.

**Hitos de la Orden:** REQUERIMIENTO, EN_REVISION, HABILITADA, EN_COLA, EN_REPARACION (al iniciar una Ejecución), REPARACION_LISTA, ENTREGADA y CANCELADA. El resultado SIN_REPARACION es un desenlace, no un hito.

**Situación técnica derivada** (resolver BR-REP-012): SIN_DETALLES, TODO_CANCELADO, COMPLETA, EN_EJECUCION, ABIERTA_TRABAJABLE, REQUIERE_REVISION, PENDIENTE_AUTORIZACION y PENDIENTE_RECURSOS, más los bloqueos.

**Custodia** (DC18): sin custodia, bajo custodia, ya devuelto y recepción física sin confirmar.

## Casos funcionales que se resuelven dentro de un nodo (no son Scenarios)

Se verifican como casos de prueba de la funcionalidad. No declaran un recorrido propio del grafo.

| Caso | Dónde | Regla |
|---|---|---|
| Cliente existente por DNI: se muestra y se reutiliza con «Usar estos datos»; un DNI repetido no crea otro Cliente | PROC-REP-030 | BR-REP-020 |
| Cliente nuevo sin proveedor externo habilitado: carga manual sin bloqueo | PROC-REP-030 | BR-REP-021 |
| Equipo con IMEI conocido: Recepción confirma la reutilización y se vincula el historial; si no confirma, Equipo nuevo | PROC-REP-030 | BR-REP-022 |
| Equipo elegido del catálogo (conserva el `tp_id`) o cargado a mano; catálogo sin copia sincronizada | PROC-REP-030 | BR-REP-048 |
| Checklist con verificaciones sin registrar: advertencia y confirmación de continuar | PROC-REP-032 | BR-REP-024, 025 |
| Undécima fotografía rechazada; fotografía descartada antes de guardarla, que no se guarda | PROC-REP-032 | BR-REP-024 |
| Nota interna que no aparece en el comprobante ING | PROC-REP-032 / 060 | BR-REP-023 |
| Detalle «Otros» con descripción y precio manual | PROC-REP-070 | BR-REP-047 |
| Doble clic al generar el comprobante de ingreso: sin documentos ni registros duplicados | PROC-REP-046 / 060 | BR-REP-046 |
| Comprobante AUT con autorización parcial y nueva versión al autorizar otro Detalle | PROC-REP-046 | BR-REP-031 |
| Corrección de un documento: versión nueva con motivo y referencia; la anterior no se borra | 060 / 280 | BR-REP-031 |
| Ajuste Comercial DESCUENTO por Detalle (porcentaje o importe) que no supera su importe | 265 / 280 | BR-REP-016 |
| Cambio de prioridad por un técnico, trazado con valores anterior y nuevo | Orden en cola o en reparación | BR-REP-034 |
| Liberar la Orden antes de iniciar el primer Detalle: se cierra la toma y la Orden vuelve a la cola | 180 → 212 [No] → 213 | BR-REP-018 |
| Liberar una Orden tomada por otro técnico sin Ejecución en curso: advertencia con el titular, confirmación, motivo y auditoría; la Orden vuelve a la cola | 212 [No] → 213 | BR-REP-018, 039 |
| Check-in registrado como no realizado: garantía sugerida de 30 días por Detalle; un ajuste manual previo no se pisa al registrarlo | 269 | BR-REP-041, 045 |
| Ingreso y ajuste negativo de stock con confirmación; revalidación de una Orden con un Detalle bloqueado por recursos | Inventario / 120 | BR-REP-049 |
| Inicio de Ejecución rechazado por recepción física sin confirmar, sin movimientos | 185 | BR-REP-033 |
| Mensaje asistido de aviso: queda en el historial sin marcarse como enviado | 260 | BR-REP-044 |
| Corrección del check-in antes de entregar, con motivo: rige la última versión y el comprobante final se emite como versión nueva (DEC-MI-05) | 269 / 280 | BR-REP-045, 031 |
| Orden de CLIENTE_EXTERNO cuyos trabajos realizados tienen todos garantía 0: se entrega sin check-in (DEC-MI-01) | 265 | BR-REP-045, 041 |
| Reclamo de garantía rechazado que Recepción continúa como reparación paga: una sola Orden CLIENTE_EXTERNO nueva, vinculada al reclamo, con cliente, equipo y motivo precargados (DEC-MI-02) | 036 → EVT-REP-998; después 030 de la Orden nueva | BR-REP-019 |
| Equipo sin IMEI con número de serie conocido; varias coincidencias y Recepción indica «Ninguno» (DEC-MI-11) | 030 | BR-REP-022 |
| Retiro demorado: vence el plazo desde el aviso de equipo listo, la Orden queda marcada y abierta (DEC-MI-14) | 260 → 265 / 270 | BR-REP-033, 044 |
