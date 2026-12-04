# Resumen consolidado de solicitudes y trabajo realizado — SGPI-Fondos-VIE-Reparaciones

## Propósito

Este documento unifica y redacta de forma profesional las solicitudes atendidas en el proyecto **SGPI-Fondos-VIE-Reparaciones**, junto con las soluciones técnicas implementadas en cada bloque. Reúne tres conjuntos de solicitudes: (i) las correcciones funcionales del sistema; (ii) las solicitudes sobre el Formulario Form-04 y la carga documental hacia SeaweedFS/S3; y (iii) las solicitudes de accesibilidad previas al trabajo del informe. Con el fin de mantener el documento conciso y legible, las peticiones reiteradas sobre un mismo inconveniente (como ajustes sucesivos de alto contraste, correcciones de rutas/estados o restauraciones puntuales) se agruparon en una sola entrada, omitiendo interacciones operativas menores.

---

# Parte I — Correcciones funcionales del sistema

## 1. Corrección de acceso al Dashboard del Investigador y error en exploración de propuestas

### Prompt profesionalizado
> Diagnosticar y corregir el enrutamiento inicial del rol **Investigador Coordinador** para que el botón de inicio dirija a su panel principal (`InvestigadorDashboard`), y resolver el error `500 Internal Server Error` producido al consultar el endpoint `GET /investigador/propuestas/explorar`.

### Trabajo realizado
- En `05_Codigo_Fuente/frontend/src/App.jsx`, se corrigió la lógica de redirección en `DashboardRedirect` para renderizar `InvestigadorDashboard` como vista principal del investigador en lugar de redirigir a rutas incorrectas o inexistentes.
- En `05_Codigo_Fuente/backend/src/api/routers/investigador/propuestas.py`, se añadió la importación faltante del modelo `Propuesta`, eliminando el `NameError` en `explorar_propuestas`.

---

## 2. Validación de equipo contra base de datos, convocatorias activas y navegación institucional

### Prompt profesionalizado
> Integrar la gestión de equipos de investigación y convocatorias con datos reales de la base de datos: restringir el registro de integrantes a usuarios existentes, persistir colaboradores internos y externos, impedir la creación de propuestas en convocatorias cerradas, corregir errores de mapeo SQL y rutas rotas de navegación hacia el login (Equipos y Vinculación), y retirar el banner fijo de plazo junto con el botón redundante de inicio en Vinculación.

### Trabajo realizado
- **Equipo de investigación contra BD**: Se expuso la lista de investigadores activos del TEC en el catálogo del formulario (`/investigador/propuestas/catalogos/formulario`) y se sustituyó la entrada de texto libre por selectores validados en el Paso 7 de `FormularioProyecto.jsx` e `InvestigadorEquipos.jsx`, junto con la persistencia completa de integrantes y colaboradores externos en BD.
- **Convocatorias y modelo SQL**: Se removieron valores fijos en convocatorias, se bloqueó la creación de propuestas en convocatorias cerradas y se corrigió la errata de columna `tienefinanciamientoprevio` en `05_Codigo_Fuente/backend/src/models/propuesta_contenido.py` que generaba error 500 al abrir propuestas.
- **Navegación y limpieza visual**: Se alinearon las rutas entre `Sidebar.jsx` y `App.jsx` para Equipos (`/dashboard/equipo`, `/dashboard/equipos`) y Vinculación (`/dashboard/bandeja-evaluacion`, `/dashboard/vinculacion`, etc.), evitando expulsiones al login; además se retiró el banner fijo de plazo ordinario y el enlace redundante "Inicio" en el menú lateral de Vinculación.

---

## 3. Rediseño del modal de miembros y depuración de participantes en formularios

### Prompt profesionalizado
> Mejorar la presentación visual del modal para añadir integrantes al equipo, limitar los selectores de participantes y responsables en los formularios Form-04 y Form-05 exclusivamente al equipo asignado al proyecto, y eliminar controles redundantes o banners fijos (aviso de 15 días en 14b, barra de 20 horas semanales en el Paso 14 y botones duplicados en Form-05).

### Trabajo realizado
- Se rediseñó el modal de incorporación de miembros en `InvestigadorEquipos.jsx` y `FormularioPlanRiesgos.jsx` con cabecera institucional, filtro de búsqueda de investigadores TEC y vista previa del seleccionado.
- Se vincularon los selectores de **Participantes** y **Responsable de Gestión** en `FormularioProyecto.jsx` y `FormularioPlanRiesgos.jsx` exclusivamente con los miembros reales del equipo de la propuesta.
- Se eliminaron el banner fijo de 15 días en la sección 14b, la barra de carga horaria fija en el Paso 14 del Form-04 y los botones redundantes `+ Miembro` de la tabla del Form-05, reparando el funcionamiento del botón `+ Añadir Miembro` en la Sección 2.

---

## 4. Permisos de equipo, bloqueo post-envío y corrección en exportación de PDFs

### Prompt profesionalizado
> Habilitar la visualización y edición compartida de propuestas para los miembros del equipo manteniendo el envío formal restringido al coordinador propietario, bloquear la edición y carga documental una vez enviada la propuesta a Vinculación, y corregir la generación de PDFs para que incluyan todos los datos guardados (permitiendo descargas parciales con campos vacíos cuando falte información).

### Trabajo realizado
- En `05_Codigo_Fuente/backend/src/services/investigador/propuesta_service.py`, se implementó `obtener_propuesta_con_acceso` para autorizar lectura y edición a integrantes registrados en `IntegrantesEquipoPropuesta`, reservando el envío formal únicamente al propietario.
- En `InvestigadorPropuestas.jsx`, se bloqueó la edición y carga de documentos tras el envío a Vinculación y se aseguró el cambio visual de estado al completar el Form-04.
- En `InvestigadorFormularios.jsx`, `propuesta_service.py` y `05_Codigo_Fuente/frontend/src/utils/exportUtils.js`, se corrigieron el mapeo de `propuestaId`, la lectura del atributo `getTipoProductoAcademicoId()` y la invocación de `jspdf-autotable` (`autoTable(doc, ...)`), resolviendo la descarga de PDFs en blanco.

---

## 5. Flujo de estados entre Envío, Vinculación, Comité Técnico y Subsanaciones

### Prompt profesionalizado
> Garantizar la consistencia de las transiciones de estado en todo el flujo de evaluación: cambiar directamente de Borrador (1) a `EN_VINCULACION` (3) al enviar la propuesta sin alterar el catálogo base de estados, avanzar automáticamente al estado `EN_COMITE` (4) al emitir el dictamen técnico de Vinculación reflejando el cambio en las bandejas y vistas del investigador, y asegurar que las subsanaciones actualicen correctamente el estado de la propuesta.

### Trabajo realizado
- **Envío a Vinculación (1 → 3)**: En `propuesta_service.py` y `05_Codigo_Fuente/database/scripts/02_insert_catalogs.sql`, se preservó intacto el catálogo (`ENVIADA` = 2, `EN_VINCULACION` = 3) y se configuró la transición directa al estado 3 al enviar formalmente la propuesta.
- **Emisión de dictamen hacia Comité Técnico (3 → 4)**: En `vinculacion_service.py` y `dictamenes.py`, `crear_dictamen_vinculacion` pasó a actualizar la propuesta al estado `EN_COMITE` (ID 4), registrar el evento en `HistorialEstadosPropuesta`, vincular el archivo tipo 5 en `PropuestaDocumentos` y exponer `estadoId` en `PropuestaVinculacionResumen`. En `VinculacionEvaluar.jsx`, `VinculacionDashboard.jsx` e `InvestigadorPropuestas.jsx` se sincronizaron los estados y eventos (`dictamenEmitido`) para reflejar *En Comité Técnico*, habilitar *Ver Dictamen* y añadir el filtro correspondiente.
- **Subsanaciones**: En `subsanacion_service.py` y `propuesta_service.py`, se ajustaron `crear_subsanacion` y `resolver_subsanacion` para asignar el estado `EN_SUBSANACION` (10) al solicitar correcciones y retornar a `EN_COMITE` (4) al aceptarlas.

---

## 6. Eliminación de datos fijos y corrección de métricas en Vinculación

### Prompt profesionalizado
> Eliminar todos los datos hardcodeados del módulo de Vinculación para consultar fechas, escuelas y documentos reales desde la base de datos y SeaweedFS/S3, corregir el contador de propuestas pendientes en la bandeja de Vinculación y estandarizar en mayúsculas los encabezados de todas las tablas.

### Trabajo realizado
- En `VinculacionDashboard.jsx` y `VinculacionDictamenes.jsx`, se removieron fechas, códigos y escuelas estáticas (`'22 ago 2027'`, `'IE'`, `'TEC'`), alimentando tablas y selectores de filtro con los registros reales de la BD.
- Se propagó correctamente `tieneDictamenVinculacion` en `VinculacionDashboard.jsx` para corregir el conteo de *Pendientes por evaluar*.
- Se agregó la regla `text-transform: uppercase !important` en `dashboard.css` para los encabezados `<th>` de tablas.

---

## 7. Gráfico de estados, cancelación de propuestas y avisos dinámicos en el Dashboard

### Prompt profesionalizado
> Incorporar el estado *Cancelada* (ID 9) al gráfico de propuestas del investigador agrupando cualquier estado distinto a Aprobada (7), Rechazada (8) o Cancelada (9) como *En proceso*, añadir una acción de cancelación con bloqueo posterior de botones, corregir errores de inicialización y leyenda del gráfico, y convertir el aviso de convocatoria en un botón dinámico conectado a la convocatoria más próxima a cerrar.

### Trabajo realizado
- En `InvestigadorDashboard.jsx` y `role-switcher.css`, se añadió el segmento y leyenda de **Canceladas**, se unificaron los estados intermedios bajo **En proceso** y se restauraron los colores diferenciados en los puntos del gráfico Donut SVG.
- En `InvestigadorPropuestas.jsx`, se implementó el botón de cancelación (con confirmación y bloqueo de acciones posteriores) y se corrigió el orden de declaración de `esCancelada` para resolver el `ReferenceError` en tiempo de ejecución.
- En la sección **Avisos y Accesos Rápidos** de `InvestigadorDashboard.jsx`, se reemplazó la tarjeta fija por un botón interactivo que consulta las convocatorias activas desde BD y muestra el nombre y fecha de cierre de la más próxima a vencer.

---

## 8. Mejoras funcionales de los Formularios Form-04, Form-05 y Form-06

### Prompt profesionalizado
> Optimizar la experiencia de llenado y consistencia entre los formularios Form-04, Form-05 y Form-06 mediante: barra de navegación interactiva de 16 pasos con alertas de campos vacíos; sincronización de objetivos (Paso 9), matriz de acción/riesgos (Paso 12 idéntica y sincronizada con Form-05) y compromisos (Paso 14 con selector de objetivos de la matriz y autoselección por cantidad); llenado automático del cronograma mensual según mes de inicio y duración; formateo de montos presupuestarios con separadores de miles; confirmaciones en acciones destructivas; y contención del scroll horizontal dentro de las tablas.

### Trabajo realizado
- **Navegación y estabilidad (`FormularioProyecto.jsx`)**: Se sustituyó el indicador estático `Paso # de 16` por un *stepper* interactivo con seguimiento de secciones completas/incompletas, aviso de campos faltantes al avanzar, ajuste del botón final a *"Enviar formulario"* y reubicación de `esDesarrolloTecnologico` para evitar pantalla en blanco al abrir el Form-04.
- **Sincronización Form-04 ↔ Form-05 (`FormularioProyecto.jsx`, `FormularioPlanRiesgos.jsx`)**: Se alineó la tabla del Paso 12 con la Sección 3 del Form-05, vinculando los objetivos del Paso 9, sincronizando filas y riesgos en tiempo real (`sgpi_matrices_sync`), automatizando el marcado de casillas de Año 1–3 desde *Mes de inicio* y *Duración (meses)*, y convirtiendo la columna de objetivo específico en el Paso 14 en un dropdown con autoselección bidireccional cuando la cantidad es `>= 1`.
- **Montos, confirmaciones y layout (`LimitedInput.jsx`, `FormularioPresupuesto.jsx`, `layout.css`, `dashboard.css`)**: Se implementó `formatoMonto` para mostrar espacios de miles al perder el foco (`1 000 000`), se añadieron confirmaciones `confirm()` en todos los botones de eliminar, quitar o cancelar, y se agregó `min-width: 0` / `overflow-x: hidden` en los contenedores flex para evitar barras de desplazamiento en toda la página.

---

## 9. Restauración preventiva de archivos tras sobrescrituras accidentales

### Prompt profesionalizado
> Auditar y restaurar íntegramente `dashboard.css` y `propuesta_service.py` desde los puntos estables previos del repositorio para recuperar los estilos de otros roles y las funciones de servicio eliminadas (`guardar_equipo_completo`), manteniendo únicamente los cambios requeridos sobre la base intacta.

### Trabajo realizado
- Se recuperó la versión completa de `05_Codigo_Fuente/frontend/src/styles/dashboard.css` preservando los estilos de todos los roles del sistema.
- Se restauró íntegramente `05_Codigo_Fuente/backend/src/services/investigador/propuesta_service.py` desde el commit estable previo (`35e1756`), restableciendo `guardar_equipo_completo` y `obtener_equipo_propuesta` sin pérdida de funcionalidad en despliegue.

---

## 10. Accesibilidad y Modo de Alto Contraste integral

### Prompt profesionalizado
> Implementar y corregir de forma integral el modo de alto contraste (`.high-contrast-mode`) y el soporte de accesibilidad para lectores de pantalla en **Investigador**, **Vinculación**, **Gestora VIE**, **CIE** y **Dirección de Investigación**, cubriendo tarjetas, tablas, etiquetas de estado/escuela/rol/TRL, buscadores alineados, vistas de Perfil, Configuración, Convocatorias, Ayuda, Equipos, modales (*Crear Propuesta* y *Añadir Miembro*) y los formularios Form-04, Form-05 y Form-06.

### Trabajo realizado
- **Cobertura por rol (`dashboard.css`, `gestora.css`, `cie.css`, `direccion.css`)**: Se definieron reglas bajo `.high-contrast-mode` con fondos `#000000`, textos y bordes `#FFFFFF`, acentos/activos `#FFFF00`, montos/confirmación `#00FF66`, alertas `#FF5555` y `color-scheme: dark` en inputs nativos de fecha y casillas de verificación.
- **Componentes críticos y formularios**: Se corrigieron fondos blancos residuales y estilos en línea en el *stepper* y pasos 1, 2–5, 7, 12, 14 y 16 del Form-04, secciones y modales del Form-05, pestañas y totales del Form-06, tarjetas de subsanación, badges de Vinculación (`badge-escuela-abbr`, `badge-status-vinculacion`, `badge-trl`), etiquetas de Equipos (`school-tag-pill`, `rol-tag-pill`), modales (`crear-propuesta-modal-card`), vistas de Perfil, Configuración, Convocatorias y Ayuda.
- **Accesibilidad y alineación**: Se añadieron etiquetas `aria-label` y textos alternativos para lectores de pantalla y se corrigió la alineación de íconos en los campos de búsqueda.

---

## Resumen ejecutivo por área

| Área | Archivos principales | Resultado |
|---|---|---|
| Enrutamiento y permisos | `App.jsx`, `Sidebar.jsx`, `propuesta_service.py`, `propuestas.py` | Navegación estable sin expulsiones al login y acceso compartido por equipo con envío exclusivo del propietario. |
| Flujo de estados y Vinculación | `vinculacion_service.py`, `subsanacion_service.py`, `dictamenes.py`, `Vinculacion*.jsx`, `InvestigadorPropuestas.jsx` | Transiciones consistentes (1→3→4 y subsanaciones), métricas reales desde BD/S3 y eliminación de datos fijos. |
| Formularios Form-04, Form-05 y Form-06 | `FormularioProyecto.jsx`, `FormularioPlanRiesgos.jsx`, `FormularioPresupuesto.jsx`, `LimitedInput.jsx`, `exportUtils.js` | Stepper de 16 pasos, matrices sincronizadas, cronograma automático, formato de montos y exportación PDF funcional. |
| Dashboard e interfaz | `InvestigadorDashboard.jsx`, `InvestigadorEquipos.jsx`, `role-switcher.css`, `layout.css` | Gráfico con estado Cancelada y En proceso, avisos de convocatoria dinámica, modales rediseñados y scroll contenido. |
| Alto contraste y accesibilidad | `dashboard.css`, `gestora.css`, `cie.css`, `direccion.css` | Modo de alto contraste aplicado en todos los roles solicitados, formularios, modales y etiquetas, con soporte para lectores de pantalla. |

---

# Parte II — Formulario Form-04 y carga documental

Esta parte recopila las solicitudes realizadas durante la sesión de trabajo sobre el Formulario Form-04 y la carga documental hacia SeaweedFS/S3, junto con un resumen conciso de las acciones ejecutadas.

## 11. Carga de Carta de Compromiso para colaboradores externos y modo de alto contraste

### Prompt profesionalizado
> Reutilizar la infraestructura existente de carga de documentos hacia SeaweedFS/S3 para incorporar en la matriz de colaboradores externos (Paso 7 del Formulario Form-04) una columna adicional con un botón que permita adjuntar el documento tipificado como `Carta_Compromiso` en la tabla `TiposDocumento` para cada colaborador, asegurando que el botón cuente con estilos adecuados para el modo de alto contraste (fondo amarillo, texto negro y borde blanco).

### Trabajo realizado
- Se verificó en `05_Codigo_Fuente/database/scripts/02_insert_catalogs.sql` la posición del tipo documental `Carta_Compromiso` en `TiposDocumento` (`tipoDocumentoId = 4`) y se reutilizó el método `propuestaService.subirDocumentoFormulario` conectado al endpoint `/api/propuestas/{propuesta_id}/archivos`.
- En `05_Codigo_Fuente/frontend/src/pages/FormularioProyecto.jsx`, se agregaron el estado `cartasCompromiso`, las referencias dinámicas `cartaInputRefs` y la columna **Carta de Compromiso** dentro del Cuadro 3 (*Colaboradores externos*).
- Se implementó el flujo de selección y carga por fila (`.pdf`, `.doc`, `.docx`) con estados visuales de subida, confirmación con opción de reemplazo, manejo de errores con reintento y limpieza al eliminar un colaborador.
- En `05_Codigo_Fuente/frontend/src/styles/dashboard.css`, se creó la clase `.btn-carta-compromiso` (incluyendo variantes `.subido` y `.error`) y sus reglas bajo `.high-contrast-mode` con fondo `#FFFF00`, texto `#000000` y borde `2px solid #FFFFFF`.

---

## 12. Persistencia de cartas de compromiso en el borrador y autoguardado

### Prompt profesionalizado
> Corregir la persistencia del borrador del Formulario Form-04 para que el estado de las cartas de compromiso adjuntas se conserve al guardar y volver a abrir el formulario, evitando que el botón vuelva a mostrarse como pendiente de carga.

### Trabajo realizado
- En `05_Codigo_Fuente/frontend/src/pages/FormularioProyecto.jsx`, se incluyó `cartasCompromiso` dentro del objeto `snapshotCompleto` que se guarda en `localStorage` (`borrador_form04_<id>`) desde `guardarBorradorActual`.
- Se incorporó la restauración de `cartasCompromiso` durante la carga inicial del borrador local, de modo que al reingresar al formulario se mantenga el estado visual del archivo cargado por cada colaborador.

---

## 13. Diagnóstico y corrección de cargas repetidas hacia SeaweedFS

### Prompt profesionalizado
> Revisar los flujos de carga de documentos en la aplicación para identificar la causa de las subidas múltiples e innecesarias hacia SeaweedFS/S3 y corregir el comportamiento para evitar envíos duplicados.

### Trabajo realizado
- Se inspeccionaron los puntos de carga documental en el frontend (`FormularioProyecto.jsx`, `InvestigadorPropuestas.jsx` y vistas relacionadas).
- Se determinó que la generación y carga automática del PDF del Form-04 se ejecutaba dentro de `guardarBorradorActual`, función invocada en cada avance de paso, navegación entre secciones y guardado manual, lo que provocaba múltiples subidas del mismo archivo.
- Se retiró la carga automática del PDF de `guardarBorradorActual` y se trasladó a `handleFinalizarFormulario` para generarlo y subirlo únicamente al finalizar el formulario *(nota: en una actualización posterior del archivo `FormularioProyecto.jsx`, el bloque de carga automática volvió a quedar integrado dentro de `guardarBorradorActual`)*.

---

## Resumen ejecutivo — Form-04 y carga documental

| Área | Archivo(s) principal(es) | Resultado |
|---|---|---|
| Carga de `Carta_Compromiso` y alto contraste | `FormularioProyecto.jsx`, `dashboard.css` | Columna y botón funcional por colaborador con estilos de alto contraste. |
| Persistencia de borrador | `FormularioProyecto.jsx` | Estado `cartasCompromiso` guardado y restaurado desde `localStorage`. |
| Cargas múltiples a SeaweedFS | `FormularioProyecto.jsx`, `InvestigadorPropuestas.jsx` | Causa identificada en `guardarBorradorActual` y subida movida al cierre del formulario. |

---

# Parte III — Accesibilidad: solicitudes previas al informe

Esta parte reúne, en orden cronológico, las solicitudes anteriores al trabajo del informe y el resultado de cada una. Las reiteraciones sobre el mismo problema se consolidan en una sola entrada.

## 14. Continuar el plan de accesibilidad

**Solicitud:** Avanzar con las fases pendientes del plan de accesibilidad. Aplicar cambios únicamente aditivos, sin alterar la lógica ni el diseño, y no modificar archivos de respaldo `*.jsx.bak`.

**Trabajo realizado:** Se añadieron atributos accesibles y foco por teclado a elementos informativos relevantes. Los archivos `*.jsx.bak` se dejaron intactos.

## 15. Hacer accesibles los elementos informativos con Tab

**Solicitud:** El lector de pantalla, al navegar con Tab, anunciaba botones pero omitía contenido no interactivo importante, como tarjetas de métricas y gráficos. Se pidió cubrir la interfaz y hacer accesible también el texto no clicable.

**Trabajo realizado:** Se hicieron enfocables tarjetas KPI y se agregaron nombres accesibles con sus datos; determinados gráficos recibieron roles y etiquetas descriptivas. Los cambios se distribuyeron en las pantallas correspondientes.

## 16. Corregir la pronunciación de la sigla VIE

**Solicitud:** El lector pronunciaba “VIE” como “viernes”. Se aclaró que V.I.E. es una sigla institucional y se eligió corregir únicamente la lectura, manteniendo “VIE” sin cambios visuales.

**Trabajo realizado:** Se creó `SiglaVie.jsx`, que presenta “VIE” visualmente y “V I E” a lectores de pantalla. Se extendió el tratamiento a otras etiquetas y cadenas de la interfaz; en contextos donde no era posible usar JSX se incorporaron separadores invisibles. También se corrigieron casos en nombres de roles y estados.

## Verificación y alcance

La última ejecución de `npx oxlint src/` finalizó con **0 errores y 144 advertencias**, la misma cantidad de advertencias observada antes de los últimos ajustes. No quedó registrada una prueba manual final con un lector de pantalla específico, por lo que la pronunciación debe confirmarse en el navegador y la tecnología de asistencia utilizados.

Este documento excluye las solicitudes y materiales relacionados con el informe y los diagramas.
