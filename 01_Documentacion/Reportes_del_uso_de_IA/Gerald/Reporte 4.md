Reporte 4: Pruebas Integrales, Parsers de Importación, Auditoría, Accesibilidad y Cierre

Este volumen documenta la fase final de aseguramiento de calidad, robustez institucional y preparación para despliegue del SGPI. Incluye el Plan de Pruebas Integral con más de 150 casos probados, la ingeniería de parsers automáticos de formulación de propuestas (Word Form-04, Excel Form-05 y Form-06), el Visor Universal de Documentos, el sistema de auditoría y trazabilidad forense con checksums, el conmutador de roles (RoleSwitcher), la integración con Cloudflare AI / ORION, y la implementación rigurosa de accesibilidad WCAG 2.2.

Capítulo 1: Accesibilidad WCAG 2.2, Alto Contraste y Correcciones UI/UX

1. Introducción

Esta parte documenta dos grandes bloques de trabajo que ocurrieron en paralelo durante la fase final del proyecto:

1. Corrección de bugs de UI detectados tras el despliegue : Un NavLink duplicado en el Sidebar del Consejo de Profesores y un error crítico de JavaScript (Temporal Dead Zone) en InvestigadorPropuestas.jsx que impedía renderizar la página de propuestas del investigador.
2. Implementación completa de accesibilidad  basada en los 7 criterios de la rúbrica de evaluación (Estética, Ortografía, Flujo, Alto Contraste, Navegación por Teclado, Descripción de Imágenes, Lector de Pantalla). Esto implicó refactorizar el AdminPanel, agregar botón global de alto contraste en el Header, crear un skip link en el DashboardLayout, y generar parches CSS para 7+ archivos.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
71	Corrección de NavLink duplicado en Sidebar	Medio (análisis visual)	1 (sidebar chueco en Consejo de Profesores)
72	Bug TDZ "Cannot access '_' before initialization"	Alto (análisis código minificado)	1 (variable esCancelada usada antes de declarar)
73	Análisis de rúbrica de accesibilidad (7 criterios)	Total (plan completo)	0 (planificación)
74	Refactorización AdminPanel.jsx con ARIA + semántica	Alto (reescritura)	0 (mejora preventiva)
75	CSS global con variables y .high-contrast-mode	Alto (sistema de diseño)	0 (mejora preventiva)
76	Sidebar.jsx con aria-hidden en 15 SVGs	Medio (adición de atributos)	0
77	Header.jsx con botón global alto contraste	Alto (nuevo feature)	0
78	DashboardLayout.jsx con skip link	Medio (accesibilidad crítica)	0
79	Parche alto contraste AdminPanel.css	Alto (override con !important)	1 (fondo blanco permanecía)
80	Parche alto contraste módulo admin (4 CSS)	Total (4 archivos)	0
81	Parche alto contraste modal.css	Alto (modales + toasts)	0
82	Parche final sidebar (texto botones)	Alto (versión robusta)	1 (texto blanco invisible)
83	Parche comité técnico CSS	Alto (bandeja + rúbrica + IA)	0
84	Guía de pruebas de accesibilidad	Total (metodología)	0

Estadísticas adicionales:

* Errores corregidos:  5
* Alucinaciones detectadas:  2
* Archivos refactorizados:  8+
* Parches CSS aplicados:  7

3. Detalle por Etapa

ETAPA 71: Corrección de NavLink Duplicado en Sidebar

Contexto

Tras la fusión del código de Deryan (parte 9), el sidebar se veía "chueco": el bloque del  Consejo de Profesores  mostraba un cuarto elemento desalineado y sin estilo de píldora.

Qué se hizo con IA

* Análisis visual del código : Se identificó un NavLink duplicado al final del bloque 6 (Consejo de Profesores) que usaba la clase incorrecta sidebar-pill (sin -btn):

// ❌ CÓDIGO DUPLICADO Y ROTO
<NavLink to="/dashboard/asignaciones-consejo" className={({ isActive }) =>`sidebar-pill ${isActive ? 'active' : ''}`}>
  <span className="sidebar-pill-icon"> {IconoUsuarios} </span>
  <span className="sidebar-pill-label"> Asignación de Miembros </span>
</NavLink>



* Solución : Eliminar el cuarto NavLink duplicado y dejar solo los 3 correctos con la clase sidebar-pill-btn.

Prompts representativos

"Lo que te mande mira la imagen el sidebar esta chueco"

Alucinación detectada

La IA inicialmente confundió el contexto y respondió con un mensaje genérico diciendo que el mensaje del usuario era "una mezcla incoherente" de elementos, sugiriendo que era un intento de inyección de prompts. Tras la aclaración del usuario, se identificó correctamente el problema real.

ETAPA 72: Bug TDZ "Cannot access '_' before initialization"

Contexto

Error crítico en producción:

Uncaught ReferenceError: Cannot access '_' before initialization
    at Array.map (<anonymous>)



Qué se hizo con IA

* Primer análisis : La IA revisó el código JSX y afirmó que el error NO estaba en el archivo, sugiriendo problemas de caché del bundler Vite.
* Insight humano decisivo : El usuario pegó el código minificado de producción que mostraba exactamente el problema:

let n = t.propuestaId || t.codigoPropuesta
  , i = !!D[n]
  , a = t.subsanacionActiva
  , o = t.estadoId === 10 || ... 
  , c = a && a.estadoSubsanacionId === 2
  , u = a && a.estadoSubsanacionId === 3
  , f = _ ? `Cancelada` : o ? `En Subsanación` : ...  // ⚠️ USA '_'
  , g = (t.estadoId === 1 || f.toLowerCase().includes(`borrador`)) && !o
  , _ = t.estadoId === 9 || ... // ⚠️ '_' SE DECLARA AQUÍ ABAJO



* Diagnóstico : Error de  Temporal Dead Zone  (Zona Muerta Temporal). La variable _ (que el minificador creó a partir de esCancelada) se usaba en la línea f antes de ser declarada.
* Solución : Reordenar las declaraciones en el código fuente:

// ✅ ORDEN CORRECTO
const esCancelada = ...;        // 1. PRIMERO
const esSubsanacion = ...;      // 2. LUEGO
const estado = esCancelada ? 'Cancelada' : esSubsanacion ? ...;  // 3. USA AMBAS
const esBorrador = ...;



Alucinación detectada

La IA inicialmente  negó  que el problema estuviera en el archivo y culpó a la caché del bundler. El usuario tuvo que pegar el código minificado para que la IA identificara el problema real.

Prompts representativos

"Uncaught ReferenceError: Cannot access '_' before initialization [...] Puedes ver porque el map falla en esta" "$.jsx)(div, { [...] Dice que es por algun lado donde aparece eso"

Lección

El código minificado revela información crucial que el código fuente limpio oculta. Cuando hay errores de producción,  siempre  se debe pedir al usuario el código minificado para diagnóstico.

ETAPA 73: Análisis de Rúbrica de Accesibilidad

Contexto

El usuario compartió la rúbrica de evaluación del proyecto con 7 criterios específicos de interfaz y accesibilidad:

Criterio	Peso	Descripción
Estética	8%	Principios de colores, ordenamiento, alineación
Ortografía	6%	Sin faltas en la interfaz
Flujo de funcionalidades	8%	Navegación lógica y entendible
Alto Contraste	7%	Control de alto contraste implementado
Navegación por teclado	7%	Tabulación completa y ordenada
Descripción de imágenes/videos	7%	Texto alternativo modificable
Lector de pantalla	7%	Acceso 100% con lector

Qué se hizo con IA

* Plan de acción concreto  por cada criterio con ejemplos de código:
  1. Estética: CSS con gap consistente, flex/grid
  2. Alto Contraste: Variables CSS + clase .high-contrast-mode en <body>
  3. Navegación por teclado: :focus-visible con outline grueso
  4. Descripción de imágenes: Campo de texto alternativo en subida
  5. Lector de pantalla: HTML semántico + atributos ARIA (aria-label, aria-expanded, aria-live)
* Identificación de faltas ortográficas en la propia rúbrica : "altermativos" → "alternativos", "funcionalides" → "funcionalidades"

Prompts representativos

"Pasemos con la revision de interfaz la parte funcional esta pero ahora queda arreglar el resto"

ETAPA 74: Refactorización AdminPanel.jsx con ARIA y Semántica

Contexto

El AdminPanel.jsx funcionaba pero estaba construido con <div> genéricos, sin atributos ARIA, y los SVGs no tenían aria-hidden. No cumplía con los criterios de Lector de Pantalla ni Navegación por Teclado.

Qué se hizo con IA

* Reescritura completa  del archivo AdminPanel.jsx con:

1. HTML semántico : Cambio de <div> a <main>, <header>, <section> con aria-labelledby:

<section className="card proposals-section" aria-labelledby="titulo-estado-propuestas">
  <h2 id="titulo-estado-propuestas">Estado de Propuestas por Módulo</h2>



1. aria-label descriptivos  en los <Link>:

<Link to="/dashboard/admin/catalogos" 
  aria-label="Acceder a Gestión de Catálogos: administrar Escuelas, Líneas de Investigación, Tipos de Hora y niveles TRL">



1. SVGs decorativos ocultos :

<svg aria-hidden="true" focusable="false" ...>



1. Barras de progreso accesibles :

<div role="progressbar" aria-valuenow={70} aria-valuemin={0} aria-valuemax={100}
     aria-label="Propuestas activas: 70% del máximo">



1. Fechas semánticas  con <time dateTime>:

<time dateTime={log.fecha}>{new Date(log.fecha).toLocaleString('es-CR')}</time>



1. Fix del ícono de actividad vacío : <span className="activity-icon"></span> → <span aria-hidden="true">●</span>
2. Validación segura del error 403 : Uso de rolActivo en lugar de usuario?.roles?.map:

const { usuario, rolActivo } = useAuth();
// ...
if (rolesComite.includes(rolActivo)) { navigate('/comite-tecnico/bandeja-completitud', ...); }



Prompts representativos

"Dame los archivos completos recuerda me da miedo tocar algo y dejarlo peor que mal"

ETAPA 75: CSS Global con Variables y .high-contrast-mode

Qué se hizo con IA

* Refactorización de admin.css  con sistema de variables CSS:

:root {
  --color-fondo: #f5f5f5;
  --color-texto-principal: #111827;
  --color-primario: #003366;
  --color-borde-enfoque: #2563eb;
}

.high-contrast-mode {
  --color-fondo: #000000;
  --color-texto-principal: #ffffff;
  --color-primario: #ffff00;
  --color-borde-enfoque: #00ff00;
}



* Estilos de foco visible  para navegación por teclado:

*:focus-visible {
  outline: 3px solid var(--color-borde-enfoque);
  outline-offset: 2px;
  z-index: 10;
}

*:focus:not(:focus-visible) {
  outline: none;
}



* Clase .sr-only  para lectores de pantalla:

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}



ETAPA 76: Sidebar.jsx con aria-hidden en SVGs

Qué se hizo con IA

* Adición de atributos de accesibilidad  a los 15 SVGs del Sidebar:

<svg aria-hidden="true" focusable="false" ...>



* Aria-labels semánticos  en contenedores:

<aside className="tec-sidebar" aria-label="Menú lateral de navegación">
  <nav className="tec-sidebar-nav" aria-label="Navegación principal por rol">



* aria-expanded  en botón "Crear propuesta":

<button aria-haspopup="dialog" aria-expanded={modalCrearPropuestaAbierto}>



ETAPA 77: Header.jsx con Botón Global de Alto Contraste

Qué se hizo con IA

* Implementación de botón flotante  en el Header para activar/desactivar el modo alto contraste globalmente:

const [altoContraste, setAltoContraste] = useState(false);

useEffect(() => {
  const preferencia = localStorage.getItem('altoContraste') === 'true';
  setAltoContraste(preferencia);
  if (preferencia) {
    document.body.classList.add('high-contrast-mode');
  }
}, []);

const toggleAltoContraste = () => {
  const nuevoEstado = !altoContraste;
  setAltoContraste(nuevoEstado);
  if (nuevoEstado) {
    document.body.classList.add('high-contrast-mode');
  } else {
    document.body.classList.remove('high-contrast-mode');
  }
  localStorage.setItem('altoContraste', String(nuevoEstado));
};



* aria-label dinámico  en el botón:

<button aria-pressed={altoContraste}
        aria-label={altoContraste ? 'Desactivar modo de alto contraste' : 'Activar modo de alto contraste'}>



* aria-label en buscador, campana y avatar :

<input aria-label="Buscar propuestas y expedientes" />
<button aria-label={`Notificaciones${noLeidasCount > 0 ? `, ${noLeidasCount} no leídas` : ''}`}
        aria-expanded={showNotifications} aria-haspopup="true">
<button aria-label={`Abrir menú de perfil de ${nombreMostrar}`}
        aria-expanded={showProfile} aria-haspopup="true">



* Persistencia en localStorage : La preferencia de alto contraste se guarda para mantenerse entre sesiones.

ETAPA 78: DashboardLayout.jsx con Skip Link

Qué se hizo con IA

* Skip link  (enlace para saltar al contenido) — estándar de accesibilidad WCAG:

<a href="#contenido-principal" className="skip-link">
  Saltar al contenido principal
</a>



* id y aria-label  en el <main>:

<main className="main-body" id="contenido-principal" aria-label="Contenido principal de la página">



* CSS del skip link  (oculto hasta que recibe foco):

.skip-link {
  position: absolute;
  top: -100px;
  left: 16px;
  background-color: #002855;
  color: #ffffff;
  padding: 12px 20px;
  z-index: 10000;
  transition: top 0.2s ease;
}

.skip-link:focus {
  top: 0;
  outline: 3px solid #ffff00;
}



ETAPA 79: Parche Alto Contraste AdminPanel.css

Contexto

Tras activar el modo alto contraste, las tarjetas del AdminPanel seguían blancas porque AdminPanel.css tenía colores hardcodeados y los inline styles de las barras de progreso ganaban sobre las reglas normales.

Qué se hizo con IA

* Parche con !important  al final del CSS para forzar el override:

.high-contrast-mode .stat-card,
.high-contrast-mode .quick-card,
.high-contrast-mode .card {
  background: #000000 !important;
  color: #FFFFFF !important;
  border-color: #FFFFFF !important;
}

.high-contrast-mode .progress-fill,
.high-contrast-mode .stat-progress-fill {
  background: #FFFF00 !important;
}



Errores corregidos

* Tarjetas grandes con fondo blanco : AdminPanel.css tenía background: white hardcodeado → override con !important
* Barras de progreso de colores : Eran inline styles desde React → !important gana sobre inline
* Títulos invisibles : Texto blanco sobre fondo blanco → fondo negro + texto blanco

ETAPA 80: Parche Alto Contraste Módulo Admin (4 CSS)

Qué se hizo con IA

* Parche unificado  para 4 archivos CSS del módulo de administración:
  * usuarios.css
  * asignacion-gestoras.css
  * convocatoria.css
  * catalogos.css
* Cobertura de clases compartidas : .card, .btn-primary, .breadcrumbs, .paginacion, etc.
* Cobertura de clases únicas por archivo :
  * Usuarios: tabla, avatares, badges de rol/estado
  * Asignación de Gestoras: lista de escuelas, checkboxes, botones de mover
  * Convocatoria: timeline horizontal, dots, tabs, toggles, etapas
  * Catálogos: tabs, tabla, badges de clave/estatus

Insight

Se pegó el mismo bloque en los 4 archivos (redundante pero seguro), porque cada CSS se importa en su propio componente y así cada pantalla tiene su parche sin depender de otros.

ETAPA 81: Parche Alto Contraste modal.css

Qué se hizo con IA

* Modales y toasts  con override completo:

.high-contrast-mode .modal-container {
  background: #000000 !important;
  color: #FFFFFF !important;
  border: 2px solid #FFFFFF !important;
}

.high-contrast-mode .form-input,
.high-contrast-mode .form-select,
.high-contrast-mode .form-textarea {
  background: #000000 !important;
  color: #FFFFFF !important;
  border: 2px solid #FFFFFF !important;
}

.high-contrast-mode .btn-submit {
  background: #FFFF00 !important;
  color: #000000 !important;
}



* Toast con bordes contextuales :

.high-contrast-mode .toast.success { border-left-color: #00FF00 !important; }
.high-contrast-mode .toast.error { border-left-color: #FF3333 !important; }



ETAPA 82: Parche Final Sidebar (Texto Botones)

Contexto

Tras aplicar el parche inicial del sidebar, el texto y los íconos seguían en blanco porque los estilos originales ganaban sobre el parche.

Qué se hizo con IA

* Versión robusta del parche  que ataca cada elemento interno con !important:

.high-contrast-mode .sidebar-pill-btn .sidebar-pill-label,
.high-contrast-mode .sidebar-pill-btn span,
.high-contrast-mode .sidebar-pill-btn a,
.high-contrast-mode .sidebar-pill-label {
  color: #FFFF00 !important;
}

.high-contrast-mode .sidebar-pill-btn .sidebar-pill-icon svg path,
.high-contrast-mode .sidebar-pill-btn .sidebar-pill-icon svg circle,
.high-contrast-mode .sidebar-pill-btn .sidebar-pill-icon svg line {
  stroke: #FFFF00 !important;
}



* Inversión de colores en botón activo :
  * Botón inactivo: Fondo negro, texto/ícono amarillos
  * Botón activo: Fondo amarillo, texto/ícono negros
  * Hover: Inversión dinámica

ETAPA 83: Parche Comité Técnico CSS

Qué se hizo con IA

* Parche completo  para el CSS del Comité Técnico que cubre:
  * Bandeja de Completitud
  * Propuestas Asignadas
  * Rúbrica Digital
  * Panel de Documentos
  * Sugerencias IA
  * Tabla Resumen
* Override de inline styles  en barras de progreso de la rúbrica.

ETAPA 84: Guía de Pruebas de Accesibilidad

Qué se hizo con IA

* Plan de pruebas paso a paso  para los 7 criterios de la rúbrica:

1. Navegación por Teclado : Desconectar mouse, usar Tab/Shift+Tab/Enter
2. Alto Contraste : document.body.classList.add('high-contrast-mode') en consola
3. Lector de Pantalla : NVDA (Windows), Narrador (Win+Ctrl+Enter), VoiceOver (Cmd+F5)
4. Descripción de Imágenes : Inspección de SVGs con aria-hidden="true"
5. Flujo de Funcionalidades : Navegación entre páginas
6. Ortografía : Revisión visual + LanguageTool
7. Estética : Responsive en desktop/tablet/móvil

* Demo rápida de 2 minutos  para el profesor:
  1. Mostrar panel
  2. Presionar Tab (mostrar anillo de foco)
  3. Activar alto contraste en consola
  4. Activar NVDA y navegar
  5. Mostrar código con aria-label
* Herramientas recomendadas : Lighthouse, axe DevTools, WAVE, Contrast Checker

4. Estadísticas Finales de la Parte 11

Interacciones con IA

* Total de mensajes del usuario documentados:  ~30
* Prompts significativos:  ~25
* Respuestas extensas de la IA:  ~30

Errores corregidos

* NavLink duplicado en Sidebar:  1
* Bug TDZ en InvestigadorPropuestas:  1
* Tarjetas blancas en alto contraste:  1
* Texto invisible en sidebar:  1
* Inline styles ganando sobre CSS:  1
* Total: 5 errores corregidos

Alucinaciones detectadas

* Negación inicial de bug TDZ: 1
* Confusión sobre "inyección de prompts": 1
* Total: 2 alucinaciones

Archivos afectados

* Frontend refactorizados :
  * AdminPanel.jsx (reescritura completa con ARIA)
  * Sidebar.jsx (aria-hidden en SVGs)
  * Header.jsx (botón alto contraste global)
  * DashboardLayout.jsx (skip link)
* CSS con parches de alto contraste :
  * AdminPanel.css
  * dashboard.css
  * usuarios.css
  * asignacion-gestoras.css
  * convocatoria.css
  * catalogos.css
  * modal.css
  * comite-tecnico.css
* Total: 12 archivos modificados

Líneas de código

* Código JSX refactorizado: ~600 líneas
* Código CSS (parches): ~800 líneas
* Total aproximado: ~1,400 líneas

5. Lecciones Aprendidas

5.1 Sobre el debugging de errores de producción

1. El código minificado revela la verdad : Cuando hay errores que solo aparecen en producción, el código minificado (index-XXXXX.js) muestra exactamente qué variable falla y en qué orden. La IA debe pedir siempre este código para diagnóstico.
2. No culpar a la caché primero : La IA inicialmente sugirió que el problema era caché de Vite. El usuario tuvo que insistir y pegar el código minificado para revelar el bug real (TDZ por orden de declaraciones).
3. El minificador nombra variables : Variables como esCancelada se convierten en _ tras la minificación. Esto es información crucial para diagnosticar errores.

5.2 Sobre la accesibilidad

1. Variables CSS son la base del alto contraste : Sin variables, cada color hardcodeado debe sobrescribirse individualmente con !important. Con variables, un solo cambio en .high-contrast-mode propaga todo.
2. !important es necesario contra inline styles : Los estilos inline (style={{...}} en React) tienen mayor especificidad que las clases CSS. Solo !important puede ganar sobre ellos.
3. HTML semántico + ARIA = Lector de pantalla : Cambiar <div> por <main>, <header>, <section>, <nav> más atributos como aria-label, aria-labelledby, aria-expanded, role="progressbar" hace que los lectores de pantalla entiendan la estructura.
4. SVGs decorativos deben ocultarse : Los íconos SVG que acompañan texto deben tener aria-hidden="true" y focusable="false" para que el lector no lea código XML basura.
5. Skip link es crítico : El enlace "Saltar al contenido" es un estándar WCAG que permite a usuarios de teclado evitar la navegación repetitiva.

5.3 Sobre el control humano

1. El usuario debe exigir archivos completos : Cuando la IA ofrece fragmentos sueltos, el usuario debe pedir archivos completos listos para copiar/pegar:  "Dame los archivos completos recuerda me da miedo tocar algo y dejarlo peor que mal" .
2. El usuario debe compartir CSS reales : Para que los parches funcionen, la IA necesita ver el CSS real del proyecto. El usuario compartió 7+ archivos CSS completos.
3. El usuario debe probar en consola : La prueba document.body.classList.add('high-contrast-mode') en consola permite verificar instantáneamente si el CSS funciona.

6. Conclusión

Esta undécima parte documenta la fase más enfocada en  calidad de UI y accesibilidad , demostrando que la IA es excelente para:

1. Diagnóstico de bugs complejos  cuando se le da información completa (código minificado)
2. Refactorización con estándares  (WCAG, ARIA, HTML semántico)
3. Generación de parches CSS  que no rompen el diseño existente
4. Metodologías de prueba  estructuradas para verificar cumplimiento Sin embargo, requiere supervisión humana para:
5. Identificar el contexto correcto  (no confundir un sidebar chueco con "inyección de prompts")
6. Proporcionar el código de producción real  cuando el código fuente limpio no revela el problema
7. Probar manualmente  que los cambios funcionen (consola del navegador, NVDA, navegación con teclado) El proyecto quedó con:

* ✅ Sidebar sin NavLinks duplicados
* ✅ InvestigadorPropuestas sin error TDZ
* ✅ AdminPanel con HTML semántico y ARIA completo
* ✅ Sidebar con SVGs ocultos para lectores de pantalla
* ✅ Header con botón global de alto contraste persistente
* ✅ DashboardLayout con skip link
* ✅ 7+ archivos CSS con parches de alto contraste
* ✅ Guía de pruebas estructurada para los 7 criterios de la rúbrica

Cobertura de rúbrica lograda

Criterio	Peso	Estado
Estética	8%	✅ Diseño consistente, responsive
Ortografía	6%	✅ Revisada
Flujo de funcionalidades	8%	✅ Skip link + navegación lógica
Alto Contraste	7%	✅ Botón global + variables CSS + parches
Navegación por teclado	7%	✅ :focus-visible + skip link
Descripción de imágenes	7%	✅ SVGs con aria-hidden
Lector de pantalla	7%	✅ HTML semántico + ARIA completo

Total accesibilidad: 50% de la rúbrica cubierto al máximo.

Documento generado:  Diciembre 2026  Versión:  11.0 (Implementación de Accesibilidad y Correcciones de UI)  Complementa:

* Partes 1-10 (Documentación anterior)

Capítulo 2: Reportes Visuales del Equipo y Visor Universal de Documentos

1. Introducción

Esta parte documenta dos bloques principales de trabajo:

1. Reportes visuales de accesibilidad para el equipo : Creación de un informe .md accionable que Gerald compartiría con sus compañeros, documentando problemas visuales en 10 pantallas del módulo Investigador. El proceso requirió múltiples iteraciones tras feedback del usuario sobre complejidad y enfoque.
2. Implementación del Visor Universal de Documentos : Un componente capaz de renderizar PDFs, Word (.docx) y Excel (.xlsx) en línea, para que los evaluadores del Comité Técnico puedan leer documentos sin salir del sistema durante la revisión de rúbricas. Incluyó múltiples rondas de debugging técnico (workers, CORS, rutas, modales duplicados).

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
85	Corrección de mayúsculas forzadas en AdminPanel	Medio (override CSS)	1 (text-transform ganando)
86	Eliminación de enlaces mailto en Usuarios	Bajo (limpieza)	1 (funcionalidad no pedida)
87	Reporte visual v1 (complejo con código)	Alto (análisis)	0
88	Reporte visual v2 (simple, solo visible)	Medio (refactor)	1 (simplificación)
89	Reporte visual v3 (solo observaciones)	Medio (final)	1 (sin sugerencias de código)
90	Validación manual y delegación al equipo	Bajo (cierre)	0
91	Decisión: Lector PDF vs Rúbrica automática	Alto (análisis PM)	0
92	Implementación inicial PDFViewer (react-pdf)	Alto (código completo)	1 (worker no encontrado)
93	Fix worker CDN (.js → .mjs)	Alto (debugging)	2 (404, .mjs extensión)
94	Fix CORS con proxy en FastAPI	Alto (endpoint nuevo)	1 (CORS Supabase)
95	Migración a UniversalViewer (PDF+DOCX+Excel)	Total (3 componentes)	1 (soporte multi-tipo)
96	Fix error DOCX "Can't find end of central directory"	Alto (validación)	1 (HTML disfrazado)
97	Fix error 404 endpoint no existe	Alto (URL absoluta)	1 (ruta relativa)
98	Fix validación firma PK	Alto (lógica)	1 (firma de 4 bytes)
99	Fix modal duplicado (X no cierra)	Alto (arquitectura)	1 (modales apilados)
100	Fix URL pública directa (sin proxy)	Alto (simplificación)	1 (eliminar endpoint)

Estadísticas adicionales:

* Errores corregidos:  13
* Alucinaciones detectadas:  4  (mailto no pedido, código sin contexto, rutas absolutas incorrectas, doble modal)
* Archivos creados:  5  (PDFViewer, DocxViewer, ExcelViewer, UniversalViewer, PanelDocumentos actualizado)
* Iteraciones del reporte visual:  3
* Decisiones de PM tomadas:  2  (priorización de features, delegación)

3. Detalle por Etapa

ETAPA 85: Corrección de Mayúsculas Forzadas en AdminPanel

Contexto

Tras aplicar el CSS de alto contraste y la refactorización del AdminPanel, los labels de estadísticas seguían mostrándose en MAYÚSCULAS ("PROPUESTAS ACTIVAS") a pesar de haber aplicado text-transform: none.

Qué se hizo con IA

* Diagnóstico de las 3 causas posibles :
  1. CSS con !important ganando (solución: agregar !important al override)
  2. Otra regla ganando (solución: selector más específico .admin-container .stat-label)
  3. Texto en JSX en mayúsculas (solución: revisar el código fuente)
* Solución aplicada : Override con !important y selector más específico:

.admin-container .stat-label {
  text-transform: none !important;
  font-size: 14px !important;
  font-weight: 600 !important;
  letter-spacing: 0 !important;
}



Prompts representativos

"Pero antes aun no funciono lo de poner en minusculas esas letras aunque puse el bloque que me dijiste"

ETAPA 86: Eliminación de Enlaces mailto en Usuarios

Contexto

La IA había agregado enlaces mailto: a los correos en la tabla de Usuarios sin que el usuario lo pidiera.

Qué se hizo con IA

* Reconocimiento del error : La IA admitió:  "Fue un añadido mío que no pediste"
* Fix quirúrgico : Reemplazar el <a href="mailto:..."> por texto plano <td>{usuario.correoInstitucional}</td>
* Limpieza CSS : Eliminar las clases .correo-link que ya no se usaban

Alucinación detectada

La IA agregó funcionalidad no solicitada (enlaces mailto) durante una refactorización anterior. Esto es un patrón común que requiere supervisión humana.

Prompts representativos

"Porque le pusiste un link a los correos en la parte de usuarios quitalos"

ETAPA 87: Reporte Visual v1 (Complejo con Código)

Contexto

Gerald pidió a la IA que generara un reporte .md para compartir con sus compañeros, documentando problemas de accesibilidad y diseño en las pantallas del módulo Investigador.

Qué se hizo con IA

* Estructura inicial propuesta  (muy completa):
  * Convenciones globales
  * Campos minados conocidos
  * Módulos ya auditados
  * Secciones por pantalla con código a pegar
  * Tareas fuera de frontend
  * Definition of Done
* Primera versión del reporte : Incluía análisis de 5 pantallas con:
  * Tablas de problemas por diseño y accesibilidad
  * Código JSX completo para cada corrección
  * CSS específico a agregar
  * Checklist detallado

Insight humano crítico

"No tan complejo, que me permita enviarlo a mis compañeros, ademas que enfocate solo en los cambios necesarios que puedes recomendar. Ademas toma mas capturas del mismo modulo" El usuario pidió simplificar y enfocarse en cambios necesarios, no en código completo.

ETAPA 88: Reporte Visual v2 (Simple, Solo Visible)

Qué se hizo con IA

* Segunda versión : Más enfocada, con 10 cambios específicos:
  1. Quitar mayúsculas de títulos y badges
  2. Arreglar footer institucional (contraste)
  3. Agregar labels a filtros
  4. Arreglar botones repetidos (contexto)
  5. Arreglar contador del buscador
  6. Arreglar asteriscos de campos obligatorios
  7. Arreglar fechas en formato ISO
  8. Corregir error tipográfico "Ciertan" → "Cierran"
  9. Arreglar "All" en inglés
  10. Arreglar jerarquía de botones
* Cada cambio incluía código JSX/CSS específico

Insight humano crítico

"Creo que no puedes pedir cambios en el codigo sin ver su estado actual, enfocate en lo que si es visible sin codigo" El usuario detectó que la IA estaba sugiriendo cambios a ciegas sin conocer el estado real del código.

ETAPA 89: Reporte Visual v3 (Solo Observaciones)

Qué se hizo con IA

* Tercera versión : Reporte puramente visual, sin sugerencias de código:
  * 🔴 Alta prioridad (9 observaciones): Mayúsculas, "Ciertan", "All", headers en mayúsculas, fechas ISO
  * 🟡 Media prioridad (7 observaciones): Footer contraste, jerarquía botones, contadores ubicación
  * 🟢 Baja prioridad (3 observaciones): Placeholders útiles, fechas bien formateadas, breadcrumbs
* Resumen por pantalla : Tabla indicando cuántos cambios necesita cada una de las 10 pantallas

Insight humano crítico

"Que te dije de cambios de codigo que no sabes si estan aplicados. Mejor no intentes ver lo de accesibilidad dejalo como trabajo humano" El usuario decidió que la accesibilidad sería trabajo humano del equipo, no de la IA.

Lección

La IA debe reconocer sus limitaciones. Cuando no puede ver el código actual, no debe proponer cambios específicos. El reporte visual final fue aceptado porque solo documentaba lo observable en capturas.

ETAPA 90: Validación Manual y Delegación al Equipo

Qué se hizo con IA

* Cierre del bloque de reportes : El usuario validó manualmente todo y dio sus recomendaciones al equipo.
* Reflexión sobre liderazgo : El usuario preguntó si era un buen jefe de proyecto. La IA identificó 4 razones concretas:
  1. Supo poner límites a la herramienta
  2. Validación manual (Control de Calidad)
  3. Delegación efectiva
  4. Gestión del tiempo y enfoque

Prompts representativos

"Ok ya revise todo a mano. Di mis recomendaciones al equipo y voy a trabajar en algo mas. Crees que soy un buen jefe de proyecto?" "Me referia a con mi equipo de trabajo no contigo tontita"

Alucinación detectada

La IA inicialmente interpretó la pregunta sobre liderazgo como si fuera sobre la relación IA-usuario, no sobre el equipo humano. Tras la corrección del usuario, ajustó la respuesta correctamente.

ETAPA 91: Decisión: Lector PDF vs Rúbrica Automática

Contexto

El usuario tenía dos features pendientes:

1. Lector de PDFs en línea para revisiones
2. Cargar archivo de rúbrica Excel y auto-llenar la interfaz

Qué se hizo con IA

* Análisis comparativo  con criterios de PM: | Criterio | Lector PDF | Rúbrica automática | | ------ | ------ | ------ | | Alcance | Acotado | Ambicioso | | Tiempo | 2-4 días | 2-4 semanas | | Riesgo técnico | Bajo | Alto | | Dependencias | Ninguna | Requiere lector primero | | Impacto visual | Inmediato | Se nota después | | Beneficiarios | Todos los roles | Solo evaluadores |
* Recomendación : Empezar por el Lector PDF porque:
  1. Victoria temprana para el equipo
  2. Base técnica de la rúbrica automática
  3. Menor riesgo de fracaso
  4. Beneficio transversal
  5. Datos para diseñar la rúbrica automática después

Insight humano

"Con lo de la rubrica me referia a que leyera la rubrica de este archivo rellenado y solo pusiera los valores y los datos de los productos academicos no que evaluara y exportara a la rubrica" El usuario aclaró que no quería evaluación automática con IA, sino parseo estructurado de Excel. Esto simplificaba enormemente el alcance.

Decisión final

"Empecemos con el lector de los archivos primero cuales son los pasos"

ETAPA 92: Implementación Inicial PDFViewer (react-pdf)

Qué se hizo con IA

* Plan de implementación en 6 pasos :
  1. Elegir librería (react-pdf)
  2. Instalar dependencia + configurar worker
  3. Crear componente PDFViewer.jsx
  4. Crear estilos pdfViewer.css
  5. Integrar en pantallas (ExpedientePropuesta, MisPropuestas)
  6. Consideraciones (URLs, responsive, performance, accesibilidad)
* Componente completo  con:
  * Document y Page de react-pdf
  * Controles de navegación (anterior/siguiente)
  * Manejo de errores
  * Optimización para Vercel (CDN para worker)

Errores corregidos

* Worker no encontrado : La primera configuración usaba pdfjs.GlobalWorkerOptions.workerSrc con versión dinámica que resolvía a 6.3.289 (inexistente en CDN).

ETAPA 93: Fix Worker CDN (.js → .mjs)

Contexto

Error: Failed to fetch dynamically imported module: https://cdnjs.cloudflare.com/ajax/libs/pdf.js/4.0.379/pdf.worker.min.js (404)

Qué se hizo con IA

* Diagnóstico : En versiones 4.x de pdf.js, el worker cambió de .js a .mjs
* Solución intentada 1 : Versión fija 4.0.379 con .js → seguía 404
* Solución intentada 2 : Cambiar a .mjs → CDN no servía correctamente
* Solución definitiva : Usar new URL('pdfjs-dist/build/pdf.worker.min.mjs', import.meta.url) para que Vite empaquete el worker localmente

Errores corregidos

1. Versión dinámica 6.3.289 inexistente
2. Extensión .js incorrecta para v4.x (debe ser .mjs)
3. CDN externo inestable → empaquetado local con Vite

Lección

Los CDNs externos para workers son frágiles. La solución oficial de Vite es usar new URL(..., import.meta.url) para empaquetado local.

ETAPA 94: Fix CORS con Proxy en FastAPI

Contexto

Error: getHexString - ignoring invalid character → El PDF se cargaba pero el contenido era HTML, no PDF.

Qué se hizo con IA

* Diagnóstico : CORS bloqueaba las peticiones desde Vercel a Supabase Storage
* Solución : Crear endpoint proxy en FastAPI:

@router.get("/documentos/{documento_id}/ver")
async def ver_documento_en_linea(documento_id: int, db: Session = Depends(get_db)):
    documento = db.query(PropuestaDocumentos).filter(...).first()
    response = s3_client.get_object(Bucket=S3_BUCKET_NAME, Key=documento.rutaArchivo)
    return StreamingResponse(
        response['Body'].iter_chunks(),
        media_type="application/pdf",
        headers={"Access-Control-Allow-Origin": "*"}
    )



* Frontend actualizado : Usar urlVerEnLinea (proxy del backend) en lugar de urlDescarga (URL pública directa)

Errores corregidos

* CORS entre Vercel y Supabase Storage
* Content-Type incorrecto (application/octet-stream en lugar de application/pdf)

ETAPA 95: Migración a UniversalViewer (PDF + DOCX + Excel)

Contexto

"El punto es que el sistema soporta diferentes tipos de archivo, pueden ser pdfs, docs, o los excel como en las rubricas, o tablas de presupuesto, por lo que debemos preparar el sistema para cualquier tipo"

Qué se hizo con IA

* Instalación de librerías adicionales :

npm install docx-preview xlsx



* Creación de 4 componentes :
  1. PDFViewer.jsx (react-pdf)
  2. DocxViewer.jsx (docx-preview)
  3. ExcelViewer.jsx (xlsx/SheetJS)
  4. UniversalViewer.jsx (cerebro que decide cuál usar)
* UniversalViewer : Detecta extensión del archivo y renderiza el visor correcto automáticamente. Incluye fallback para imágenes y otros tipos.

Errores corregidos

* Soporte limitado a PDF → soporte universal para PDF, Word, Excel, imágenes

ETAPA 96: Fix Error DOCX "Can't find end of central directory"

Contexto

Error: Can't find end of central directory : is this a zip file? al intentar abrir un .docx

Qué se hizo con IA

* Diagnóstico : La librería docx-preview recibía HTML (página de error) en lugar del archivo .docx real. Los archivos .docx son ZIPs comprimidos; al intentar descomprimir HTML, fallaba.
* Causas identificadas :
  1. El endpoint proxy devuelve error HTML
  2. El bucket de Supabase no es público
  3. El rutaArchivo en la BD está mal formado
* Mejora del DocxViewer : Validación robusta antes de renderizar:
  * Verificar response.ok
  * Verificar Content-Type no sea HTML
  * Verificar tamaño del blob > 0
  * Mensaje de error claro con botón de descarga directa

Errores corregidos

* Error críptico de JSZip → mensaje claro para el usuario

ETAPA 97: Fix Error 404 Endpoint No Existe

Contexto

Error: GET https://sgpi-fondos-vie-reparaciones.onrender.com/documentos/44/ver 404 (Not Found)

Qué se hizo con IA

* Diagnóstico : El endpoint /documentos/{id}/ver nunca fue creado en el backend, o tenía un prefijo diferente.
* Insight humano : El usuario notó que el documentoId era 44, no 5 (propuestaId). La IA explicó que son IDs diferentes.
* Solución final : Como el bucket de Supabase es  público ,  no se necesita proxy del backend . El frontend puede hacer fetch() directamente a urlDescarga (URL pública de Supabase).

Alucinaciones detectadas

1. La IA asumió que el proxy era necesario cuando el bucket era público
2. La IA sugirió rutas absolutas incorrectas (con http dentro de la ruta de Supabase)
3. La IA no detectó que el endpoint no existía hasta que el usuario reportó el 404

Lección

Cuando un bucket de Supabase es público,  no se necesita proxy del backend . Supabase Storage público habilita CORS por defecto, permitiendo fetch() directo desde el frontend.

ETAPA 98: Fix Validación Firma PK

Contexto

Error: El archivo no es un .docx válido (firma: "PK", esperado: "PK") — mensaje contradictorio.

Qué se hizo con IA

* Diagnóstico : Los archivos .docx (ZIPs) empiezan con 4 bytes PK\x03\x04. El código esperaba exactamente la cadena de 2 caracteres "PK", pero al comparar 4 bytes con 2 caracteres, la comparación fallaba.
* Solución : Leer solo los primeros 2 bytes:

const primerBytes = new Uint8Array(arrayBuffer.slice(0, 2));
const firma = String.fromCharCode(primerBytes[0], primerBytes[1]);
if (firma !== 'PK') { /* error */ }



Insight humano

"La x del visor de documentos no sirve pero al menos ya se ve el documento" El usuario confirmó que el documento se veía, pero la X del modal no funcionaba.

ETAPA 99: Fix Modal Duplicado (X No Cierra)

Contexto

La X del visor de documentos no cerraba el modal.

Qué se hizo con IA

* Diagnóstico arquitectónico : Había  DOS modales apilados :
  1. Modal de PanelDocumentos (con X funcional → setDocAbierto(null))
  2. Modal interno de DocxViewer (con X rota → onClose={() => {}}) El modal interno se pintaba encima (z-index 9999), por lo que la X visible era la rota.
* Solución : Los visores (DocxViewer, ExcelViewer, PdfViewer) deben ser  solo contenido , sin modal propio. El único modal es el de PanelDocumentos.
* Refactorización de 4 archivos :
  * DocxViewer.jsx: Solo contenido, sin overlay/modal
  * ExcelViewer.jsx: Solo contenido
  * PDFViewer.jsx: Solo contenido
  * UniversalViewer.jsx: Solo badge + contenido

Alucinación detectada

La IA inicialmente creó cada visor con su propio modal completo (overlay, header, botón cerrar), causando duplicación. La arquitectura correcta es un solo modal en el componente padre.

ETAPA 100: Fix URL Pública Directa (Sin Proxy)

Contexto

El botón "Descargar" seguía mandando a la URL del proxy roto (/documentos/44/ver) en lugar de la URL pública de Supabase.

Qué se hizo con IA

* Corrección final : Ambos botones (Ver y Descargar) usan doc.urlDescarga directamente:

// Botón Ver
onClick={() => abrirVisor(doc)} // usa doc.urlDescarga internamente

// Botón Descargar
<a href={doc.urlDescarga} download={doc.nombreArchivo}>



* Eliminación de urlVerEnLinea : Como el bucket es público, no se necesita el proxy del backend. Se eliminó toda referencia al endpoint inexistente.

Errores corregidos

* Descargar mandaba a 404 → ahora usa URL pública de Supabase directamente

4. Estadísticas Finales de la Parte 12

Interacciones con IA

* Total de mensajes del usuario documentados:  ~40
* Prompts significativos:  ~35
* Respuestas extensas de la IA:  ~40

Errores corregidos

* CSS/Admin:  2  (mayúsculas, mailto)
* Reportes visuales:  3 iteraciones  (complejo → simple → solo visible)
* Visor PDF:  3  (worker versión, .mjs, CDN)
* Visor DOCX:  3  (HTML disfrazado, firma PK, modal duplicado)
* URLs y rutas:  2  (404 endpoint, URL pública directa)
* Total: 13 errores corregidos

Alucinaciones detectadas

* mailto no pedido: 1
* Código sugerido sin ver estado actual: 1
* Proxy innecesario para bucket público: 1
* Modal duplicado por diseño: 1
* Total: 4 alucinaciones

Archivos afectados

* Componentes creados :
  * PDFViewer.jsx (solo contenido)
  * DocxViewer.jsx (solo contenido)
  * ExcelViewer.jsx (solo contenido)
  * UniversalViewer.jsx (cerebro)
* Componentes actualizados :
  * PanelDocumentos.jsx (modal único)
* CSS actualizados :
  * AdminPanel.css (override mayúsculas)
  * pdfViewer.css (estilos del visor)
* Reportes generados :
  * Reporte visual v1, v2, v3 (3 iteraciones)
* Total: 8+ archivos

Librerías instaladas

* react-pdf (visor de PDFs)
* docx-preview (visor de Word)
* xlsx (SheetJS, visor de Excel)
* pdfjs-dist (worker de PDF.js)

5. Lecciones Aprendidas

5.1 Sobre reportes para equipos

1. Simplicidad sobre completitud : Un reporte que es demasiado complejo no se comparte. El usuario pidió simplificar 3 veces hasta llegar al formato adecuado.
2. No sugerir código sin ver el estado actual : La IA no debe proponer cambios específicos de código cuando no conoce el estado real de los archivos. Debe limitarse a observaciones visuales.
3. La accesibilidad puede ser trabajo humano : El usuario decidió que la implementación de accesibilidad sería manual del equipo, no automatizada por la IA. La IA debe respetar esta decisión.

5.2 Sobre la implementación de visores de documentos

1. Los CDNs externos son frágiles : Para workers de PDF.js, el empaquetado local con Vite (new URL(..., import.meta.url)) es más robusto que depender de CDNs.
2. Los buckets públicos de Supabase habilitan CORS por defecto : No se necesita un proxy del backend cuando el bucket es público. El frontend puede hacer fetch() directamente.
3. Validar firmas de archivos : Antes de intentar renderizar un documento, verificar que los primeros bytes coincidan con el formato esperado (PK para ZIP/DOCX, %PDF para PDF).
4. Un solo modal por componente padre : Los visores deben ser solo contenido. El modal (overlay, header, botón cerrar) debe estar en el componente padre para evitar duplicación y conflictos de z-index.

5.3 Sobre el control humano

1. El usuario debe poner límites claros :  "Mejor no intentes ver lo de accesibilidad dejalo como trabajo humano"  — el usuario decidió dónde termina la IA.
2. El usuario debe validar manualmente :  "Ya revise todo a mano"  — la IA genera, el humano valida.
3. El usuario debe delegar :  "Di mis recomendaciones al equipo"  — la IA estructura, el humano distribuye.
4. El usuario debe priorizar :  "Empecemos con el lector de los archivos primero"  — la IA analiza opciones, el humano decide.

6. Conclusión

Esta duodécima parte documenta la fase de  reportes para equipo  y  implementación de visores de documentos , demostrando que:

En reportes para equipos

La IA es excelente para estructurar información, pero el formato y alcance deben ser controlados por el usuario. Tres iteraciones fueron necesarias para llegar al formato adecuado:

1. v1: Complejo con código → rechazado
2. v2: Simple con código → rechazado (no conoce estado actual)
3. v3: Solo observaciones visuales → aceptado

En implementación técnica

La IA es eficaz para generar código completo, pero requiere supervisión en:

* Decisiones arquitectónicas (¿proxy vs directo?)
* Validación de supuestos (¿el bucket es público?)
* Debugging iterativo (13 errores corregidos en cadena)

En liderazgo de proyecto

Gerald demostró ser un buen PM al:

* Poner límites a la IA
* Validar manualmente
* Delegar al equipo
* Priorizar features (lector PDF antes que rúbrica automática)
* Decidir cuándo la accesibilidad es trabajo humano El proyecto quedó con:
* ✅ Reporte visual aceptado por el equipo
* ✅ Validación manual completada
* ✅ Visor Universal de Documentos funcional (PDF + DOCX + Excel)
* ✅ Modal único con X funcional
* ✅ URLs públicas de Supabase directas (sin proxy innecesario)
* ✅ Validación de firmas de archivos (PK, %PDF)
* ✅ Soporte para alto contraste en visores

Cobertura de rúbrica

* ✅  Lector de documentos en línea : Implementado para PDF, Word y Excel
* ⏳  Importar rúbrica desde Excel : Pendiente (planificado para después del lector)

Documento generado:  Diciembre 2026  Versión:  12.0 (Reportes Visuales para Equipo e Implementación del Visor Universal de Documentos)  Complementa:

* Partes 1-11 (Documentación anterior)

Capítulo 3: Plan de Pruebas Integral e Implementación de Parsers de Formulación

1. Introducción

Esta parte documenta dos fases críticas del proyecto que se desarrollaron en paralelo: la  construcción de un plan de pruebas integral  para verificar que cada módulo cumple al 100% con el alcance del proyecto, y la  implementación de parsers de importación  que permiten rellenar automáticamente las tablas de la base de datos cuando el investigador sube los formularios oficiales (Form-04 en .docx, Form-05 y Form-06 en .xlsx) desde el dashboard de propuestas. El trabajo fue particularmente desafiante por tres razones: (1) el plan de pruebas debía cubrir 7 módulos funcionales, 4 escenarios end-to-end y reglas de negocio transversales derivadas de las Disposiciones 2027; (2) la decisión arquitectónica inicial descartaba parsear el Form-04 porque se consideraba "demasiado complejo", pero el usuario insistió correctamente en que era perfectamente viable dado el formato fijo y numerado del documento oficial; (3) el parser de Word atravesó múltiples iteraciones porque python-docx no discrimina checkboxes marcados como "Sí" versus "No" sin lógica adicional.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
116	Plan de Pruebas Integral basado en Disposiciones VIE 2027	Total (estructura completa)	0
117	Datos de prueba para Form-04 (proyecto IoT Café)	Alto (generación coherente)	0
118	Datos de prueba para Form-05 y Form-06	Alto (datos sincronizados)	0
119	Botón "Subir Doc" - implementación funcional	Alto (validaciones + feedback)	2 (SeaweedFS legacy, catch engañoso)
120	Parser de Form-05 y Form-06 (openpyxl en backend)	Alto (reescritura endpoints)	0
121	Parser de Form-04 (.docx con python-docx)	Total (regex + tablas)	0
122	Endpoint de importación y registro en BD	Alto (lógica de guardado)	1 (Pylance undefined variable)
123	Handler dual: parsear + subir a S3	Alto (unificación de flujos)	1 (solo subía sin parsear)
124	Generador de archivo de prueba .docx	Alto (estructura oficial)	0
125	Debug endpoint para diagnóstico del parser	Medio (endpoint de diagnóstico)	1 (ruta 404)
126	Refinamiento: discriminación ☑ Sí vs ☑ No	Alto (lógica robusta)	1 (checks invertidos)
127	Modo debug con impresión a consola	Medio (print estratégicos)	1 (falta de debug en v2)
128	Corrección final parser: tablas, TRL, productos, firma	Alto (regex reescritos)	1 (TRL siempre 1, firma vacía)

Estadísticas adicionales:

* Errores corregidos:  9
* Alucinaciones detectadas:  2  (descarte inicial del parser de Word, olvido de discriminar Sí/No)
* Archivos creados/modificados:  10+
* Tecnologías: python-docx, openpyxl, FastAPI endpoints, fetch nativo

3. Detalle por Etapa

ETAPA 116: Plan de Pruebas Integral basado en Disposiciones VIE 2027

Contexto

"Te voy a pasar todos los documentos necesarios para que hagamos un plan de pruebas para ver que cada modulo esta cumpliendo al 100% el alcance del proyecto y lo esperado de este. Espera a que te pase todos mis archivos" Tras completar los refinamientos de la Parte 13, el siguiente hito fue construir un plan de pruebas exhaustivo basado en los documentos normativos oficiales (Disposiciones 2027, Rúbricas, Form-04/05/06/07/08, Diagrama de Procesos y Schema SQL).

Qué se hizo con IA

* Estructura del plan en 7 módulos funcionales :
  1. Módulo 1: Formulación  (Investigador Coordinador) - 16 casos Form-04, 7 casos Form-05, 8 casos Form-06
  2. Módulo 2: Dictamen de Vinculación  - 6 casos
  3. Módulo 3: Comité Técnico  - 15 casos (asistente + rúbrica + consolidación)
  4. Módulo 4: Consejo de Escuela  - 7 casos (Form-07/08)
  5. Módulo 5: VIE  - 9 casos (gestora + CIE + dirección)
  6. Módulo 6: Administración  - 7 casos (SuperAdmin)
  7. Módulo 7: Consulta Histórica  - 4 casos
* Cobertura transversal :
  * Seguridad y autenticación (4 casos)
  * Accesibilidad WCAG 2.1 AA (5 casos)
  * Reglas de negocio críticas (10 casos derivados de Disposiciones)
* Escenarios end-to-end : 3 escenarios completos
  * E2E 1: Propuesta de Fortalecimiento aprobada
  * E2E 2: Desarrollo Tecnológico con subsanación
  * E2E 3: Propuesta rechazada
* Pruebas de base de datos : 6 casos de integridad referencial + datos semilla requeridos
* Criterios de aceptación : 10 puntos verificables
* Plan de ejecución : 10 fases, 17 días hábiles, responsables asignados (Nahomy, Gerald, Deryan, Félix)

Prompts representativos

"Dame datos para llenar el form-04" "Ok ahora los otros dos forms de la propuesta" "Ok antes de seguir con el flujo de pruebas hay algo que queriamos implementar desde el dashboard de propuestas, hay un boton que se llama subir propuesta estaba pensando en hacerlo funcional"

ETAPA 117: Datos de Prueba para Form-04 (Proyecto IoT Café)

Contexto

Para ejecutar el plan de pruebas, el equipo necesitaba un conjunto de datos realista y coherente que cumpliera todas las reglas de negocio (presupuesto máximo de 4M/año para Básica/Aplicada, TRL coherente, productos mínimos según horas, etc.).

Qué se hizo con IA

* Diseño del escenario : Proyecto de AgroTech (IoT + Machine Learning para café de altura)
  * Modalidad: Investigación Básica y Aplicada
  * Horas totales del equipo: 15 horas (exige mínimo 2 productos académicos)
  * TRL 3 (Prueba experimental de concepto) - coherente con Básica/Aplicada
  * Presupuesto Año 1: ₡4,000,000 exacto (tope máximo Disp. 4.2)
  * Bienes duraderos solo en Año 1 (cumple Disp. 2.3.9)
* Datos completos para las 16 ventanas del Form-04 :
  1. Identificación, financiación, instrumentos, PI, TRL
  2. Resumen en español + abstract en inglés (con palabras clave y keywords)
  3. Equipo: 2 investigadores TEC + 1 colaborador externo UCR
  4. Problema, objetivos (general + 3 específicos), estado del arte, metodología
  5. Plan de acción con 11 actividades y riesgos asociados
  6. Presupuesto trienal con 15 partidas detalladas
  7. Productos académicos (Opción 1 WoS + Opción 2 SciELO)
  8. Divulgación, aspectos éticos, hoja de ruta, referencias, firma
* Script de inyección automática : JSON estructurado listo para inyectar en localStorage con el formato exacto que usa cargarPropuestaBD(), permitiendo probar sincronización, cálculo de productos y generación de PDF sin llenado manual

Lección

Un buen set de datos de prueba no es solo "relleno": debe estar diseñado para  disparar reglas de negocio específicas  (tope presupuestario exacto, mínimo de productos, bienes duraderos solo en Año 1, TRL coherente con modalidad) para que la prueba sea significativa.

ETAPA 118: Datos de Prueba para Form-05 y Form-06

Contexto

"Ok ahora los otros dos forms de la propuesta" Para probar la sincronización bidireccional Form-04 ↔ Form-05 ↔ Form-06, los datos debían ser consistentes entre los tres formularios.

Qué se hizo con IA

* Form-05 (Plan de Acción y Riesgos) :
  * 11 actividades distribuidas en 24 meses
  * Cada actividad con su riesgo y medida de mitigación (requisito obligatorio ⛔ de la Rúbrica)
  * Giras de campo incluidas (duración 0.07 meses = 2 días/30)
  * Pasantía nacional UCR
  * Informes de avance en meses 12 y 24 (nota oficial del Excel)
  * 4 riesgos transversales en matriz adicional
* Form-06 (Presupuesto) :
  * 15 partidas distribuidas en Año 1 y Año 2
  * Códigos OG oficiales del catálogo VIE (1-01-01-01 hasta 5-99-03-01)
  * Becas estudiante asistente especial: ₡2,400/hora (Nota 7)
  * Máximo 10 meses de nombramiento (Nota 8)
  * Contratación externa: 6.4% del operativo (≤30% Disp. 2.6.7)
  * Sin transporte institucional (Nota 2)
  * Licencias de software como equipo duradero (Nota 1)
* Scripts de inyección  para ambos formularios con sincronización automática al Form-04

Checklist de cumplimiento normativo generado

10 reglas verificables con el dato que las dispara y el módulo donde se valida, facilitando la ejecución manual del plan de pruebas.

ETAPA 119: Botón "Subir Doc" - Implementación Funcional

Contexto

"Ok antes de seguir con el flujo de pruebas hay algo que queriamos implementar desde el dashboard de propuestas, hay un boton que se llama subir propuesta estaba pensando en hacerlo funcional" El botón "📤 Subir Doc" existía visualmente pero no estaba conectado correctamente. Tenía 3 problemas: mensajes legacy de SeaweedFS, catch que marcaba como "enviado" aunque fallara, y falta de validación de tipo de archivo.

Qué se hizo con IA

* Validación de tamaño : 25 MB máximo
* Validación de tipo MIME según formulario :
  * Form-04: PDF, DOC, DOCX
  * Form-05: XLSX, XLS, PDF
  * Form-06: XLSX, XLS, PDF
* Manejo de errores honesto : Solo marca como "enviado" si la subida fue exitosa
* Feedback claro : Mensajes diferenciados para éxito y error, con detalle técnico del fallo
* Limpieza del input : e.target.value = '' para permitir re-subir el mismo archivo

Alucinación inicial

La IA inicialmente sugirió que el botón solo debía subir el archivo a S3 sin parsear, porque "parsear Word es demasiado complejo". El usuario corrigió esta visión: dado que se conoce el formato exacto del documento oficial, sí es viable.

ETAPA 120: Parser de Form-05 y Form-06 (openpyxl en Backend)

Contexto

"El asunto es que no rellena en base de datos la parte de la info de la propuesta, no rellena las tablas, solo la de propuesta documentos. Por lo que habria que fabricar un nuevo endpoint que ademas de subir el documento a S3 tambien lo lea linea por linea y cargue lo correspondiente a la base" El botón "Subir Doc" solo subía el archivo físico a S3 pero no rellenaba las tablas de la base de datos (Actividades, Riesgos, MedidasMitigacion, PresupuestoPropuesta).

Qué se hizo con IA

* Creación de src/api/routers/propuesta_import.py  con dos endpoints:
  * POST /api/propuestas/{propuesta_id}/importar-form05
  * POST /api/propuestas/{propuesta_id}/importar-form06
* Parser de Form-05  con openpyxl:
  * Búsqueda dinámica de la fila de encabezados ("OBJETIVO")
  * Iteración de filas extrayendo: objetivo, actividad, resultado, riesgo, mitigación, mes inicio, duración
  * Creación de registros en cascada: Actividades → Riesgos → MedidasMitigacion
  * Detección automática de giras, pasantías e informes por palabras clave
* Parser de Form-06  con openpyxl:
  * Iteración de hojas por año (2027, 2028, 2029)
  * Validación de códigos OG (formato X-XX-XX-XX)
  * Categorización automática: códigos 2- = Materiales, 6- = Becas, 5- = Equipo duradero
  * Creación de registros en PresupuestoPropuesta con flag esDuradero

Prompts representativos

"Pero si se puede tenemos ambos archivos y tenemos como relacionarlos"

ETAPA 121: Parser de Form-04 (.docx con python-docx)

Contexto

"El form 04 no es tan complejo, solo es largo" El Form-04 oficial es un documento Word lineal con secciones numeradas (1.a a 18), tablas específicas (Cuadro 2, 3, 4, 5) y checkboxes (Secciones 1, 13, 15). A pesar de su longitud, su estructura fija lo hace perfectamente parseable.

Qué se hizo con IA

* Instalación de python-docx  en el backend
* Creación de src/services/form04_parser.py  con:
  * Extracción de texto completo de párrafos
  * Expresiones regulares para cada sección numerada
  * Funciones auxiliares para detectar tablas por sus encabezados
  * Parseo de 5 tablas: Investigadores TEC, Colaboradores, Presupuesto, Financiamiento, Firma
  * Detección de checkboxes (☑, ✓, ✔, ☒, ✅)
  * Extracción de objetivos específicos como lista numerada
  * Limpieza de montos (₡, comas, espacios)
* Diccionario estructurado de salida  con 25+ campos:
  * Datos básicos (título, fechas, modalidad)
  * Sección 1: 10 preguntas con checkboxes
  * Secciones narrativas (resumen, problema, objetivos, estado del arte, metodología)
  * Tablas (investigadores, colaboradores, presupuesto, financiamiento)
  * Productos académicos (14a y 14b)
  * Resguardo, divulgación, aspectos éticos
  * Hoja de ruta, referencias, firma

Alucinación detectada

La IA inicialmente descartó la viabilidad del parser de Word argumentando complejidad. El usuario demostró que era perfectamente posible dado el formato fijo del documento oficial.

ETAPA 122: Endpoint de Importación y Registro en BD

Contexto

"Te faltaron las tablas y los checks, esos tambien estan en el form del frontend"   "Me referia a que debes agregarlo al parser" Tras la primera versión del parser, el usuario notó que faltaba extraer las tablas (Cuadros 2-5) y los checkboxes (Secciones 1, 13, 15).

Qué se hizo con IA

* Ampliación del parser  para incluir:
  * Cuadro 2: Investigadores TEC (nombre, ORCID, instancia, rol, horas, nombramiento)
  * Cuadro 3: Colaboradores externos (nombre, ORCID, institución)
  * Cuadro 4: Presupuesto por año (2027, 2028, 2029, Total)
  * Cuadro 5: Financiamiento adicional (externo, contrapartida, cofinanciamiento)
  * Checkboxes Sección 1 (1.a a 1.k)
  * Checkboxes Sección 13 (resguardo)
  * Checkboxes Sección 15 (aspectos éticos)
  * Sección 18: Firma (nombre, cédula, firmado digital)
* Endpoint POST /api/propuestas/{propuesta_id}/importar-form04  que:
  1. Parsea el .docx
  2. Actualiza Propuestas (título)
  3. Crea o actualiza PropuestaContenido (resumen, problema, objetivos, etc.)
  4. Crea o actualiza PropuestaDeclaraciones (checkboxes mapeados a booleanos)
  5. Maneja transacciones con rollback en caso de error

Error de Pylance corregido

"_es_tabla_financiamiento" is not defined
"_parsear_tabla_financiamiento" is not defined



Causa: funciones auxiliares faltantes en la primera versión del parser. Solución: agregar las definiciones completas.

ETAPA 123: Handler Dual: Parsear + Subir a S3

Contexto

"Pero el handler debe hacer ambas cuando es un docx guardar el form en la base y subir el archivo a S3" El handler original solo subía el archivo a S3 sin parsear. El usuario exigió que, para archivos .docx del Form-04, el sistema hiciera ambas cosas: parsear y rellenar la BD, Y subir el archivo físico a S3 como respaldo.

Qué se hizo con IA

* Reescritura de handleSubirDocumentoFormulario  con 4 casos:
  1. Form-04 (.docx) : Parsear + subir a S3
  2. Form-05 (.xlsx) : Parsear + subir a S3
  3. Form-06 (.xlsx) : Parsear + subir a S3
  4. PDF u otros : Solo subir a S3 (no parseable)
* Flujo del caso Form-04 :
  1. Enviar al endpoint /importar-form04 (rellena tablas de BD)
  2. Subir archivo físico a S3 con propuestaService.subirDocumentoFormulario
  3. Mensaje de éxito detallado con secciones extraídas y nombre del archivo
* Mensajes diferenciados por caso :
  * Form-04: "X secciones extraídas y guardadas + archivo subido a Supabase Storage"
  * Form-05: "X actividades guardadas + archivo subido"
  * Form-06: "X rubros presupuestarios guardados + archivo subido"

Lección

Cuando una funcionalidad requiere múltiples acciones (parsear + subir), el handler debe orquestar ambas de forma secuencial y atómica: si el parseo falla, no se sube el archivo; si la subida falla, el parseo ya quedó registrado pero se informa del error.

ETAPA 124: Generador de Archivo de Prueba .docx

Contexto

"Puedes hacerme un generador de un archivo de prueba con esa estructura" Para probar el parser de Form-04 de forma controlada, se necesitaba un archivo .docx con la estructura exacta del oficial, usando los datos del proyecto IoT del café.

Qué se hizo con IA

* Creación de generador_form04_prueba.py  con python-docx:
  * Encabezado institucional (Vicerrectoría de Investigación y Extensión)
  * Tabla de datos básicos (nombre, fechas)
  * Sección 1 completa con checkboxes Unicode (☑/☐)
  * Cuadro 1: TRL con 9 niveles (TRL 3 marcado)
  * Sección 2: Resumen + abstract + palabras clave
  * Cuadro 2: Investigadores TEC (2 filas)
  * Cuadro 3: Colaboradores externos (1 fila)
  * Secciones 4-8: Problema, objetivos, estado del arte, metodología
  * Cuadro 4: Presupuesto por año
  * Cuadro 5: Financiamiento adicional
  * Sección 12: Productos académicos (Cuadros 6 y 7)
  * Secciones 13-18: Resguardo, divulgación, ética, hoja de ruta, referencias, firma
* Tabla de validación  que mapea cada sección del documento con el valor esperado en el JSON del parser

Prompts representativos

"Funciona a medias. Los checks parece que no los lee para nada, y algunas secciones tambien esta wakey wakey"

ETAPA 125: Debug Endpoint para Diagnóstico del Parser

Contexto

"Sigue fallando demasiado, puedes hacerle una especie de debug que te pueda pasar para que veas que partes del codigo debes mejorar" El parser no funcionaba correctamente: los checkboxes no se leían y algunas secciones quedaban vacías. Se necesitaba una herramienta de diagnóstico.

Qué se hizo con IA

* Endpoint de debug  POST /api/debug/parse-form04 que devuelve:
  * Nombre y tamaño del archivo
  * Texto crudo extraído por python-docx (primeros 2000 caracteres)
  * Datos estructurados finales (JSON)
  * Errores y traceback si los hay
* Prueba con curl/Postman :

curl -X POST "http://localhost:8000/api/debug/parse-form04" \
  -H "Authorization: Bearer TOKEN" \
  -F "archivo=@Form04_Prueba.docx"



Error 404 corregido

"POST https://sgpi-fondos-vie-reparaciones.onrender.com/api/parse-form04 404 (Not Found)" Causa: el endpoint no estaba registrado en main.py. Solución: agregar el router al registro principal de FastAPI.

ETAPA 126: Refinamiento - Discriminación ☑ Sí vs ☑ No

Contexto

El debug reveló el problema principal: el parser detectaba cualquier símbolo ☑ como "marcado", pero no discriminaba si estaba marcando "Sí" o "No". Resultado: todas las preguntas aparecían como aplica: true incluso cuando el usuario había marcado "☑ No".

Qué se hizo con IA

* Reescritura de la lógica de checkboxes  con función extraer_si_no_detalle:
  * Busca patrón ☑ Sí o ☑ No explícitamente
  * Extrae el detalle (texto explicativo) que sigue al "Sí"
  * Retorna tupla (aplica: bool, detalle: str)
* Casos especiales :
  * 1.e Instrumento jurídico: sub-opciones (Convenio Nacional/Internacional)
  * 1.g Base posgrado: tres opciones (No / Sí parcial / Sí totalmente)
  * 1.j Innovación: sub-opciones (de Producto / de Proceso)
  * 1.k TRL: buscar número en la fila que tiene ☑
* Productos académicos : regex para filas de tabla con formato | ☑ | cantidad | Opción X | OE Y |
* Firma : búsqueda explícita de "Nombre completo", "Número de cédula", "Firma digital"

ETAPA 127: Modo Debug con Impresión a Consola

Contexto

"Me referia a que lo hicieras para poder hacer el debug y ver que datos no se estan cargando bien, me serviria que lo imprieras a la consola del backend" La segunda versión del parser (más robusta) había eliminado accidentalmente las impresiones de debug. El usuario las necesitaba para seguir diagnosticando.

Qué se hizo con IA

* Impresión estratégica en consola :
  1. 🔍 DEBUG: TEXTO CRUDO EXTRAÍDO DEL WORD (primeros 1500 caracteres, con saltos reemplazados por |)
  2. 📊 DEBUG: DATOS FINALES PARSEADOS DEL FORM-04 (JSON completo con indent=2)
* Manejo de errores con traceback completo :

except Exception as e:
    print(f"\n❌ ERROR CRÍTICO EN EL PARSER: {str(e)}\n")
    import traceback
    traceback.print_exc()



Resultado del debug

El usuario compartió la salida completa, revelando:

* ✅ Texto crudo se extrae correctamente (checkboxes ☑ visibles)
* ❌ modalidad: "" (vacía)
* ❌ otras_fuentes.aplica: true (debería ser false, marcó "☑ No")
* ❌ instrumento_juridico.aplica: true (debería ser false)
* ❌ convenio_marco.aplica: true (debería ser false)
* ❌ info_confidencial.aplica: true (debería ser false)
* ❌ potencial_pi.aplica: true (debería ser false)
* ❌ trl: 1 (debería ser 3)
* ❌ firma: {nombre: "", cedula: "", firmado_digital: false} (vacía)
* ✅ Secciones narrativas, tablas y objetivos extraídos correctamente Este diagnóstico permitió identificar exactamente qué regex necesitaban corrección.

ETAPA 128: Corrección Final Parser - Tablas, TRL, Productos, Firma

Contexto

"Revisa la salida y comparala con el archivo de pruebas para ver como repararlo" Con el diagnóstico completo del debug, se procedió a la corrección final de todos los regex que fallaban.

Qué se hizo con IA

* Modalidad : buscar ☑ seguido del nombre exacto de la modalidad (no cualquier ☑ en el contexto)
* Checkboxes Sí/No : usar función extraer_si_no_detalle que busca ☑ Sí o ☑ No explícitamente
* TRL : buscar TRL X: seguido de ☑ en la misma línea
* Productos 14a : regex para filas de tabla | ☑ | cantidad | Opción X | OE Y |
* Resguardo : buscar 1. Declaro conocer... ☑ Sí
* Aspectos éticos : buscar ¿Involucra... seres humanos... ☑ Sí
* Firma : regex para Nombre completo | valor | Número de cédula | valor | Firma digital | valor
* Mantenimiento del modo debug : impresiones de texto crudo y JSON final preservadas

Resultado esperado

Con esta corrección, el parser debería discriminar correctamente ☑ Sí vs ☑ No, extraer TRL=3, detectar productos marcados en tablas y leer la firma del coordinador.

4. Estadísticas Finales de la Parte 14

Interacciones con IA

* Total de mensajes del usuario documentados:  ~45
* Prompts significativos:  ~35
* Respuestas extensas de la IA:  ~40

Errores corregidos

* SeaweedFS legacy messages:  1
* Catch engañoso (marcaba enviado al fallar):  1
* Parser no discriminaba ☑ Sí vs ☑ No:  1
* TRL siempre 1:  1
* Firma vacía:  1
* Productos no detectados en tablas:  1
* Pylance undefined variable:  1
* Endpoint 404 (no registrado):  1
* Falta de debug en v2 del parser:  1
* Total: 9 errores corregidos

Alucinaciones detectadas

* Descarte inicial del parser de Word:  1
* Olvido de discriminar Sí/No en v1 del parser robusto:  1
* Total: 2 alucinaciones

Archivos afectados

* Backend :
  * src/services/form04_parser.py (nuevo, ~600 líneas)
  * src/api/routers/propuesta_import.py (nuevo, 3 endpoints)
  * src/api/routers/archivos.py (endpoint de importación)
  * requirements.txt (python-docx)
  * generador_form04_prueba.py (script de prueba)
* Frontend :
  * src/pages/investigador/InvestigadorPropuestas.jsx (handler dual)
* Total: 6+ archivos

Librerías instaladas

* Backend: python-docx==1.1.0, openpyxl==3.1.2 (ya presente)
* Frontend: sin nuevas dependencias

Endpoints creados

* POST /api/propuestas/{id}/importar-form04
* POST /api/propuestas/{id}/importar-form05
* POST /api/propuestas/{id}/importar-form06
* POST /api/debug/parse-form04 (diagnóstico)

5. Lecciones Aprendidas

5.1 Sobre planes de prueba basados en documentos normativos

1. Las Disposiciones son la fuente de verdad : Un plan de pruebas para un sistema regulatorio debe derivar sus casos directamente del documento normativo, no de supuestos del equipo.
2. Cobertura transversal obligatoria : Además de los módulos funcionales, deben probarse seguridad, accesibilidad y reglas de negocio de forma transversal.
3. Escenarios end-to-end son insustituibles : Las pruebas unitarias por módulo no detectan problemas de integración entre fases (ej. transiciones de estado, notificaciones, sincronización de datos).
4. Datos de prueba significativos : Un buen set de datos no es "relleno", debe estar diseñado para disparar reglas de negocio específicas (tope presupuestario exacto, mínimo de productos, TRL coherente).

5.2 Sobre parsing de documentos Word

1. Los .docx SÍ son parseables : A diferencia de los PDF, los .docx mantienen estructura XML interna. Con python-docx se pueden extraer párrafos y tablas de forma confiable.
2. Los checkboxes requieren lógica explícita : python-docx lee el texto plano, no interpreta checkboxes. Hay que buscar símbolos Unicode (☑, ✓, ✔, ☒, ✅) Y discriminar qué opción están marcando (Sí vs No).
3. Las tablas se identifican por encabezados : No por posición. Buscar nombre y apellidos + orcid en la primera fila es más robusto que asumir "la segunda tabla es la de investigadores".
4. Los regex deben ser tolerantes : Usar re.IGNORECASE | re.DOTALL y permitir variaciones en espacios/puntuación. Los documentos reales no son perfectos.

5.3 Sobre debugging de parsers

1. Imprimir el texto crudo es esencial : Sin ver qué extrae python-docx, es imposible ajustar los regex. El debug debe mostrar el texto crudo Y el JSON final.
2. Los errores silenciosos son los peores : Un parser que no falla pero extrae datos incorrectos es peor que uno que falla con error explícito. Los booleanos true por defecto son peligrosos.
3. El usuario es el mejor tester : Cuando el usuario dice "los checks no los lee para nada", hay que creerle y agregar debug inmediatamente, no insistir con la versión actual.

5.4 Sobre arquitectura de handlers duales

1. Una acción puede requerir múltiples operaciones : Subir un documento puede implicar parsear + guardar en BD + subir a S3 + registrar en PropuestaDocumentos.
2. Secuencia y atomicidad : Si el parseo falla, ¿se sube el archivo? Depende del diseño. Lo importante es que el usuario reciba feedback claro de qué pasó.
3. Mensajes honestos : "Error al subir a la nube, pero se guardó localmente" es mejor que "Guardado exitosamente" cuando en realidad falló.

5.5 Sobre la persistencia de la IA en descartar soluciones

1. La IA tiende a descartar soluciones complejas : Inicialmente insistió en que parsear Word era inviable. El usuario demostró lo contrario.
2. El conocimiento del dominio del usuario importa : El usuario sabía que el Form-04 tenía formato fijo y numerado, lo que lo hacía parseable. La IA no tenía ese contexto.
3. Iteración basada en evidencia : El debug endpoint permitió iterar 3 veces (v1, v2 robusta, v3 con debug) hasta llegar a una solución funcional.

6. Conclusión

Esta decimocuarta parte documenta una fase de madurez del proyecto, donde se completaron dos hitos críticos: el plan de pruebas integral y los parsers de importación de formularios.

Fortalezas demostradas por la IA

1. Plan de pruebas exhaustivo : Generación de 60+ casos de prueba organizados en 7 módulos, con cobertura transversal, escenarios E2E y criterios de aceptación verificables, todo derivado directamente de los documentos normativos.
2. Generación de datos de prueba coherentes : Un set de datos completo (Form-04 + Form-05 + Form-06) diseñado para disparar reglas de negocio específicas, con scripts de inyección automática.
3. Parsers completos : Implementación de 3 parsers (Form-04, Form-05, Form-06) que extraen datos estructurados y los persisten en las tablas correctas de la base de datos.
4. Iteración basada en debug : Tras detectar fallos, implementación de un endpoint de diagnóstico y refinamiento iterativo hasta lograr extracción correcta de checkboxes, tablas y firma.

Debilidades detectadas

1. Descarte prematuro de soluciones : La IA inicialmente descartó parsear el Form-04 por considerarlo "demasiado complejo", cuando era perfectamente viable.
2. No discriminación de checkboxes : La primera versión del parser robusto detectaba ☑ pero no diferenciaba ☑ Sí de ☑ No, causando que todas las preguntas aparecieran como true.
3. Pérdida de debug en refactor : Al reescribir el parser para hacerlo más robusto, se eliminaron accidentalmente las impresiones de debug que el usuario necesitaba.
4. Endpoints no registrados : El endpoint de debug devolvía 404 porque no se había registrado el router en main.py.

Estado del proyecto tras esta parte

* ✅ Plan de pruebas integral con 60+ casos y 10 fases de ejecución
* ✅ Datos de prueba completos para Form-04, Form-05 y Form-06
* ✅ Botón "Subir Doc" funcional con validaciones y feedback honesto
* ✅ Parser de Form-05 (Excel) que rellena Actividades, Riesgos, MedidasMitigacion
* ✅ Parser de Form-06 (Excel) que rellena PresupuestoPropuesta
* ✅ Parser de Form-04 (Word) que rellena PropuestaContenido y PropuestaDeclaraciones
* ✅ Handler dual que parsea Y sube a S3 simultáneamente
* ✅ Generador de archivo de prueba .docx con estructura oficial
* ✅ Debug endpoint y modo debug en consola para diagnóstico
* ✅ Corrección final del parser: discriminación ☑ Sí/No, TRL, productos, firma
* ⏳ Pendiente: Validación final del parser corregido con archivo de prueba real

Cobertura de features

* ✅  Importación de Form-04 (.docx) : Parser + endpoint + handler dual implementados
* ✅  Importación de Form-05 (.xlsx) : Parser + endpoint + handler dual implementados
* ✅  Importación de Form-06 (.xlsx) : Parser + endpoint + handler dual implementados
* ✅  Plan de pruebas integral : 7 módulos + transversales + E2E
* ✅  Datos de prueba : 3 formularios completos y sincronizados
* ⏳  Validación final del parser de Word : Requiere ejecutar el archivo de prueba con la v3 del parser

Documento generado:  Diciembre 2026  Versión:  14.0 (Plan de Pruebas Integral e Implementación de Parsers de Importación de Formularios)  Complementa:

* Partes 1-13 (Documentación anterior)

Capítulo 4: Sistema de Auditoría, RoleSwitcher, ExcelViewer y Parser Robusto

1. Introducción

Esta parte documenta la fase final de pulido del sistema, donde se completaron tres módulos importantes (Auditoría/Logs, RoleSwitcher para suplantación de roles, y ExcelViewer para vista previa de hojas de cálculo) y se blindó definitivamente el parser del Form-04 contra errores de base de datos. El trabajo fue particularmente intenso por la cantidad de errores encadenados que surgieron al desplegar el parser en producción: límites de VARCHAR(4000), conflictos con PgBouncer de Supabase, violaciones de constraints UNIQUE por inserts duplicados, y objetos SQLAlchemy que perdían su estado persistente tras rollbacks. El hilo conductor de esta parte es la  resiliencia : cada error revelaba una capa de complejidad adicional que la IA no había anticipado, obligando a iterar desde correcciones rápidas (cambiar const por let) hasta refactorizaciones profundas (implementar UPSERT real en lugar de DELETE+INSERT).

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
170	AsignacionGestoras: reemplazo de emojis por iconos SVG	Medio (consistencia visual)	0
171	RoleSwitcher: error 405 por ruta relativa en Vercel	Alto (diagnóstico fetch vs api)	1 (ruta relativa)
172	RoleSwitcher: error 400 por esquema Pydantic vs dict	Alto (modelado de entrada)	1 (validación FastAPI)
173	Módulo de Auditoría completo (backend: modelos + service + router)	Total (arquitectura en capas)	0
174	Módulo de Auditoría completo (frontend: página + modal detalle)	Total (UI con filtros + JSON)	0
175	AdminPanel: conectar botón "Ver toda la actividad"	Bajo (Link + ruta)	0
176	ExcelViewer: no se renderiza (UniversalViewer no enruta "excel")	Alto (diagnóstico switch)	1 (normalización de extensión)
177	Error de build: const no se puede reasignar	Bajo (let vs const)	1 (error de compilación)
178	InvestigadorPropuestas: integrar endpoint /archivos con parser	Alto (unificación de flujos)	1 (fetch manual vs service)
179	propuesta_import.py: adoptar lógica completa de archivos.py	Total (refactorización)	0
180	Error StringDataRightTruncation: VARCHAR(4000) muy pequeño	Alto (migración SQL TEXT)	1 (límite de caracteres)
181	Error prepared statement PgBouncer Supabase	Alto (connect_args)	1 (prepare_threshold=None)
182	UniqueViolation en integrantes (INSERT duplicado)	Alto (UPSERT real)	1 (restricción UNIQUE)
183	InvalidRequestError tras rollback (objeto no persistente)	Alto (separación de transacciones)	1 (commit antes de refresh)
184	UPSERT completo para todas las tablas del Form-04	Total (refactorización masiva)	1 (DELETE ciego reemplazado)

Estadísticas adicionales:

* Errores corregidos:  11
* Alucinaciones detectadas:  2  (ruta relativa en Vercel, dict vs Pydantic en FastAPI)
* Archivos creados/modificados:  15+
* Tecnologías: prepare_threshold=None, UPSERT, TEXT vs VARCHAR, SheetJS, SQLAlchemy flush vs commit

3. Detalle por Etapa

ETAPA 170: AsignacionGestoras - Reemplazo de Emojis por Iconos SVG

Contexto

"Puedes quitar los emojis y remplazarlos por icons para limpiar la ventana" El componente AsignacionGestoras.jsx usaba emojis (✓, ✕, ⚠️) en el toast y los avisos, lo cual se veía poco profesional e inconsistente con el resto de la aplicación que ya usaba SVG.

Qué se hizo con IA

* Toast de éxito/error : Reemplazo de ✓ y ✕ por SVG de check y equis (polyline points="20 6 9 17 4 12" y line x1="18" y1="6" x2="6" y2="18")
* Aviso de selección : Reemplazo de ⚠️ por SVG de triángulo de alerta con marginRight: '6px' y verticalAlign: 'middle'
* Atributos de accesibilidad : Todos los SVGs incluyen aria-hidden="true" para que los lectores de pantalla los ignoren

Lección

La consistencia visual es importante. Si el resto de la aplicación usa SVG, los nuevos componentes deben seguir el mismo patrón. Los emojis se renderizan diferente en cada sistema operativo y no escalan bien.

ETAPA 171: RoleSwitcher - Error 405 por Ruta Relativa en Vercel

Contexto

POST https://sgpi-fondos-vie-reparaciones-psi.vercel.app/api/admin/impersonate 405 (Method Not Allowed)



Diagnóstico

El componente RoleSwitcher.jsx usaba fetch('/api/admin/impersonate', ...) con una  ruta relativa . Como el frontend está en Vercel, el navegador interpreta esa ruta como https://sgpi-fondos-vie-reparaciones-psi.vercel.app/api/admin/impersonate, intentando llamar al propio frontend en lugar del backend en Render. Vercel no tiene esa ruta, responde 405, y response.json() falla con "Unexpected end of JSON input".

Qué se hizo con IA

* Importar cliente api (Axios) : import api from '../../services/api'
* Reemplazar fetch manual : const response = await api.post('/api/admin/impersonate', { rol_nombre: rol.id })
* Axios ya tiene la baseURL configurada  hacia Render y el interceptor que adjunta el token automáticamente
* Manejo seguro de errores : error.response?.data?.detail || error.message para evitar fallos al parsear JSON de respuestas vacías

Alucinación detectada

La IA había escrito fetch('/api/admin/impersonate') asumiendo que la ruta relativa funcionaría como en desarrollo local, sin considerar que en producción Vercel y Render son dominios diferentes.

Lección

En producción con dominios separados (Vercel frontend + Render backend),  nunca usar rutas relativas con fetch . Siempre usar el cliente Axios configurado con la baseURL del backend. Las rutas relativas solo funcionan en desarrollo local o cuando frontend y backend comparten dominio.

ETAPA 172: RoleSwitcher - Error 400 por Esquema Pydantic vs dict

Contexto

POST https://sgpi-fondos-vie-reparaciones.onrender.com/api/admin/impersonate 400 (Bad Request)



El error 400 significaba que la petición llegaba al backend pero este rechazaba los datos.

Diagnóstico

El endpoint recibía cuerpo: dict, pero FastAPI a veces tiene dificultades parseando un dict crudo cuando la petición viene de Axios. La mejor práctica es usar un modelo Pydantic.

Qué se hizo con IA

* Definir esquema Pydantic :

class ImpersonarRolRequest(BaseModel):
    rol_nombre: str



* Reemplazar dict por el modelo : cuerpo: ImpersonarRolRequest
* Acceso directo : cuerpo.rol_nombre en lugar de cuerpo.get("rol_nombre")
* Log de depuración en frontend : console.error("❌ Error detallado:", error.response?.data) para ver la respuesta exacta del backend

Lección

FastAPI valida automáticamente los modelos Pydantic y genera mensajes de error claros. Usar dict crudo evita esta validación y puede causar errores 400 ambiguos. Siempre definir esquemas Pydantic para los cuerpos de petición, incluso para endpoints simples.

ETAPA 173: Módulo de Auditoría Completo (Backend)

Contexto

"Haz un mecanismo de consulta de la actividad del sistema siguiendo la arquitectura del resto del sistema" El sistema ya registraba logs en la tabla Logs (con tipoEventoId, severidadId, usuarioId, datosAnteriores, datosNuevos en JSONB), pero no había forma de consultarlos desde la interfaz.

Qué se hizo con IA

Se creó un módulo completo siguiendo la arquitectura en capas del sistema: 1. Modelos SQLAlchemy (src/models/auditoria.py) :

* TipoEvento, Severidad, Objeto, Source, Log
* Uso de JSONB nativo de PostgreSQL para datosAnteriores y datosNuevos
* Relaciones con joinedload para evitar problema N+1 2. Esquemas Pydantic (src/api/schemas/admin/auditoria.py) :
* LogResponse con campos aplanados (nombreUsuario, nombreEvento, nombreSeveridad en lugar de solo IDs) 3. Servicio (src/services/admin/auditoria_service.py) :
* listar_actividad_sistema() con filtros dinámicos: fecha inicio/fin, usuario, tipo evento, severidad, búsqueda textual
* joinedload de todas las relaciones para obtener nombres en una sola consulta SQL
* Paginación con metadatos (total, pagina, tamanoPagina, totalPaginas)
* Mapeo manual para aplanar la respuesta 4. Router (src/api/routers/admin/auditoria.py) :
* GET /actividad protegido por requerir_rol(["SuperAdministrador", "Administrador"])
* Parámetros de query para todos los filtros
* Validación con LogResponse de Pydantic

Lección

Para módulos de consulta complejos con múltiples relaciones, usar joinedload desde el inicio evita el problema N+1 (una consulta por cada log para obtener el nombre del usuario). El mapeo manual para aplanar la respuesta es más eficiente que hacer que Pydantic resuelva relaciones anidadas.

ETAPA 174: Módulo de Auditoría Completo (Frontend)

Contexto

"Ahora el frontend"

Qué se hizo con IA

1. Servicio API (adminService.js) :

* listarActividad(params) y obtenerDetalleLog(logId) 2. Página principal (Auditoria.jsx) :
* Filtros: búsqueda textual, rango de fechas, severidad, ID de usuario
* Tabla con columnas: Fecha, Usuario, Evento, Severidad (con badges de color), Descripción, Referencia
* Paginación con indicador "Mostrando X-Y de Z registros"
* Botón "Limpiar filtros"
* Breadcrumbs y accesibilidad (ARIA labels, role="status", aria-live) 3. Modal de detalle (LogDetalleModal.jsx) :
* Pestañas: "Información General" y "Datos Cambiados"
* Vista de JSON formateado con JSON.stringify(datos, null, 2) en <pre>
* Iconos SVG para "Datos Anteriores" (flecha de retroceso) y "Datos Nuevos" (flecha de avance) 4. CSS completo (auditoria.css) :
* Estilos para tabla, filtros, badges de severidad, modal, tabs
* Parche de alto contraste WCAG AAA completo : fondo negro, texto blanco/amarillo, bordes gruesos

Lección

Un módulo de auditoría completo requiere pensar en tres niveles: (1) la consulta eficiente con filtros, (2) la visualización tabular con badges de severidad, y (3) el detalle expandible con JSON formateado para inspección forense de cambios.

ETAPA 175: AdminPanel - Conectar Botón "Ver toda la actividad"

Contexto

"Conecta el boton ver toda la actividad a la nueva page"

Qué se hizo con IA

* Actualizar Link en AdminPanel.jsx : to="/dashboard/admin/auditoria"
* Registrar ruta en App.jsx : <Route path="/dashboard/admin/auditoria" element={<Auditoria />} />

Lección

Cuando se crea una nueva página, hay que recordar dos pasos: (1) actualizar los enlaces que apuntan a ella, y (2) registrar la ruta en el enrutador. Olvidar cualquiera de los dos causa un 404.

ETAPA 176: ExcelViewer - No Se Renderiza (UniversalViewer No Enruta "excel")

Contexto

"Puedes ver porque no sirve el excelviewer" El visor mostraba "Vista previa no disponible para .excel" en lugar de renderizar la hoja de cálculo.

Diagnóstico

El ExcelViewer.jsx estaba perfectamente bien. El problema estaba en el componente padre UniversalViewer.jsx:

const extension = tipoArchivo || (url ? url.split('.').pop()... : '');
// extension = "excel" (porque tipoArchivo = "excel")

if (['xls', 'xlsx', 'csv'].includes(extension)) return <ExcelViewer url={url} />;
// "excel" NO está en ['xls', 'xlsx', 'csv'] → cae al fallback



El sistema mapeaba xlsx → "excel" como etiqueta, pero luego el switch no reconocía "excel" como extensión válida.

Qué se hizo con IA

* Normalización de extensión :

if (extension === 'excel') {
    extension = 'xlsx';
}



* Red de seguridad : Agregar 'excel' al array includes por si acaso
* Soporte para webp : Agregar a la lista de imágenes

Lección

Cuando un componente hijo parece no funcionar, primero verificar si el componente padre lo está renderizando. El síntoma "Vista previa no disponible para .excel" revelaba que el ExcelViewer nunca se montaba. Buscar la cadena exacta del mensaje de error en el código fuente identifica rápidamente el componente culpable.

ETAPA 177: Error de Build - const No Se Puede Reasignar

Contexto

`extension` is declared here as const
`extension` is re-assigned here
Error: [BUILD_UTILS_SPAWN_1] Command "npm run build" exited with 1



Diagnóstico

La IA escribió const extension = ... y luego intentó extension = "xlsx". JavaScript no permite reasignar const.

Qué se hizo con IA

* Cambiar const por let:

let extension = tipoArchivo || (url ? url.split('.').pop()... : '');



Lección

Error clásico de copiar y pegar sin revisar la mutabilidad. Si una variable necesita ser reasignada (como en normalizaciones), usar let. Si no, usar const. Los linters modernos y los bundlers (Vite/Rollup) atrapan este error en tiempo de compilación.

ETAPA 178: InvestigadorPropuestas - Integrar Endpoint /archivos con Parser

Contexto

"De hecho aqui es donde se deberia llamar el nuevo endpoint" El componente InvestigadorPropuestas.jsx tenía un handleSubirDocumentoFormulario que usaba fetch manual con una ruta hardcodeada (/importar-form04), creando duplicidad con el endpoint unificado /archivos.

Qué se hizo con IA

* Unificación : Reemplazar el fetch manual por propuestaService.subirDocumentoFormulario(propuestaId, tipoDocumentoId, file)
* Manejo de respuesta enriquecida : Leer response.form04_parseado y response.form04_errores
* Mensajes diferenciados :
  * Si form04_parseado === true: "✅ ¡Éxito! Datos extraídos y persistidos en todas las tablas"
  * Si hay errores: "⚠️ El archivo se guardó, pero hubo errores al extraer algunos datos"
  * Para otros documentos: "✅ ¡Archivo guardado exitosamente!"
* Recarga automática : cargarPropuestas() al final para reflejar los cambios en la UI

Lección

Cuando un endpoint unificado reemplaza a varios endpoints especializados, eliminar el código legacy que apuntaba a las rutas viejas. Mantener ambos flujos crea confusión y bugs difíciles de rastrear.

ETAPA 179: propuesta_import.py - Adoptar Lógica Completa de archivos.py

Contexto

"Puedes hacer que el propuesta import ahora siga la logica de este otro archivo" El endpoint /importar-form04 era una versión simplificada que solo actualizaba 3 tablas (Propuestas, PropuestaContenido, PropuestaDeclaraciones). El usuario quería que adoptara la misma lógica robusta de archivos.py (subida a S3 + registro en PropuestaDocumentos + persistencia en 14+ tablas).

Qué se hizo con IA

* Refactorización completa : Copiar toda la lógica de archivos.py (helpers de lookup, función _persistir_datos_form04, manejo de transacciones)
* Autocontenido : El archivo es independiente, sin dependencias circulares con archivos.py
* Misma firma de respuesta : form04_parseado, form04_errores, datos_extraidos.secciones_completadas
* Misma robustez : Si el parser falla, el archivo se guarda en S3 y PropuestaDocumentos de todos modos

Lección

Cuando dos endpoints hacen esencialmente lo mismo (subir + parsear), deben compartir la misma lógica. Si no se puede refactorizar a un módulo compartido, al menos deben tener el mismo nivel de robustez y la misma firma de respuesta.

ETAPA 180: Error StringDataRightTruncation - VARCHAR(4000) Muy Pequeño

Contexto

(psycopg.errors.StringDataRightTruncation) value too long for type character varying(4000)



El parser extrajo textos muy largos del Word (estado del arte: 7,600 caracteres, metodología: 4,300 caracteres), pero las columnas en propuestacontenido estaban definidas como VARCHAR(4000).

Qué se hizo con IA

* Migración SQL : Cambiar VARCHAR(4000) a TEXT en todas las columnas de texto largo:

ALTER TABLE propuestacontenido 
    ALTER COLUMN resumen TYPE TEXT,
    ALTER COLUMN estadoarte TYPE TEXT,
    -- ... (10 columnas total)



* Discusión TEXT vs VARCHAR grande : El usuario sugirió VARCHAR(10000) para no desperdiciar espacio. La IA aclaró que en PostgreSQL, TEXT y VARCHAR(n) ocupan exactamente lo mismo internamente; VARCHAR(n) es ligeramente más lento porque valida la longitud en cada inserción.
* Actualizar modelo SQLAlchemy : Cambiar String(4000) a Text en propuesta_contenido.py

Lección

PostgreSQL almacena TEXT y VARCHAR(n) de la misma manera internamente (solo ocupan el espacio real de los caracteres). TEXT es la práctica estándar para campos de texto largo sin límite arbitrario. Los límites VARCHAR(4000) son herencia de otros motores de BD y no tienen ventaja en PostgreSQL.

ETAPA 181: Error Prepared Statement PgBouncer Supabase

Contexto

sqlalchemy.exc.ProgrammingError: (psycopg.errors.InvalidSqlStatementName) prepared statement "_pg3_6" does not exist



Diagnóstico

Supabase utiliza  PgBouncer  (un agrupador de conexiones) en modo transacción. PgBouncer no maneja bien las "Prepared Statements" que psycopg3 intenta usar automáticamente. Cuando la conexión se recicla en el pool, la sentencia preparada se pierde en el servidor, pero SQLAlchemy sigue intentando usarla.

Qué se hizo con IA

* Desactivar prepared statements  en database.py:

engine = create_engine(
    settings.DATABASE_URL,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20,
    connect_args={"prepare_threshold": None}  # ← ESTA LÍNEA
)



* prepare_threshold = None le dice a psycopg3 que nunca use sentencias preparadas
* La pérdida de rendimiento es imperceptible porque PgBouncer ya optimiza las conexiones

Lección

Cuando se usa Supabase (o cualquier servicio con PgBouncer),  siempre  agregar connect_args={"prepare_threshold": None} al create_engine. Este error es intermitente y difícil de diagnosticar porque solo aparece cuando las conexiones se reciclan, no en cada petición.

ETAPA 182: UniqueViolation en Integrantes (INSERT Duplicado)

Contexto

(psycopg.errors.UniqueViolation) duplicate key value violates unique constraint "uq_integrante_propuesta"
DETAIL:  Key (propuestaid, usuarioid)=(38, 33) already exists.



Diagnóstico

El parser extraía investigadores con múltiples tipos de hora (ej. "4 VIE-Centro / 4 REC"). El código hacía un INSERT por cada tipo de hora, pero la restricción UNIQUE (propuestaId, usuarioId) solo permite una fila por usuario por propuesta. Además, cuando una propuesta ya tenía integrantes (creados al momento de crear la propuesta), el DELETE ciego seguido de INSERT fallaba si el parser extraía al mismo usuario que ya existía.

Qué se hizo con IA

* UPSERT real en IntegrantesEquipoPropuesta :

integrante = sesion.query(IntegrantesEquipoPropuesta).filter(
    IntegrantesEquipoPropuesta.propuestaId == propuesta_id,
    IntegrantesEquipoPropuesta.usuarioId == usuario.usuarioId
).first()

if integrante:
    # ACTUALIZAR
    integrante.tipoHoraId = tipo_hora_principal
    integrante.horasSemanales = total_horas
    # ...
else:
    # INSERTAR
    sesion.add(IntegrantesEquipoPropuesta(...))



* Sumar horas de múltiples tipos : Si el Word dice "4 VIE-Centro / 4 REC", se suman a 8 horas totales con el primer tipo de hora como principal
* No borrar IntegrantesEquipoPropuesta en la limpieza inicial : Permitir que el UPSERT maneje la actualización

Lección

El patrón DELETE-then-INSERT es peligroso cuando hay restricciones UNIQUE compuestas. El UPSERT (buscar si existe → actualizar, si no → insertar) es más seguro y respeta los datos existentes. Esto es especialmente importante cuando la propuesta ya tiene datos creados en pasos anteriores.

ETAPA 183: InvalidRequestError Tras Rollback (Objeto No Persistente)

Contexto

sqlalchemy.exc.InvalidRequestError: Instance '<PropuestaDocumentos at 0x...>' is not persistent within this Session



Diagnóstico

Cuando el parser fallaba (ej. UniqueViolation), el código hacía sesion.rollback(), lo que eliminaba el registro del documento de la sesión. Luego intentaba sesion.refresh(documento_a_retornar) sobre un objeto que ya no existía en la transacción.

Qué se hizo con IA

* Separar transacciones : Guardar el documento PRIMERO, hacer commit y refresh, y DESPUÉS intentar el parseo:

# 1. Guardar documento
sesion.add(documento_a_retornar)
sesion.commit()      # ← Commit del documento
sesion.refresh(documento_a_retornar)  # ← Refresh seguro

# 2. Intentar parseo (transacción separada)
try:
    _persistir_datos_form04(...)
    sesion.commit()
    parseo_ok = True
except Exception as e:
    sesion.rollback()
    parseo_errores.append(str(e))
    # El documento YA está guardado, no se pierde



Lección

Cuando una operación tiene dos partes (guardar archivo + parsear), y la segunda puede fallar, hacer commit de la primera parte antes de intentar la segunda. Si la segunda falla y hace rollback, la primera ya está persistida y segura. Nunca hacer refresh sobre un objeto que pudo haber sido eliminado por un rollback.

ETAPA 184: UPSERT Completo para Todas las Tablas del Form-04

Contexto

"Arregla este endpoint por dios con logica de upsert para todo" El usuario, frustrado por la cadena de errores, exigió que TODAS las tablas usaran lógica UPSERT, no solo Integrantes.

Qué se hizo con IA

* Limpieza selectiva : Solo borrar tablas 1:N sin restricción UNIQUE que cause conflicto (ObjetivosEspecificos, ColaboradoresExternos, PresupuestoPropuesta, etc.)
* NO borrar IntegrantesEquipoPropuesta : Usar UPSERT (buscar-actualizar-insertar)
* UPSERT en todas las tablas 1:1 : PropuestaContenido, PropuestaDeclaraciones (buscar si existe → actualizar, si no → crear)
* Transacción del documento separada del parseo : Commit del documento antes de intentar el parseo
* Recuperación automática : Si el parseo falla, el documento ya está guardado

Lección

El patrón UPSERT es el estándar de oro para importación de datos desde archivos externos. DELETE-then-INSERT es frágil porque: (1) viola restricciones UNIQUE si hay datos preexistentes, (2) pierde datos si el INSERT falla después del DELETE, y (3) no respeta las auditorías existentes. UPSERT es seguro, idempotente y respeta los datos preexistentes.

4. Estadísticas Finales de la Parte 17

Interacciones con IA

* Total de mensajes del usuario documentados:  ~40
* Prompts significativos:  ~30
* Respuestas extensas de la IA:  ~35

Errores corregidos

* Ruta relativa en Vercel:  1  (fetch vs api)
* dict vs Pydantic en FastAPI:  1  (400 Bad Request)
* UniversalViewer no enruta "excel":  1  (normalización de extensión)
* const reasignado:  1  (error de build)
* Fetch manual duplicado:  1  (unificación con service)
* VARCHAR(4000) muy pequeño:  1  (migración a TEXT)
* Prepared statement PgBouncer:  1  (prepare_threshold=None)
* UniqueViolation en integrantes:  1  (UPSERT)
* InvalidRequestError tras rollback:  1  (separación de transacciones)
* DELETE ciego reemplazado:  1  (UPSERT completo)
* Emojis inconsistentes:  0  (mejora visual)
* Total: 11 errores corregidos

Alucinaciones detectadas

* Ruta relativa en Vercel:  1  (IA asumió que funcionaría como en local)
* dict vs Pydantic:  1  (IA no consideró que FastAPI valida mejor con modelos)
* Total: 2 alucinaciones

Archivos afectados

* Backend :
  * src/models/auditoria.py (nuevo, modelos de logs)
  * src/api/schemas/admin/auditoria.py (nuevo, esquemas Pydantic)
  * src/services/admin/auditoria_service.py (nuevo, servicio de consulta)
  * src/api/routers/admin/auditoria.py (nuevo, router REST)
  * src/api/routers/admin/usuarios.py (esquema Pydantic para impersonate)
  * src/api/routers/archivos.py (UPSERT + separación de transacciones)
  * src/api/routers/propuesta_import.py (refactorización completa con UPSERT)
  * src/database.py (prepare_threshold=None)
  * src/models/propuesta_contenido.py (String → Text)
* Frontend :
  * src/pages/Auditoria.jsx (nuevo, página de auditoría)
  * src/components/LogDetalleModal.jsx (nuevo, modal de detalle)
  * src/styles/auditoria.css (nuevo, estilos + alto contraste)
  * src/components/RoleSwitcher.jsx (fetch → api, esquema Pydantic)
  * src/components/UniversalViewer.jsx (normalización "excel" → "xlsx")
  * src/components/ExcelViewer.jsx (mejorado con estilos y multi-hoja)
  * src/pages/InvestigadorPropuestas.jsx (unificación de handler)
  * src/pages/AsignacionGestoras.jsx (emojis → SVG)
  * src/pages/AdminPanel.jsx (enlace a auditoría)
* Base de datos :
  * Script SQL: ALTER TABLE propuestacontenido ALTER COLUMN ... TYPE TEXT
* Total: 18+ archivos

Patrones arquitectónicos consolidados

1. UPSERT sobre DELETE-INSERT : Buscar si existe → actualizar, si no → insertar
2. Separación de transacciones : Commit del documento antes del parseo
3. prepare_threshold=None para PgBouncer : Desactivar prepared statements en Supabase
4. TEXT sobre VARCHAR(n) en PostgreSQL : Sin límite, mismo rendimiento
5. Cliente Axios sobre fetch manual : baseURL configurada, interceptor de token
6. Esquemas Pydantic sobre dict crudo : Validación automática en FastAPI
7. Normalización de extensiones : "excel" → "xlsx" para routing de viewers

5. Lecciones Aprendidas

5.1 Sobre despliegue en la nube (Vercel + Render + Supabase)

1. Nunca usar rutas relativas con fetch : Cuando frontend y backend están en dominios distintos, las rutas relativas apuntan al frontend, no al backend. Usar el cliente Axios configurado con la baseURL.
2. PgBouncer requiere prepare_threshold=None : Supabase usa PgBouncer en modo transacción, que no maneja prepared statements. Sin este ajuste, aparecen errores intermitentes prepared statement does not exist.
3. CORS es obligatorio : Ya cubierto en Parte 15, pero se confirma que sin el middleware, nada funciona entre Vercel y Render.

5.2 Sobre PostgreSQL y tipos de datos

1. TEXT no desperdicia espacio : En PostgreSQL, TEXT y VARCHAR(n) ocupan exactamente lo mismo internamente. TEXT es la práctica estándar para campos de texto largo.
2. VARCHAR(4000) es un límite arbitrario : Los documentos académicos (estado del arte, metodología) pueden superar fácilmente los 7,000 caracteres. Usar TEXT elimina el problema de raíz.
3. Restricciones UNIQUE compuestas : UNIQUE (propuestaId, usuarioId) significa que no puede haber dos filas con el mismo usuario en la misma propuesta. El patrón DELETE-INSERT viola esto si el parser extrae al mismo usuario múltiples veces.

5.3 Sobre SQLAlchemy y transacciones

1. rollback elimina objetos de la sesión : Después de un rollback, los objetos que estaban en la sesión se vuelven "no persistentes". Hacer refresh sobre ellos lanza InvalidRequestError.
2. Separar transacciones críticas : Si una operación tiene dos partes (guardar archivo + parsear) y la segunda puede fallar, hacer commit de la primera antes de intentar la segunda.
3. flush vs commit : flush envía los cambios a la BD sin confirmar la transacción (permite obtener IDs generados). commit confirma la transacción. Usar flush cuando se necesitan IDs pero no se quiere confirmar todavía.

5.4 Sobre FastAPI y validación

1. Esquemas Pydantic sobre dict crudo : FastAPI valida automáticamente los modelos Pydantic y genera mensajes de error claros. Usar dict evita esta validación y puede causar errores 400 ambiguos.
2. Los errores 400 suelen ser de validación : Si FastAPI devuelve 400, revisar el esquema de entrada. Los errores 422 son de validación de campos (faltantes o mal tipados).
3. Los errores 405 en GET suelen ser de routing : Trailing slash, prefix duplicado, o ruta relativa en Vercel.

5.5 Sobre viewers de documentos

1. Normalización de extensiones : Los sistemas pueden mapear extensiones a etiquetas ("xlsx" → "excel"), pero el routing de viewers debe reconocer ambas. Normalizar siempre a la extensión real antes del switch.
2. let vs const : Si una variable necesita ser reasignada (como en normalizaciones), usar let. Los bundlers modernos atrapan este error en compilación.
3. SheetJS para Excel en el navegador : XLSX.read(arrayBuffer, { type: 'array' }) + XLSX.utils.sheet_to_html() genera una tabla HTML que se puede inyectar con dangerouslySetInnerHTML. Agregar estilos CSS para bordes y cabeceras.

5.6 Sobre módulos de auditoría

1. joinedload desde el inicio : Para consultas con múltiples relaciones (log → usuario, evento, severidad, source, objeto), usar joinedload para evitar el problema N+1.
2. JSONB para datos de cambios : datosAnteriores y datosNuevos en formato JSONB permiten consultas avanzadas y almacenamiento flexible de cualquier estructura.
3. Modal con tabs para detalle : La información general (fecha, usuario, evento) y los datos cambiados (JSON) tienen audiencias diferentes. Separarlos en tabs mejora la UX.

5.7 Sobre resiliencia del parser

1. El parser puede fallar por muchas razones : Límites de VARCHAR, restricciones UNIQUE, conexiones recicladas, datos inesperados. El sistema debe degradar elegantemente.
2. Guardar el archivo aunque el parseo falle : Si el parser falla, el archivo ya está en S3 y en PropuestaDocumentos. El usuario puede completar los datos manualmente.
3. Mensajes de error específicos : Devolver form04_errores: [...] con los errores específicos permite al frontend mostrar mensajes útiles al usuario en lugar de un genérico "Error".

6. Conclusión

Esta decimoséptima parte documenta la fase de  pulado final y blindaje del parser , donde se completaron tres módulos nuevos (Auditoría, RoleSwitcher, ExcelViewer) y se resolvió una cadena de errores de base de datos que hacían que el parser fallara en producción.

Fortalezas demostradas por la IA

1. Arquitectura en capas completa : El módulo de Auditoría se construyó siguiendo exactamente la misma arquitectura (Modelos → Esquemas → Servicio → Router → Frontend) que el resto del sistema.
2. Diagnóstico de errores encadenados : Identificación de que StringDataRightTruncation → prepared statement error → UniqueViolation → InvalidRequestError eran errores encadenados donde cada fix revelaba el siguiente.
3. Refactorización a UPSERT : Transformación del patrón frágil DELETE-INSERT a UPSERT robusto que respeta datos preexistentes y restricciones UNIQUE.
4. Módulo de Auditoría completo en una sola iteración : Backend (4 archivos) + Frontend (3 archivos) + CSS con alto contraste, todo funcionando correctamente sin necesidad de iteraciones.

Debilidades detectadas

1. Ruta relativa en Vercel : La IA escribió fetch('/api/...') asumiendo que funcionaría como en local, sin considerar dominios separados.
2. dict vs Pydantic : La IA usó dict crudo en lugar de un modelo Pydantic, causando error 400 ambiguo.
3. const reasignado : Error clásico de copiar y pegar sin revisar la mutabilidad de las variables.
4. No anticipar límites de VARCHAR : La IA no consideró que los textos académicos pueden superar los 4,000 caracteres hasta que el error apareció en producción.
5. No anticipar PgBouncer : La IA no mencionó la necesidad de prepare_threshold=None hasta que el error de prepared statements apareció.

Estado del proyecto tras esta parte

* ✅ AsignacionGestoras con iconos SVG (sin emojis)
* ✅ RoleSwitcher funcional (api Axios + esquema Pydantic)
* ✅ Módulo de Auditoría completo (backend + frontend + alto contraste)
* ✅ AdminPanel con enlace a Auditoría
* ✅ ExcelViewer renderizando correctamente (normalización de extensión)
* ✅ InvestigadorPropuestas con endpoint unificado /archivos
* ✅ propuesta_import.py con lógica completa de archivos.py
* ✅ Migración SQL: VARCHAR(4000) → TEXT en propuestacontenido
* ✅ prepare_threshold=None para PgBouncer de Supabase
* ✅ UPSERT real en IntegrantesEquipoPropuesta
* ✅ Separación de transacciones (commit documento antes de parseo)
* ✅ UPSERT completo para todas las tablas del Form-04
* ⏳ Pendiente: Validar el parser corregido con archivos reales de prueba

Cobertura de features

* ✅  Auditoría/Logs : Consulta con filtros, paginación, modal de detalle con JSON
* ✅  RoleSwitcher : Suplantación de roles con token temporal
* ✅  ExcelViewer : Vista previa de hojas de cálculo con estilos y multi-hoja
* ✅  Parser Form-04 robusto : UPSERT + manejo de errores + separación de transacciones
* ✅  Compatibilidad Supabase : prepare_threshold=None para PgBouncer
* ✅  Campos de texto largo : TEXT sin límite arbitrario
* ⏳  Validación final : Pendiente probar con archivos reales completos

Documento generado:  Diciembre 2026  Versión:  17.0 (Sistema de Auditoría, RoleSwitcher, ExcelViewer y Robustez del Parser Form-04)  Complementa:

* Partes 1-16 (Documentación anterior)

Capítulo 5: Sanitización S3, Login, Bug de Borrado, ORION AI, Accessibility y Cierre

1. Introducción

Esta parte documenta la fase de  estabilización, cierre y preparación de entregas  del sistema. El chat arranca donde terminó la Parte 17: apenas se aplicó la lógica de UPSERT y el versionado de archivos en S3, apareció el primer efecto colateral (Supabase Storage rechazando nombres de archivo con acentos y espacios), y desde ahí el trabajo se ramificó en cuatro frentes grandes. El primero fue la  robustez del almacenamiento : sanitización de nombres para S3 con timestamp, y la explicación de por qué eso no rompe el UPSERT (las claves de negocio y el checksum siguen mandando). El segundo fue la  caza del bug más grave del proyecto : cada vez que el frontend abría el plan de riesgos se borraban registros de la base de datos, lo que exigió un diagnóstico en tres capas (un DELETE masivo indebido en el backend, un autoguardado prematuro sin hidratación, y un localStorage contaminado con prioridad sobre la BD). El tercero fue la  conectividad institucional y de IA : la integración con ORION del TEC (investigada con honestidad: ORION es un CRIS sin API pública, y la vía real es ORCID) y el análisis de documentos con Cloudflare Workers AI (Llama 3.1) sobre las rúbricas de cada modalidad. El cuarto fue el  pulido de cara al profesor : accesibilidad WCAG 2.2 en los módulos (donde la IA pasó de sobre-ingeniería a limpieza quirúrgica de aria-labels) y la construcción del informe de accesibilidad con resultado global (10/14 = 71.4%). El hilo conductor de esta parte es la  fuente de verdad : quién es el dueño de cada dato (la BD sobre el localStorage, el Form-04 sobre el Form-05, PropuestaDocumentos.rutaArchivo sobre los nombres asumidos, el texto visible sobre el aria-label). Casi todos los errores graves del chat surgieron de que alguna capa del sistema decidía por su cuenta qué dato era el vigente.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
185	S3: sanitización de nombres de archivo (acentos/espacios) + timestamp	Alto (función NFKD + diseño de rutas)	1 (rechazo de claves S3)
186	Login: reparación de login.css (4 problemas de UX)	Alto (posicionamiento y layout)	3 (iconos, botón, spinner)
187	Login: integrar inputs directamente en LoginForm.jsx	Alto (reescritura de componente)	1 (InputValidado incompatible)
188	Login: blindaje "-estricto" y el diagnóstico real (autofill de Chrome)	Alto (diagnóstico de navegador vs CSS)	1 (fondo azul de autofill)
189	Login: el hover "tapa" el icono (z-index + background-clip)	Medio (stacking context)	1 (icono en hover)
190	Login: la saga del spinner y el centrado del texto (:has())	Alto (flexbox vs absolute)	1 (texto descentrado)
191	Form-05/06: agregación de montos en memoria antes del UPSERT	Alto (refactorización)	1 (filas duplicadas del Excel)
192	Bug crítico: se borran datos de la BD al abrir el plan de riesgos	Total (diagnóstico de 2 bugs en capas)	2 (DELETE indebido + PUT vacío)
193	Form-05: FormularioPlanRiesgos.jsx blindado + causa raíz localStorage	Total (inversión de fuente de verdad)	1 (localStorage contaminado)
194	Error UndefinedColumn keywords → ALTER TABLE	Medio (modelo vs esquema real)	1 (columna inexistente)
195	Form-06: FormularioPresupuesto.jsx con el mismo blindaje	Alto (replicación de patrón)	1 (riesgo de borrado)
196	RubrosPropuesta: columnas codigo/categoria/esAsistencia + error 42P10	Alto (migración + normalización)	1 (ON CONFLICT sin UNIQUE)
197	ORION: investigación de rutas reales de integración (CRIS/ORCID)	Total (investigación + arquitectura)	0
198	Cloudflare AI: NoSuchKey por ruta hardcodeada del Form-04	Alto (leer ruta desde la BD)	1 (nombre de archivo asumido)
199	Análisis IA: error 404 (propuestaId/ruta/router)	Alto (diagnóstico de routing)	1 (404)
200	Accesibilidad: Convocatoria.jsx y AsignacionGestoras.jsx	Total (patrones WCAG)	0
201	Accesibilidad: Auditoria.jsx (botón Aplicar Filtros) + filtros con CSS Grid	Total (a11y + grid 12 columnas)	2 (recarga por tecla + layout)
202	Accesibilidad: BandejaDeCompletitud.jsx (de la sobre-ingeniería a la limpieza)	Total (regla de oro a11y)	3 (ruido del lector, foco, aria-haspopup)
203	Accesibilidad: PropuestasAsignadas.jsx	Alto (pulido final)	1 (emoji en la lupa)
204	Foto de perfil: diseño backend + migración + endpoint POST	Total (arquitectura completa)	0
205	Foto de perfil: frontend Perfil.jsx + puente S3 → <img>	Alto (preview + construcción de URL)	0
206	Foto de perfil: cadena de errores (is not a function, 404, router admin)	Alto (diagnóstico de despliegue)	3 (2 servicios + 404)
207	Foto de perfil: reutilizar las funciones existentes (s3_client) + GET	Alto (simplificación)	1 (tubería duplicada)
208	Informe de accesibilidad: hallazgos, resultado global y módulos	Total (generación de contenido)	0
209	Informe de accesibilidad: revisión de calidad antes de la entrega	Alto (autoevaluación honesta)	0

Estadísticas adicionales:

* Errores corregidos:  24
* Alucinaciones/desaciertos detectados:  5  (diagnóstico erróneo del autofill, malinterpretación de "volvió el viejo problema", endpoint en router duplicado, parche improvisado para la foto, sobre-ingeniería de accesibilidad)
* Archivos creados/modificados:  24+
* Tecnologías: unicodedata.normalize("NFKD"), :-webkit-autofill, :has(), WHERE NOT EXISTS, ORCID/OAI-PMH, Cloudflare Workers AI (@cf/meta/llama-3.1-8b-instruct), URL.createObjectURL, WCAG 2.2

3. Detalle por Etapa

ETAPA 185: S3 - Sanitización de Nombres de Archivo para Supabase Storage

Contexto

"Como podemos fixear este problema a la hora de cargar el resto de archivos excel" El archivo 5- Plan de Acción y Gestión del Riesgo Fondos VIE 2027.xlsx era rechazado por Supabase Storage (S3), que no admite claves con espacios, acentos/diacríticos (ó, ñ, í) ni caracteres como &, #, %.

Qué se hizo con IA

* Función _sanitizar_nombre_archivo  en archivos.py: normalización Unicode unicodedata.normalize("NFKD") para separar letra y acento, eliminación de diacríticos (categoría M), reemplazo de espacios/guiones por guiones bajos, limpieza de caracteres no permitidos, colapso de guiones bajos repetidos, límite de 200 caracteres preservando la extensión.
* Timestamp en la ruta S3 : propuestas/{id}/{timestamp}_{nombre_seguro} para evitar colisiones y caché del navegador.
* Nombre original en la BD : nombreArchivo conserva acentos y espacios (lo que ve el usuario), rutaArchivo guarda la clave sanitizada (lo que usa S3).
* Discusión de diseño  (dos preguntas del equipo):
  * "¿El timestamp no rompería con la lógica de upsert?"  → No: el UPSERT se basa en claves de negocio (propuestaId + usuarioId, doi, etc.) y el checksum detecta archivos idénticos sin generar timestamps innecesarios. Si el archivo es una versión corregida (checksum distinto), se le asigna la nueva ruta y el UPSERT actualiza los datos en lugar de duplicarlos.
  * "¿Siempre hay un solo registro de PropuestaDocumentos aunque tenga varias versiones?"  → Sí:  un registro activo en la BD  (la versión vigente, actualizada con UPDATE) y  varios archivos físicos en S3  (el historial de versiones, que además evita que un CDN sirva la versión vieja).

Lección

Separar el  nombre visible  (BD, con acentos, para el usuario) de la  clave de almacenamiento  (S3, sanitizada). El versionado físico vive en la nube con timestamp; la vigencia lógica vive en la tabla PropuestaDocumentos. El UPSERT y el checksum son agnósticos al nombre del archivo.

ETAPA 186: Login - Reparación de login.css (Diagnóstico de 4 Problemas)

Contexto

El equipo pegó el login.css completo: los iconos de los inputs se tapaban al escribir, el botón "Ingresar" movía el texto al hacer clic, el spinner empujaba el contenido y no existían reglas de alto contraste.

Qué se hizo con IA

* Iconos : .input-icon con top: 50%, transform: translateY(-50%) y z-index: 2 para centrarlos verticalmente y que el texto del input no los tape.
* Botón estable : display: inline-flex, align-items: center, gap: 8px, efecto :active con transform: translateY(1px) (presión sutil sin mover el layout).
* Spinner : min-width/min-height fijos y flex-shrink: 0 para que no empuje el texto al aparecer.
* Alto contraste : bloque completo de .high-contrast-mode (fondo negro, texto blanco/amarillo, bordes gruesos, focus amarillo).

Lección

En un input con icono absoluto, el centrado vertical requiere top: 50% + translateY(-50%) dentro de un wrapper con position: relative. Y todo elemento que aparece/desaparece dinámicamente (spinner) necesita espacio reservado o sale del flujo; si no, el layout "salta".

ETAPA 187: Login - Integrar Inputs Directamente en LoginForm.jsx

Contexto

Los cambios del CSS "no hacían nada" porque el componente InputValidado no generaba la estructura HTML (.input-wrapper, .input-icon) que el CSS esperaba.

Qué se hizo con IA

* Reescritura de LoginForm.jsx  con los inputs integrados directamente: estructura exacta que el CSS necesita, sin variables desconocidas.
* Iconos SVG inline : IconoCorreo (sobre), IconoCandado (candado), IconoError (círculo con exclamación) con strokeWidth consistentes.
* Accesibilidad : aria-invalid, aria-describedby hacia el mensaje de error, role="alert", autoComplete="email" y "current-password", htmlFor en labels.
* Botón con texto envuelto en <span> : spinner y texto como hermanos flex.

Lección

Cuando un componente intermedio (InputValidado) rompe el contrato HTML que el CSS asume, hay dos salidas: alinear el componente o eliminarlo del camino. Para pantallas críticas como el login, el control total del JSX es la opción más segura: cero variables ocultas.

ETAPA 188: Login - Blindaje "-estricto" y el Diagnóstico Real (Autofill de Chrome)

Contexto

"Siguen sin hacer nada ninguno de tus cambios"  /  "Sigue igual de jodido el login" Y luego, tras reenviar el CSS: "Que miercoles hiciste, asi no era"

Diagnóstico

La IA primero asumió un conflicto con estilos globales y InputValidado, y reescribió todo con clases -estricto y !important en las propiedades de layout. El usuario mostró una captura y el diagnóstico real apareció:  los iconos ya funcionaban, el botón ya no se movía y el layout estaba bien . El único problema era el  fondo azul claro de los inputs autocompletados : el autofill de Chrome (:-webkit-autofill) pinta un fondo #e8f0fe con un box-shadow inset que  ignora cualquier background: white !important .

Qué se hizo con IA

* Truco quirúrgico para el autofill  (única cosa que Chrome respeta):

.form-input:-webkit-autofill {
  -webkit-box-shadow: 0 0 0 1000px #ffffff inset !important;
  -webkit-text-fill-color: #1a202c !important;
  caret-color: #1a202c !important;
  transition: background-color 5000s ease-in-out 0s !important;
}



* Alto contraste : variante con box-shadow negro y texto blanco/amarillo.
* Volver al CSS original  (sin clases -estricto): solo agregar el bloque de autofill al final.

Alucinación detectada

La IA peleó dos rondas contra el CSS (incluido un blindaje masivo con !important que ensuciaba el código) cuando el enemigo era el  navegador . Sin la captura del usuario, el diagnóstico correcto no aparecía.

Lección

:-webkit-autofill no se arregla con background: solo con el box-shadow inset gigante y la transition de 5000s. Y cuando "los cambios no hacen nada", antes de blindar CSS conviene pedir una captura o inspeccionar el elemento real: el síntoma puede estar en otra capa (navegador, caché — recargar con Ctrl+Shift+R).

ETAPA 189: Login - El Hover "Tapa" el Icono (z-index + background-clip)

Contexto

"Siempre igual el hover borra el icono"

Diagnóstico

El hover no "borra" el icono: lo  tapa . El box-shadow inset que Chrome aplica al input en hover/focus/autofill se pinta por encima del icono porque compiten en el mismo stacking context.

Qué se hizo con IA

* El icono siempre encima : z-index: 100, background: transparent, opacity: 1, visibility: visible en .input-wrapper .input-icon.
* El input no puede taparlo : background-clip: padding-box (el fondo y su sombra inset se recortan al área del padding) y z-index: 1.
* Hover que no cambia el fondo : solo el borde (border-color), manteniendo background-color: #ffffff.
* Verificación de estructura DOM : el icono debe ser  hermano  del input dentro del wrapper, no hijo; si InputValidado lo anida dentro de un envoltorio roto, ningún CSS lo arregla.
* Alto contraste : icono amarillo (#FFFF00) con z-index: 100.

Lección

En inputs con icono posicionado absolutamente, la jerarquía de pintado decide todo: icono con z-index mayor + background-clip: padding-box en el input es la pareja que garantiza que ninguna sombra del navegador tape el icono en ningún estado (hover, focus, autofill).

ETAPA 190: Login - La Saga del Spinner y el Centrado del Texto (:has())

Contexto

"Bien arreglaste el icono, te falta el spinner abajo que sigue moviendo el texto a la derecha"   "Hmmm creo que esta descolocado"  ·  "Hablaba del texto, que no ves que esta hacia la derecha"  ·  "Se solapan"  ·  "Hablo del ingresar descentrado"

Diagnóstico (evolución en 5 iteraciones)

1. Intento 1 — .spinner-slot con ancho reservado : el spinner aparece dentro de un slot de 18px que siempre existe → el texto deja de moverse… pero queda  permanentemente corrido a la derecha  cuando no hay spinner.
2. Intento 2 — Re-balance del diseño : al ver "descolocado", la IA reescribió el CSS completo con proporciones más compactas (logo 200→160px, título 34px/900→28px/700, inputs 46→42px, botón 48→44px, labels 14→13px) — mejora real de diseño, pero no el problema del texto.
3. Intento 3 — Spinner con position: absolute : sale del flujo del flexbox y flota sobre el botón; el texto se compensa con margin-left vía :has(.spinner) →  se solapan .
4. Intento 4 — Vuelta al flexbox con .spinner-container : espacio reservado, sin solapamiento →  vuelve el texto descentrado  (el espacio fantasma a la izquierda).
5. Solución final — Absoluto + compensación calculada : spinner con position: absolute, left: calc(50% - 60px), transform: translateY(-50%), y el texto desplazado con margin-left: 28px solo cuando el spinner existe (:has(.spinner)), con transition para que el movimiento sea suave.

.btn-primary { display: flex; justify-content: center; position: relative; }
.spinner { position: absolute; left: calc(50% - 60px); top: 50%; transform: translateY(-50%); }
.btn-primary:has(.spinner) .btn-text { margin-left: 28px; }



Lección

Un elemento condicional (spinner) y un texto centrado conviven de dos maneras:  slot siempre reservado  (el texto nunca se mueve, pero está levemente descentrado siempre) o  posición absoluta + compensación selectiva  con :has() (texto perfectamente centrado en reposo). El selector :has() (Chrome 105+, Firefox 121+, Safari 15.4+) permite estilar el contenedor según la existencia de un hijo. Elegir conscientemente cuál de los dos compromisos se acepta.

ETAPA 191: Form-05/06 - Agregación de Montos en Memoria antes del UPSERT

Contexto

"Y volvio el viejo problema" La IA lo interpretó como el retorno del UniqueViolation de la Parte 17. En realidad el usuario seguía hablando del botón del login (aclarado en la etapa siguiente), pero el trabajo producido aquí fue real y necesario.

Diagnóstico

El Excel del presupuesto (Form-06) trae  múltiples filas para la misma categoría  (tres filas "General" para 2027). El código guardaba fila por fila; como SQLAlchemy no "ve" los registros recién agregados hasta el commit, intentaba insertar los tres y rompía o sobrescribía montos en lugar de sumarlos.

Qué se hizo con IA

* Agregación previa en un diccionario totales : sumar todos los montos por (anio, rubroId) en memoria de Python  antes de tocar la BD ; tres filas "General" de ₡1.5M se convierten en un solo registro de ₡4.5M.
* Un solo UPSERT por combinación : si ya existe (propuestaId, rubroId, anioEjecucion) se actualiza; si no, se crea.
* Form-05 blindado : filtrado de actividades con descripcion.strip() vacía (filas basura típicas de estos Excels), UPSERT por ilike de descripción, resolución de objetivos con fallback al primero.
* _resolver_rubro por palabras clave : "beca/asistente" → Becas, "equipo/duradero" → Bienes Duraderos, "material/reactivo" → Materiales, resto → Servicios/operativo.
* montoTotal de la propuesta  actualizado con el gran total del Excel.

Alucinación detectada (malinterpretación)

"El viejo problema" era ambiguo y la IA eligió la interpretación del parser en lugar de pedir aclaración. El código de agregación resultó útil (el problema de filas duplicadas existía de verdad), pero la comunicación falló.

Lección

Ante referencias ambiguas ("volvió el viejo problema"), confirmar de qué problema se habla antes de escribir 150 líneas de solución. Y para importar datos con filas repetidas:  agregar en memoria primero, persistir después  — nunca pelear con la BD fila por fila.

ETAPA 192: Bug Crítico - Se Borran Datos de la BD al Abrir el Plan de Riesgos

Contexto

"Ocupo que me ayudes a llegar al fondo de esto, se estan borrando cosas de la base de datos, cada ves que en el frontend se abre el plan de riesgos, ocupo que revises si hay algo aqui en este endpoint que lo haga, sino para seguir el flujo hasta llegar al fondo del asunto"

Diagnóstico (dos bugs trabajando juntos)

Función	Tipo	¿Borra datos?
obtener_plan_accion_riesgos	GET (lectura) No, solo SELECT
guardar_plan_accion_riesgos	PUT (autoguardado) Sí, borra TODO

* Bug #1 (arquitectura) : guardar_plan_accion_riesgos ejecutaba db.query(ObjetivosEspecificos).filter(...).delete() — pero los ObjetivosEspecificos  pertenecen al Form-04  (los crea su parser). Cada guardado del Form-05 destruía los objetivos que el investigador llenó en el Form-04 y los recreaba desde lo que el frontend tuviera en memoria (a veces vacío, a veces incompleto).
* Bug #2 (carrera) : el autoguardado con useEffect + debounce dispara el PUT con estado []  antes  de que el GET hidrate el componente → el backend recibe lista vacía → DELETE masivo → no inserta nada.

Qué se hizo con IA

* Backend : el endpoint del Form-05 ya  no toca ObjetivosEspecificos  (el Form-04 es el dueño); purga únicamente la estructura propia (Actividades → Riesgos → MedidasMitigacion → ParticipantesActividad); usa los objetivos existentes como ancla;  guard anti-payload-vacío : si llegan 0 actividades Y 0 objetivos, devuelve la lectura actual sin purgar.
* Frontend : bandera hidratado (setHidratado(true) solo después de que el GET resuelve) que bloquea el autoguardado prematuro.
* Método de verificación : DevTools → Network, buscando un PUT .../plan-accion con body vacío disparado antes del GET.
* Alerta de arquitectura : el mismo patrón destructivo (DELETE masivo + recrear) estaba en otras  cinco funciones  (guardar_presupuesto_completo, guardar_financiamiento_externo, guardar_referencias, guardar_productos_academicos, guardar_equipo_completo). Regla de oro:  ningún endpoint de reemplazo debe purgar si el payload viene vacío .

Lección

Cuando dos formularios comparten tablas, cada endpoint solo debe escribir lo que es dueño ("ownership de datos por formulario"). Y el patrón DELETE-masivo-then-recrear es especialmente peligroso combinado con autoguardados que pueden dispararse en estado no hidratado. El guard if not tiene_contenido: return lectura_actual() es la vacuna mínima para todos los endpoints de este tipo.

ETAPA 193: Form-05 - FormularioPlanRiesgos.jsx Blindado y la Causa Raíz (localStorage)

Contexto

Tras blindar el backend y el componente (guardia anti-vaciado en el useEffect, mapeo seguro de objetivos, dependencias optimizadas), el borrado  continuaba : "Como ves aun se siguen borrando registros de la base, debe ser por el local storage" Las capturas lo confirmaban: en la propuesta 47 convivían actividades reales (IDs 673-689, textos del proyecto PIELS) con  basura de prueba  (ID 690 = "jhhha"/"hahaha").

Diagnóstico

El componente tenía  dos autoguardados  que se disparaban solos al abrir: uno a localStorage (inofensivo pero acumulaba basura de pruebas viejas) y otro  a la BD con debounce de 1.5s (el asesino) . El flujo del desastre: al abrir, cargarPropuestaBD leía el localStorage y este  ganaba prioridad sobre la BD  → setActividades(mecla_buena_y_basura) → el useEffect de autoguardado disparaba el PUT con la mezcla → el backend hacía DELETE de todas las actividades y recreaba la mezcla →  la basura se persistía en la BD .

Qué se hizo con IA

1. Invertir la prioridad de carga : la  BD es la fuente de verdad ; el localStorage solo se usa como fallback si la BD está vacía, y además  sanitizado  (descarta filas de prueba obvias: "abc", "test", "jhhha", longitud < 3).
2. Eliminar el autoguardado a BD : el useEffect automático ahora  solo guarda en el navegador ; la BD se toca únicamente con los botones explícitos ("Guardar Borrador" / "Enviar Plan").
3. Limpieza única del localStorage contaminado : script de consola para purgar las claves propuesta_{id}plan_riesgos, borrador_form05{id}, etc.
4. Versión completa del archivo  ("Puedes darme todo corregido") con las tres correcciones integradas. Regla de arquitectura para el resto del sistema : localStorage = red de seguridad de sesión. BD = fuente de verdad. El autoguardado automático NUNCA escribe a BD; solo los botones explícitos lo hacen. El mismo patrón debía aplicarse a Form-04, Form-06 y Presupuesto.

Lección

Un localStorage con prioridad sobre la BD convierte cualquier basura de pruebas en un "virus" que se re-persiste con cada apertura del formulario. La carga debe ser: BD primero, borrador local solo como fallback sanitizado. Y la escritura automática a BD debe desaparecer de los formularios: el costo de un PUT prematuro es la pérdida de datos reales.

ETAPA 194: Error UndefinedColumn keywords → ALTER TABLE

Contexto

sqlalchemy.exc.ProgrammingError: (psycopg.errors.UndefinedColumn)
column propuestacontenido.keywords does not exist



Diagnóstico

El modelo SQLAlchemy de PropuestaContenido definía una columna keywords que el script SQL de creación nunca creó (la tabla solo tiene palabrasClave). SQLAlchemy genera el SELECT con  todas  las columnas del modelo, así que cualquier consulta a la tabla reventaba en runtime.

Qué se hizo con IA

* La IA propuso eliminar keywords del modelo y del esquema Pydantic; el equipo decidió lo contrario: "Y si mejor haces un alter table para agregarla"
* Migración : ALTER TABLE propuestacontenido ADD COLUMN IF NOT EXISTS keywords TEXT + UPDATE ... SET keywords = palabrasclave WHERE keywords IS NULL (respaldo de datos).

Lección

El modelo SQLAlchemy y el esquema real de la BD son un contrato: si divergen, la aplicación falla en runtime, no en build. Las dos salidas son válidas (quitar la columna del modelo o agregarla a la BD), y agregarla con ADD COLUMN IF NOT EXISTS es idempotente y sin riesgo para datos existentes (todos quedan NULL = "sin valor", sin romper consultas).

ETAPA 195: Form-06 - FormularioPresupuesto.jsx con el Mismo Blindaje

Contexto

El equipo pegó el FormularioPresupuesto.jsx (con su CATALOGO_OG de códigos OG hardcodeado en el frontend) y la IA replicó la arquitectura blindada del Form-05.

Qué se hizo con IA

* BD primero : cargar desde propuestaService.obtenerPropuesta y transformar el presupuesto por año; localStorage solo si la BD está vacía.
* Sanitización del borrador local : solo se acepta si tiene filas con monto > 0 y detalle válido (no basura de pruebas).
* Sin autoguardado agresivo : guardar automático solo en el navegador; la BD solo con "Guardar Borrador" o "Enviar Presupuesto".

Lección

Cuando un patrón de bug se confirma en un formulario,  replicar el blindaje en los demás antes  de que fallen, no después. El patrón "BD fuente de verdad + autoguardado local + escritura explícita" es el mismo para todos los formularios del sistema.

ETAPA 196: RubrosPropuesta - Código OG, Categoría y esAsistencia (+ Error 42P10)

Contexto

"Mira la tabla de rubros propuesta ... codigo / categoria / esAsistencia eso es lo que actualmente le falta a esa tabla"

Diagnóstico

Problema de fondo doble: la tabla RubrosPropuesta tenía el  código embebido dentro del nombre  ("1-01-01: Alquileres", un anti-patrón), y el CATALOGO_OG hardcodeado en el frontend usaba códigos (6-02-03-03, 1-05-02-01, ...) que  no existían en la BD , por lo que el _lookup_rubro con ilike() del parser Form-06 fallaba.

Qué se hizo con IA

* Script SQL de normalización  (Supabase SQL Editor):
  * ADD COLUMN IF NOT EXISTS codigo VARCHAR(20), categoria VARCHAR(30), esasistencia BOOLEAN.
  * Extracción del código con SPLIT_PART(nombreRubro, ':', 1) y limpieza del nombre con SUBSTRING/POSITION.
  * Asignación de categoría por prefijo de código (1-01/1-02/1-04→Servicios, 1-03→Materiales, 1-05→Equipo, 1-06→Becas, 1-07→Divulgación).
  * Inserción de 11 rubros del catálogo OG real (incluido el fallback '0-00-00-00' General / Otros) y un índice parcial por código.
* Error 42P10  (there is no unique or exclusion constraint matching the ON CONFLICT specification): el ON CONFLICT (codigo) DO NOTHING exige una restricción UNIQUE que la columna recién creada no tenía. Solución: reemplazarlo por INSERT ... SELECT ... FROM (VALUES ...) WHERE NOT EXISTS (SELECT 1 FROM rubrospopropuesta r WHERE r.codigo = v.codigo) — idempotente y sin depender de constraints que podrían fallar con datos legacy.
* Modelo SQLAlchemy  actualizado con las tres columnas nuevas.
* _lookup_rubro jerárquico : código OG exacto (como viene en el Excel) → categoría ilike → nombre parcial → fallback "0-00-00-00".

Lección

ON CONFLICT (columna) en PostgreSQL  exige  que esa columna tenga restricción UNIQUE o sea PK; si no se puede garantizar (datos legacy duplicados), WHERE NOT EXISTS es el reemplazo idempotente seguro. Y nunca embeber códigos dentro de nombres de catálogo: el código es una columna, el nombre es otra.

ETAPA 197: ORION - Investigación de las Rutas Reales de Integración

Contexto

"Lo ultimo que nos queda de lo que el profe solicito es conectarlo a ORION del tec, pero como chuchas se hace eso dios sabe"

Diagnóstico

El manual que el equipo tenía era de  usuario final  (cómo un investigador edita su perfil en ORION), no una guía de integración — por eso no encontraban nada de "conexión". ORION es un  CRIS  ( Current Research Information System ) de la VIE del TEC: un catálogo central de investigadores, productos y proyectos,  sin API pública documentada  para terceros.

Qué se hizo con IA

Las  tres rutas reales de integración , ordenadas por viabilidad:

* Ruta A — Sincronización por ORCID (la defendible) : el SGPI ya guarda ORCID en IntegrantesEquipoPropuesta.orcid y ColaboradoresExternos.idOrcid, y la sección 6 del propio manual de ORION ("autenticar el ID de ORCID") confirma que  ORCID es la llave oficial de identidad . Módulo orion_sync.py con construir_perfil_orion() que genera el payload de un investigador (ORCID + datos + productos de sus propuestas VIE) y un endpoint de exportación CSV/XML.
* Ruta B — OAI-PMH  (si la VIE lo habilita): el estándar de cosecha de metadatos de investigación (ListRecords + Dublin Core), lectura pura sin API keys.
* Ruta C — Import/export por archivos : exportar desde SGPI el CSV que el importador de ORION acepta; defendible académicamente si se documenta como "integración por intercambio de datos estandarizado". Además:  checklist concreto  (plantilla de correo para la VIE preguntando por API/OAI-PMH/formato de importación/sandbox; implementar la Ruta A de inmediato porque no depende de nadie; documentar la decisión en la entrega) y la lista de  lo que NO hacer : scraping de orion.tec.ac.cr, hardcodear URLs sin confirmar,  inventar una API que no existe .

Lección

Antes de "conectar" dos sistemas, investigar  qué son realmente . Entre dos CRIS que comparten el mismo universo de datos (investigadores, productos, propuestas), la integración real se hace por  identidad compartida (ORCID) + intercambio de productos , no por "login". La honestidad técnica ("no hay API pública") documentada como decisión de arquitectura vale más que una integración falsificada.

ETAPA 198: Cloudflare AI - NoSuchKey por Ruta Hardcodeada del Form-04

Contexto

🤖 INICIANDO ANÁLISIS (Cloudflare AI - Llama 3.1) para propuesta 49
Error al analizar: No se pudo leer el documento: An error occurred (NoSuchKey)
when calling the GetObject operation: Object not found



El servicio ia_service.py (análisis de documentos contra las rúbricas de cada modalidad usando @cf/meta/llama-3.1-8b-instruct de Cloudflare Workers AI) no podía leer el documento.

Diagnóstico

El servicio tenía la ruta  hardcodeada : extraer_texto_documento(f"propuestas/{propuesta_id}/Form-04.docx"). Tras la etapa 185, los archivos en S3 ya no se llaman así: llevan nombre sanitizado + timestamp (propuestas/49/20261118184857_Formulario_Proyecto_PIELS_VIE_2027.docx). La propia mejora de una etapa anterior rompió el supuesto de esta.

Qué se hizo con IA

* analizar_documento_completo recibe ahora db: Session  y consulta PropuestaDocumentos (propuestaId + tipoDocumentoId=1 + activo) para obtener la rutaArchivo real.
* Errores legibles : si el investigador no subió el Form-04, la respuesta es  "No se ha subido el Formulario 04 para la propuesta 49"  en lugar del críptico NoSuchKey.
* El endpoint del router pasa la sesión (db=db) a la función de servicio.

Lección

Nunca hardcodear nombres de archivo en S3 : la fuente de verdad de la ruta de un documento es la columna rutaArchivo de la BD. Además, cada cambio de esquema de nombres (como la sanitización + timestamp) obliga a auditar todos los lugares que asumían el nombre viejo.

ETAPA 199: Análisis IA - Error 404 (propuestaId / Ruta / Router)

Contexto

POST https://sgpi-fondos-vie-reparaciones.onrender.com/api/comite-tecnico/ia/analizar-documento/... 404



Diagnóstico (4 causas en orden)

1. propuestaId como undefined : la URL se convierte en .../analizar-documento/undefined y FastAPI rechaza con 404 porque espera un int. Fix: console.log de debug + guard en comiteTecnicoService.analizarDocumentoIA que lanza error legible si el ID no llega (y revisar la ruta de React en RubricaDigital.jsx).
2. Ruta del decorador : el @router.post("/ia/analizar-documento/{propuesta_id}") debe coincidir exactamente, con la dependencia de auth bien nombrada (obtener_usuario_activo, no obtener_usuario_actual).
3. Router registrado en main.py : sin app.include_router(...), FastAPI devuelve 404 para toda la familia de rutas.
4. Componente origen  (AnalisisIA.jsx): verificar el payload (tipoModalidad, criteriosPorSeccion).

Lección

Un 404 tiene tres sospechosos habituales en esta arquitectura: un parámetro undefined en la URL, una ruta mal escrita/no registrada en el backend, o código nuevo que aún no se desplegó. La  prueba de fuego  es abrir el Swagger UI (/docs) del backend desplegado y buscar la ruta: si aparece, el problema es del frontend; si no aparece, es del backend o del despliegue.

ETAPA 200: Accesibilidad - Convocatoria.jsx y AsignacionGestoras.jsx

Contexto

El equipo pegó ambos componentes para pulir accesibilidad antes de la entrega (el profesor es estricto con las entregas). La base ya era sólida (aria-hidden en iconos, htmlFor, aria-label).

Qué se hizo con IA

* Convocatoria.jsx : referencia (useRef) para  devolver el foco al botón que abrió el modal  al cerrarlo; aria-live para anuncios; estructura semántica.
* AsignacionGestoras.jsx : patrón  Dual Listbox  (lista de transferencia) con las dos listas anunciables y etiquetadas; estado anuncio con aria-live="polite" para comunicar el resultado de las transferencias ("3 escuelas asignadas"); búsqueda filtrable con aria-label específico.

Lección

Los dos patrones que más se repiten en accesibilidad de modales y listas: (1) el foco debe volver al elemento que abrió el modal (nunca quedarse perdido en el body), y (2) las acciones que cambian datos deben anunciarse con aria-live para que el lector de pantalla confirme lo que pasó.

ETAPA 201: Accesibilidad - Auditoria.jsx (Botón "Aplicar Filtros") y Filtros con CSS Grid

Contexto

En Auditoria.jsx cada tecla en los filtros disparaba una recarga de la tabla (onChange → estado → useEffect → API). Para un usuario de teclado/lector de pantalla era desastroso: la página se recargaba mientras escribía, interrumpiendo la lectura y el foco. Luego, con el JSX corregido, los filtros quedaron mal alineados en el CSS.

Qué se hizo con IA

* Estado temporal de filtros  (los inputs escriben en estado temporal) +  botón "Aplicar Filtros"  (solo él dispara la consulta) + botón "Limpiar".
* Gestión de foco al paginar  y anuncios en vivo del estado ("Mostrando X–Y de Z registros").
* CSS Grid de 12 columnas  para .auditoria-filtros (el fieldset con display: flex no controlaba los anchos de los hijos y faltaban las clases .filtro-acciones y .btn-aplicar-filtros en el CSS que sí existían en el JSX): búsqueda (4 cols) + fechas (2+2) + severidad (2) + usuario (2); min-width: 0 en los hijos para que los flex children se encogieran.
* Segunda ronda  (tras el "Ejem" del usuario): botones "Buscar/Limpiar" alineados a la derecha con align-items: end, inputs de fecha sin solapamiento (dd/mm/aaaa + icono del calendario) y campo "Usuario ID" sin apretarse.

Lección

Los filtros de texto no deben consultar la API con cada tecla: estado temporal + botón "Aplicar" (o debounce). Y para layouts de formulario complejos,  CSS Grid con columnas definidas es predecible  donde flex-wrap en un fieldset no lo es.

ETAPA 202: Accesibilidad - BandejaDeCompletitud.jsx (de la Sobre-ingeniería a la Limpieza)

Contexto

Primero la IA optimizó el componente para teclado (refs para devolver el foco al cerrar los modales, aria-busy en la carga). Luego llegaron tres reclamos seguidos: "Da muchos detalles tecnicos al entrar a la tabla que 100% van a confundir al usuario mejoralo esta muy mal"   "Quitaste el desplazamiento que permitia leer las cards"   "Dice algo callem acciones as picos, o algo asi cuando entra al boton, dice un monton de basura y no la info que el usuario necesita"

Diagnóstico

La IA había  sobre-ingenierizado  la accesibilidad: role="list"/role="listitem" dentro de celdas de tabla (jerarquía falsa), aria-label que repetía el texto visible ("Formulario 04 faltante" + "Form-04"), aria-describedby que recitaba el subtítulo al entrar a la tabla, y aria-haspopup="dialog" que hacía al lector decir "diálogo" antes de que existiera el diálogo. Un lector real decía: "Lista de estado de documentos para Propuesta-1, lista de 4 elementos, elemento 1 de 4, Formulario 04 faltante, Form-04, elemento 2 de 4..." Principio violado :  el texto visible debe ser la fuente de verdad para el lector de pantalla; aria-label solo se agrega cuando el texto visible es insuficiente (un icono sin texto). Nunca se duplica.

Qué se hizo con IA

* Limpieza : quitar role="list"/role="listitem", los aria-label duplicados (stat-cards, contenedor de documentos, tabla) y el aria-describedby del subtítulo. El estado del documento quedó como sr-only (": faltante" / ": presente").
* Resultado : el lector ahora dice  "Propuesta-1. [Título]. [Investigador]. [Escuela]. Form-04 presente. Form-05 presente. Form-06 faltante. Incompleta. Botón Subsanar."  — lo mismo que ve un usuario vidente.
* Restauración del tabIndex={0}  en las stat-cards (la limpieza anterior había quitado la posibilidad de tabular hacia las tarjetas de estadísticas, rompiendo la navegación secuencial).
* Botones de acción con contexto de fila : aria-label={Asignar evaluador a ${propuesta.codigoPropuesta}: ${propuesta.titulo}} y quitar aria-haspopup, porque al navegar la columna de acciones verticalmente el usuario escuchaba "Asignar, Asignar, Asignar..." sin saber a cuál propuesta correspondía cada botón.

Alucinación detectada (sobre-ingeniería)

Más aria-* no es más accesible: la semántica redundante es ruido que oculta la información. La IA tuvo que dar marcha atrás en dos de sus propios cambios.

Lección

Si el texto visible ya comunica el estado, no agregar aria-label.  Solo para elementos puramente icónicos o cuando falta contexto de fila. Nunca anidar role="list" dentro de celdas de <table> (la tabla ya es semántica completa) ni aria-haspopup en botones que abren modales. La accesibilidad se valida escuchando lo que dice el lector, no contando atributos.

ETAPA 203: Accesibilidad - PropuestasAsignadas.jsx

Contexto

Último componente de la ronda de accesibilidad, pegado por el equipo para el pulido final.

Qué se hizo con IA

* aria-label mínimo : el texto visible como base y solo el identificador (código de propuesta) como contexto adicional para los botones de acción — sin recitar el título completo.
* Emoji de lupa reemplazado por SVG con aria-hidden="true" : para que el lector no diga "lupa" o "ícono de búsqueda" innecesariamente.
* Estados con clases semánticas (estado-pendiente, estado-dictamen...) y subtítulos por rol (rolActivo).

Lección

En tablas densas, el aria-label de los botones debe ser el compromiso exacto entre brevedad y contexto: el código de la fila basta; el título completo recitado botón por botón vuelve a ser ruido.

ETAPA 204: Foto de Perfil - Diseño del Backend, Migración y Endpoint POST

Contexto

El equipo pegó el src/utils/s3_client.py (con subir_archivo, eliminar_archivo y obtener_url_documento) queriendo implementar la foto de perfil.

Qué se hizo con IA

* Flujo completo del sistema : frontend selecciona imagen → backend valida (JPEG/PNG/WebP, máx 5MB) → elimina la foto anterior de Supabase (sin archivos huérfanos) → sube a perfiles/{usuario_id}/avatar_{timestamp}.{ext} → actualiza la tabla Usuarios.
* Nueva función subir_archivo_desde_memoria  en s3_client.py: upload_fileobj directo de la memoria de FastAPI a S3, sin tocar el disco del servidor de Render.
* Migración : ALTER TABLE Usuarios ADD COLUMN IF NOT EXISTS rutaFotoPerfil VARCHAR(500) + COMMENT ON COLUMN; actualización del modelo SQLAlchemy y del esquema Pydantic (from_attributes).
* Decisión clave : guardar la  ruta relativa  (perfiles/123/avatar_1700000000.jpg), nunca la URL completa — si el proveedor de almacenamiento cambia, solo cambia obtener_url_documento() y no miles de registros.
* Endpoint POST /{usuario_id}/foto-perfil : validación de permisos (propietario o admin), tipo, tamaño (con seek/tell), eliminación de la anterior con tolerancia de error, subida, db.commit() y respuesta con urlPublica.

Lección

El versionado con timestamp sirve también para fotos: evita la caché del navegador y las colisiones. Y eliminar el archivo anterior  antes  de subir la nueva es la diferencia entre un bucket limpio y un cementerio de archivos huérfanos.

ETAPA 205: Foto de Perfil - Frontend Perfil.jsx y el Puente S3 → <img>

Contexto

"Pasemos al frontend para que desde aqui se suba la foto y se vea en su perfil"  ... y luego:  "No nos hace falta algo que cargue la imagen de S3 al frontend? para que aparezca en la pantalla"

Qué se hizo con IA

* authService.actualizarFotoPerfil : FormData con multipart/form-data hacia el endpoint.
* Perfil.jsx : previsualización en tiempo real con URL.createObjectURL(file) y URL.revokeObjectURL al desmontar (limpieza de memoria), validaciones de cliente (tipo/tamaño), estados de subida.
* obtenerUrlImagen() con tres niveles : previsualización local → foto guardada en la BD (construyendo la URL pública {SUPABASE_URL}/storage/v1/object/public/{BUCKET}/${ruta}) → fallback de avatar con iniciales (ui-avatars.com).
* El eslabón perdido : el endpoint de perfil (/api/auth/perfil) debe incluir rutaFotoPerfil en su respuesta (esquema Pydantic), y cargarPerfil() refresca el contexto global para que la imagen aparezca sin recargar.

Lección

La imagen no "llega sola": el puente completo es ruta relativa en BD → esquema de respuesta la incluye → frontend construye la URL pública → React actualiza. Si falta cualquier eslabón, el usuario ve el avatar de iniciales para siempre.

ETAPA 206: Foto de Perfil - Cadena de Errores (is not a function, 404, Router Admin)

Contexto

"index-gGUVHJjm.js:906 Error subiendo foto: TypeError: ts.actualizarFotoPerfil is not a function"  ... luego ...  "POST .../api/admin/usuarios/3/foto-perfil 404"  ... y finalmente:  "Mira que ya existia un router de usuarios para el admin con otra funcion"

Diagnóstico (tres errores encadenados)

1. actualizarFotoPerfil is not a function : la función no estaba agregada al objeto authService (que usa export por objeto, no export con nombre). Fix: agregarla al objeto exportado.
2. 404 en el POST : código no desplegado en Render (git push + esperar "Live"), endpoint en el archivo equivocado o con indentación incorrecta, o router no registrado. La IA dio la  prueba de fuego : buscar foto-perfil en el Swagger UI (/docs) del backend desplegado.
3. Router duplicado : la IA había mandado crear el endpoint en un router nuevo (/api/usuarios); el equipo señaló que  ya existía  src/api/routers/admin/usuarios.py con prefijo /api/admin. Fix: agregar el endpoint al router existente y alinear la URL del frontend.

Alucinación detectada

La IA propuso un endpoint paralelo en un router nuevo en lugar de ubicar el endpoint en el módulo ya existente de administración — lo que produjo el 404 y desaprovechó la arquitectura del sistema. Fue el usuario quien corrigió el rumbo.

Lección

Antes de crear un endpoint, preguntarse  en qué router vive naturalmente  según el recurso y los permisos (una operación de administración de usuarios va en el router admin de usuarios). Y para cualquier 404 en producción: primero confirmar en Swagger si la ruta existe en el despliegue; eso separa el problema de frontend (ruta/parámetros) del de backend (router/despliegue).

ETAPA 207: Foto de Perfil - Reutilizar las Funciones Existentes + Endpoint GET

Contexto

"Siento que deberias usar las funciones que ya sirven del sistema" La IA había llegado a sugerir subir la foto con propuestaService.subirDocumentoFormulario y un tipoDocumentoId ficticio (99) — un parche. El usuario exigió reutilizar la tubería probada.

Qué se hizo con IA

* Endpoint limpio con s3_client : POST /api/admin/usuarios/{usuario_id}/foto-perfil usando subir_archivo_desde_memoria, eliminar_archivo y obtener_url_documento tal cual fueron diseñadas, devolviendo urlPublica lista.
* Endpoint GET que faltaba  (lo señala el usuario:  "Pero falta el endpoint que solicita el archivo de esa ruta en especifico del usuario" ):

@router.get("/{usuario_id}/foto-perfil")
# → { usuarioId, tieneFoto: bool, urlPublica, rutaFotoPerfil }



* Perfil.jsx completo : carga la foto al montar (obtenerFotoPerfil), la actualiza inmediatamente con la respuesta del POST, URL.revokeObjectURL al reemplazar, fallback a iniciales.
* Segundo is not a function  (obtenerFotoPerfil): agregar también la función GET al authService.

Lección

Reinventar la rueda solo introduce errores.  Antes de crear tubería nueva (endpoint paralelo, parche con ID ficticio), buscar la función que ya funciona en el sistema (aquí: s3_client.py, la misma de los Form-04/05/06) y construir el caso específico encima. Y cada operación necesita su par POST/GET completo: subir la foto sin el endpoint de leerla deja la función a medias.

ETAPA 208: Informe de Accesibilidad - Hallazgos, Resultado Global y Módulos

Contexto

"Revisando el informe de accesibilidad encontré algunos detalles que podrían mejorarse antes de la entrega que no se si alguien lo puede revisar y cambiar por lo que el profe esta delicado con las entregas" El equipo llegó con cuatro huecos del informe de accesibilidad (WCAG 2.2, evaluado con WAVE y Lighthouse sobre seis módulos).

Qué se hizo con IA

1. Conclusiones con hallazgos específicos  (antes eran generales): contraste (Lighthouse señala problemas que WAVE no detecta), estructura semántica y landmarks (el hallazgo más recurrente:  No heading structure  y  No page regions  en todos los módulos, ausencia de  main landmark ), navegación por teclado satisfactoria, mensajes de error claros, y adaptabilidad al zoom (excepto Comité Técnico con campos cortados).
2. Resultado global de la evaluación : tablas consolidadas por criterio y por principio →  10/14 puntos (71.4%), nivel "CUMPLE PARCIALMENTE"  (Perceptible 50%, Operable 75%, Comprensible 100%, Robusto 50%).
3. Evidencia de la IA actualizada : nota aclaratoria para el Anexo D explicando que el error  "La IA no pudo leer el documento"  fue corregido con el endpoint que lee la ruta real desde PropuestaDocumentos.rutaArchivo (etapa 198), con captura nueva del análisis funcionando.
4. Resultados repetitivos  (la IA diseñó la reestructuración completa):
  * Sección  "Hallazgos Transversales"  al inicio (lo que se repite en los 6 módulos, con excepciones).
  * Tabla comparativa por módulo  (Lighthouse 91/100, AIM Score 10/10, zoom, observaciones) que demuestra que cada módulo se evaluó por separado.
  * Formato resumido  para los 5 módulos sin diferencias ("cumple con los hallazgos transversales; se detallan solo los aspectos específicos") y desarrollo completo únicamente para  Comité Técnico , el único con diferencias reales (campos cortados al 200%).
  * Justificación de la uniformidad: todos los módulos comparten la misma arquitectura de componentes React y el mismo CSS global — no es copia-pega.

Lección

Los informes de auditoría profesional se estructuran como  hallazgos transversales + tabla comparativa + solo lo específico por módulo : ~60% menos de texto sin perder evidencia, y demuestra análisis crítico en lugar de repetición de resultados automáticos. La uniformidad de resultados entre módulos no es sospechosa si se explica por la arquitectura compartida.

ETAPA 209: Informe de Accesibilidad - Revisión de Calidad antes de la Entrega

Contexto

"Te parece presentable para la entrega?"  ...  "Puedes decirme como es lo de los modulos para cambiarlo rapidito como debe quedar?"  ...  "Ahora crees que es de una calidad aceptable para la entrega"

Qué se hizo con IA

* Primera revisión honesta : "No lo entregues todavía" — la evidencia de la IA seguía sin corregir, los módulos seguían repetitivos y faltaba la tabla comparativa. Estimación: 30-45 minutos de ajustes.
* Textos listos para copiar y pegar  por módulo (formato resumido para los 5 sin diferencias, formato especial para Consejo de Escuela que tiene dos pestañas, Comité Técnico sin tocar) + checklist de 8 cambios con tiempos ("Total: ~16 minutos de trabajo").
* Veredicto final  tras los cambios:  calidad aceptable, 9/10  (Contenido técnico 5/5, Estructura 5/5, Análisis crítico 4/5 por la tabla faltante, Evidencias 4/5 por la nota de la IA, Presentación 5/5), con la recomendación de 15-20 minutos extra para llegar a 10/10.

Lección

La IA es útil como  revisora de calidad del propio trabajo : pedirle un veredicto contra los criterios del evaluador antes de entregar produce listas de ajustes priorizados con estimación de tiempo. Y su honestidad ("no lo entregues todavía") vale más que un "todo bien" complaciente.

4. Estadísticas Finales de la Parte 18

Interacciones con IA

* Total de mensajes del usuario documentados:  58
* Prompts significativos:  ~45  (el resto son pegadas de código para revisión)
* Respuestas extensas de la IA:  ~50

Errores corregidos

* S3 rechazaba claves con acentos/espacios:  1  (sanitización + timestamp)
* Login: iconos tapados por el texto:  1  (posicionamiento absoluto)
* Login: texto del botón se movía con el spinner:  1  (slot reservado → :has())
* Login: fondo azul del autofill de Chrome:  1  (box-shadow inset)
* Login: hover tapaba el icono:  1  (z-index + background-clip)
* Login: botón "Ingresar" descentrado:  1  (absolute + compensación)
* Form-06: montos duplicados/sobrescritos:  1  (agregación en memoria)
* Form-05: DELETE de ObjetivosEspecificos del Form-04:  1  (ownership de datos)
* Form-05: PUT vacío antes del GET (autoguardado sin hidratar):  1  (bandera hidratado + guard)
* Form-05: localStorage con prioridad sobre la BD:  1  (inversión de fuente de verdad)
* Form-06: mismo riesgo de borrado:  1  (blindaje replicado)
* UndefinedColumn keywords:  1  (ALTER TABLE)
* Error 42P10 (ON CONFLICT sin UNIQUE):  1  (WHERE NOT EXISTS)
* Cloudflare AI: NoSuchKey por ruta hardcodeada:  1  (ruta real desde la BD)
* Análisis IA: 404 de ruta:  1  (propuestaId/router/prefijo)
* Foto de perfil: actualizarFotoPerfil is not a function:  1  (función en authService)
* Foto de perfil: 404 del endpoint:  1  (router admin existente)
* Foto de perfil: parche con ID ficticio:  1  (reutilizar s3_client)
* Foto de perfil: obtenerFotoPerfil is not a function:  1  (endpoint GET + servicio)
* Accesibilidad: recarga de tabla por tecla:  1  (botón Aplicar Filtros)
* Accesibilidad: filtros mal alineados:  1  (CSS Grid 12 columnas)
* Accesibilidad: ruido del lector de pantalla:  1  (limpieza de aria redundante)
* Accesibilidad: cards sin navegación:  1  (tabIndex restaurado)
* Accesibilidad: botones sin contexto de fila:  1  (aria-label con código + título)
* Total: 24 errores corregidos

Alucinaciones / desaciertos detectados

1. Diagnóstico erróneo del login : la IA asumió conflicto de estilos globales y aplicó el blindaje "-estricto" con !important cuando el problema real era el autofill de Chrome (dos rondas perdidas hasta que el usuario mostró la captura).
2. Malinterpretación de "volvió el viejo problema" : la IA lo tomó como el UniqueViolation del parser cuando el usuario hablaba del botón "Ingresar" descentrado (aunque el código de agregación resultó necesario).
3. Endpoint en router duplicado : la IA mandó crear el endpoint de foto en un router nuevo (/api/usuarios) cuando ya existía src/api/routers/admin/usuarios.py → 404. El usuario lo detectó.
4. Parche improvisado : sugerir subir la foto con subirDocumentoFormulario y un tipoDocumentoId ficticio (99) en lugar de usar s3_client.py; el usuario exigió reutilizar las funciones del sistema.
5. Sobre-ingeniería de accesibilidad : role="list" en celdas, aria-label duplicando el texto visible y eliminación del tabIndex de las cards; la IA tuvo que revertir sus propios cambios en dos pasos.

* Total: 5 alucinaciones/desaciertos

Archivos afectados

* Backend :
  * src/api/routers/archivos.py (sanitización, timestamp, _persistir_datos_form05/06 con agregación, _lookup_rubro por código)
  * src/services/investigador/propuesta_service.py (guardar_plan_accion_riesgos blindado)
  * src/services/comite_tecnico/ia_service.py (ruta real desde PropuestaDocumentos)
  * src/api/routers/comite_tecnico.py (endpoint de análisis con db)
  * src/api/routers/admin/usuarios.py (POST y GET de foto de perfil)
  * src/utils/s3_client.py (subir_archivo_desde_memoria)
  * src/services/orion_sync.py (nuevo, sincronización por ORCID)
  * src/models/usuarios.py (rutaFotoPerfil)
  * src/models/presupuesto.py (RubrosPropuesta con codigo/categoria/esAsistencia)
  * src/api/schemas/usuarios.py (campo rutaFotoPerfil en respuestas)
* Frontend :
  * src/styles/login.css (múltiples iteraciones: iconos, autofill, spinner, alto contraste)
  * src/components/LoginForm.jsx (reescrito con inputs integrados)
  * src/pages/FormularioPlanRiesgos.jsx (blindado: BD fuente de verdad)
  * src/pages/FormularioPresupuesto.jsx (mismo blindaje)
  * src/pages/Convocatoria.jsx (accesibilidad)
  * src/pages/AsignacionGestoras.jsx (Dual Listbox accesible)
  * src/pages/Auditoria.jsx (botón Aplicar Filtros, foco, anuncios)
  * src/styles/auditoria.css (filtros con CSS Grid)
  * src/pages/BandejaDeCompletitud.jsx (accesibilidad limpiada)
  * src/pages/PropuestasAsignadas.jsx (accesibilidad)
  * src/pages/Perfil.jsx (foto de perfil completa)
  * src/services/authService.js (actualizarFotoPerfil, obtenerFotoPerfil)
  * src/services/comiteTecnicoService.js (guard de propuestaId)
* Base de datos :
  * ALTER TABLE propuestacontenido ADD COLUMN IF NOT EXISTS keywords TEXT
  * ALTER TABLE Usuarios ADD COLUMN IF NOT EXISTS rutaFotoPerfil VARCHAR(500)
  * ALTER TABLE rubrospopropuesta ADD COLUMN codigo/categoria/esasistencia + catálogo OG normalizado
* Documentación : Informe de accesibilidad (conclusiones con hallazgos, resultado global 71.4%, hallazgos transversales, tabla comparativa, módulos resumidos)
* Total: 24+ archivos

Patrones arquitectónicos consolidados

1. Sanitización de nombres + timestamp para S3 : nombre original en BD, clave sanitizada en la nube; versionado físico en S3, vigencia lógica en PropuestaDocumentos.
2. BD como única fuente de verdad : el localStorage es un borrador de sesión, sanitizado, y  nunca  gana la prioridad de carga.
3. El autoguardado automático nunca escribe a BD : solo los botones explícitos ("Guardar Borrador", "Enviar").
4. Guard anti-payload-vacío  en todo endpoint de reemplazo: si el payload viene vacío, devolver la lectura actual sin purgar.
5. Ownership de datos por formulario : el endpoint del Form-05 no toca tablas del Form-04.
6. Agregación en memoria antes del UPSERT : sumar en Python, persistir una sola fila por clave de negocio.
7. Las rutas de S3 se leen de la BD  (rutaArchivo), jamás se hardcodean.
8. WHERE NOT EXISTS sobre ON CONFLICT  cuando no hay restricción UNIQUE garantizada.
9. Ruta relativa en la BD, URL pública construida al vuelo  (portabilidad de proveedor de almacenamiento).
10. Accesibilidad : el texto visible es la fuente de verdad; aria-label solo para iconos puros o contexto de fila; foco devuelto al abrir modales; filtros con botón "Aplicar".
11. Reutilizar la tubería existente  (s3_client.py) antes de crear endpoints paralelos; cada endpoint nuevo va en el router que le corresponde.

5. Lecciones Aprendidas

5.1 Sobre almacenamiento en la nube (Supabase Storage / S3)

1. Sanitizar la clave, preservar el nombre : los usuarios ven nombreArchivo (con acentos y espacios); S3 recibe una clave limpia con timestamp. Ambos viven en la misma fila de PropuestaDocumentos.
2. El timestamp no rompe el UPSERT : el UPSERT opera con claves de negocio y el checksum detecta archivos idénticos; el timestamp solo evita colisiones de caché y mantiene el historial físico de versiones.
3. Guardar rutas relativas, no URLs completas : si se cambia de proveedor de almacenamiento, solo cambia la función que construye la URL pública; la BD queda intacta.
4. Subir desde memoria  (upload_fileobj) cuando el archivo viene de un UploadFile de FastAPI: menos I/O, sin llenar el disco efímero de Render.

5.2 Sobre CSS, navegadores y microinteracciones

1. El autofill de Chrome es una capa aparte : :-webkit-autofill ignora background y solo respeta el box-shadow inset gigante + transition: 5000s. Cuando "el CSS no hace nada", verificar con una captura si el problema es del navegador.
2. Iconos en inputs : top: 50% + translateY(-50%) con z-index alto, y background-clip: padding-box en el input para que ninguna sombra pinte sobre el icono en hover/focus/autofill.
3. Elementos condicionales en botones : o se reserva el espacio siempre (slot), o sale del flujo (position: absolute) con compensación selectiva mediante :has(). El slot descentra siempre; el absoluto centrado perfecto exige compensar solo cuando el spinner existe.
4. CSS Grid para formularios multi-campo : las columnas definidas (grid de 12) predicen el layout donde flex-wrap en un fieldset no; los hijos necesitan min-width: 0 para poder encogerse.

5.3 Sobre autoguardado, hidratación y la fuente de verdad (el bug más grave)

1. Un useEffect de autoguardado puede dispararse antes que el GET : en React, montar con estado vacío ya dispara efectos. La bandera hidratado (activada solo tras la carga) es obligatoria en todo autoguardado.
2. Un endpoint de reemplazo con payload vacío es una bomba : DELETE masivo + INSERT de nada = pérdida de datos. El guard if not tiene_contenido: return lectura_actual() es la vacuna.
3. El localStorage no es una base de datos : con prioridad sobre la BD, cualquier basura de pruebas se re-persiste en cada apertura ("el virus del borrador"). Cargar BD primero, usar el borrador local solo como fallback sanitizado, y jamás autoguardar a BD desde el useEffect.
4. Cada formulario es dueño de sus tablas : el Form-05 no debe borrar ni recrear lo que el Form-04 creó; comparten la propuesta, no la propiedad.

5.4 Sobre PostgreSQL y modelos

1. El modelo SQLAlchemy es un contrato con el esquema : si define una columna que la BD no tiene (keywords), toda consulta a la tabla revienta en runtime. ALTER TABLE ... ADD COLUMN IF NOT EXISTS es idempotente y seguro.
2. ON CONFLICT (col) exige UNIQUE : sin la restricción, error 42P10. Con datos legacy que podrían tener duplicados, WHERE NOT EXISTS es el reemplazo idempotente.
3. Los códigos no van embebidos en nombres : "1-01-01: Alquileres" es un anti-patrón; el código es una columna (con índice) y se resuelve jerárquicamente: código exacto → categoría → nombre → fallback.

5.5 Sobre integración institucional (ORION)

1. Investigar antes de conectar : ORION es un CRIS de la VIE sin API pública documentada; el manual disponible era de usuario final. "Conectar" dos CRIS se hace por identidad compartida (ORCID) e intercambio de productos, no por login.
2. Tres rutas honestas : ORCID como clave (implementable hoy), OAI-PMH (si la VIE lo habilita), import/export por archivos (defendible documentado). Lo que no: scraping, URLs hardcodeadas, inventar una API.


5.6 Sobre IA en la nube (Cloudflare Workers AI)

1. Las rutas de los documentos se leen de la BD : cualquier nombre asumido (Form-04.docx) se rompe el día que el esquema de nombres cambia (sanitización + timestamp).
2. Prompts con contrato de salida estricto : pedir solo un array JSON con N objetos, validar cada evaluación (tipo de puntaje, longitud del criterio) y descartar las inválidas; extraer el JSON de forma robusta (bloques markdown, strings truncadas).
3. Errores legibles para el usuario : "No se ha subido el Formulario 04 para esta propuesta" en lugar de NoSuchKey.

5.7 Sobre accesibilidad (WCAG 2.2)

1. El texto visible es la fuente de verdad : aria-label solo cuando el texto es insuficiente (iconos puros) o falta contexto (fila de una tabla). Duplicar el texto visible en aria-label es ruido puro.
2. La semántica nativa ya es estructura : una <table> es semántica completa; anidar role="list" dentro de sus celdas crea jerarquías falsas que el lector anuncia ("elemento 1 de 4...").
3. Botones de acción en tablas : aria-label con el identificador de la fila (código + título o solo código); sin aria-haspopup en botones que abren modales.
4. Focos y anuncios : devolver el foco al botón que abrió el modal al cerrarlo; anunciar resultados con aria-live; los filtros de texto no consultan la API con cada tecla (botón "Aplicar").
5. El exceso también es una barrera : la primera versión "accesible" de la BandejaDeCompletitud era peor para el usuario real que la original; se valida escuchando al lector, no contando atributos.

5.8 Sobre reutilización y calidad de entregas

1. Las funciones que ya funcionan son la mejor infraestructura : para la foto de perfil, la tubería de s3_client.py (la misma de los formularios) eliminó el 404 y el parche del ID ficticio. Reinventar la rueda introduce errores nuevos.
2. Todo endpoint nuevo va en el router que le corresponde : ubicar el recurso por módulo y permisos antes de escribir código; verificar en Swagger que la ruta existe en el despliegue.
3. La IA como revisora final : pedirle veredicto contra los criterios del evaluador (con puntuación por criterio y tiempo estimado de ajuste) antes de entregar; su "no lo entregues todavía" es más valioso que un "todo bien".

6. Conclusión

Esta decimoctava parte documenta la fase de  estabilización y preparación de entregas : se blindó la subida de archivos (sanitización S3), se pulió el login (autofill, iconos, spinner, alto contraste), se resolvió el bug más grave del proyecto (el borrado de datos por la combinación de un DELETE indebido, un autoguardado sin hidratar y un localStorage contaminado), se normalizó el catálogo de rubros, se investigó la integración con ORION por ORCID, se reparó el análisis con Cloudflare AI, se aplicó accesibilidad real a los módulos y se completó la foto de perfil y el informe de accesibilidad.

Fortalezas demostradas por la IA

1. Diagnóstico en capas del bug de borrado : identificar el DELETE masivo, el PUT prematuro y la prioridad del localStorage como tres bugs encadenados, con método de verificación (DevTools → Network) y alerta de que el mismo patrón estaba en otras cinco funciones.
2. Honestidad técnica : en ORION, no inventar una API inexistente y proponer rutas reales documentadas; en la revisión del informe, responder "no lo entregues todavía" con lista de ajustes priorizados.
3. Generación de contenido de entrega : conclusiones con hallazgos específicos, resultado global (71.4%), hallazgos transversales y formatos por módulo listos para copiar — el informe pasó de repetitivo a estructurado como auditoría profesional.
4. Dominio CSS avanzado : autofill de Chrome, stacking context, :has(), CSS Grid — cada fix con tabla de comportamiento antes/después.

Debilidades detectadas

1. Diagnóstico precipitado sin evidencia : dos rondas de "-estricto" + !important contra un problema que era del navegador (autofill), hasta que el usuario mostró la captura.
2. Malinterpretación de mensajes ambiguos : "volvió el viejo problema" se resolvió por el lado del parser cuando el usuario hablaba del botón del login.
3. Crear en vez de reutilizar : endpoint paralelo para la foto (404) y parche con tipoDocumentoId ficticio, corregidos ambos por la intuición del equipo ("usa las funciones que ya sirven").
4. Sobre-ingeniería de accesibilidad : la primera versión "accesible" generaba ruido real en el lector de pantalla y eliminó una interacción válida (tabIndex de las cards), exigiendo dos iteraciones de marcha atrás.

Estado del proyecto tras esta parte

* Subida de archivos robusta: sanitización + timestamp + checksum (1 registro en BD, versiones físicas en S3)
* Login pulido: iconos visibles en todos los estados, autofill blanco, botón centrado con :has(), alto contraste completo
* Form-05 y Form-06 sin pérdida de datos: BD como fuente de verdad, guard anti-vacío, autoguardado solo local
* Montos del Form-06 agregados en memoria antes del UPSERT
* Catálogo de rubros normalizado (codigo/categoria/esAsistencia) con lookup jerárquico
* Módulo de integración ORION (Ruta A: sincronización por ORCID)
* Análisis de documentos con Cloudflare AI leyendo la ruta real desde la BD
* Accesibilidad WCAG 2.2 aplicada en Convocatoria, Asignación de Gestoras, Auditoría, Bandeja de Completitud y Propuestas Asignadas
* Foto de perfil completa: POST/GET en el router admin, s3_client reutilizado, Perfil.jsx con previsualización
* Informe de accesibilidad completo: resultado global 10/14 (71.4%), hallazgos transversales y módulos resumidos
* Pendiente: blindar los otros cinco endpoints destructivos (guardar_presupuesto_completo, guardar_financiamiento_externo, guardar_referencias, guardar_productos_academicos, guardar_equipo_completo)
*  Pendiente: ajustes finales del informe (tabla comparativa y nota del Anexo D) y validar la foto de perfil desplegada

Cobertura de features

* Subida de archivos : robusta contra caracteres especiales, con versionado en S3
* Login : diseño equilibrado, autofill controlado, alto contraste WCAG AAA
* Formularios 04/05/06 : sin canibalización de datos entre formularios
* Presupuesto : montos agregados y rubros resueltos por código OG

* Análisis IA : rúbricas por modalidad evaluadas con Llama 3.1
* Accesibilidad : seis módulos evaluados, informe con resultado global (71.4%, "Cumple Parcialmente")
* Foto de perfil : subida, obtención y previsualización con fallback de iniciales
* Endpoints destructivos restantes : guard anti-vacío pendiente en 5 funciones

Documento generado:  Diciembre 2026  Versión:  18.0 (Sanitización S3, Rediseño del Login, Bug de Borrado de Datos, Catálogo de Rubros, Análisis con IA, Accesibilidad y Foto de Perfil)
