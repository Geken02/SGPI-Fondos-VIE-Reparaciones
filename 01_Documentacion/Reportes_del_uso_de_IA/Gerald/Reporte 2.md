Reporte 2: Módulo de Comité Técnico, Evaluación Digital y Rúbricas Institucionales

Este volumen documenta el núcleo de evaluación académica del Sistema de Gestión de Propuestas de Investigación (SGPI). Se consolida en detalle la construcción del Módulo 3: Comité Técnico, la trazabilidad completa del backend y frontend para roles de Asistente, Evaluador y Coordinador, la implementación del motor local de IA (Ollama/Qwen Coder) para pre-evaluación, la gestión de asignación de evaluadores tras la migración en la nube, y la ingeniería de automatización de la Rúbrica-02 Oficial mediante el generador y parser de Excel desarrollado con openpyxl en Python.

Capítulo 1: Módulo 3 - Comité Técnico (Proceso de Desarrollo y Roles)

1. Introducción

Este documento cubre el desarrollo del  Módulo 3: Comité Técnico , que es el módulo más complejo del sistema después de la Rúbrica-02. Incluye 4 roles diferenciados (Asistente, Coordinador, Director de Escuela, Profesores Evaluadores), evaluación académica con rúbricas, consolidación de notas, emisión de dictámenes, e integración con IA local para asistencia en la evaluación. La fase de desarrollo del Comité Técnico fue  la más larga y con más errores técnicos  del proyecto, debido a:

* La complejidad de los 4 roles con permisos diferentes
* La inexistencia de campos activo en tablas críticas (Propuestas, Evaluaciones)
* La incompatibilidad de nomenclatura camelCase vs snake_case en SQLAlchemy
* La separación lógica de funcionalidades por rol en el frontend
* La integración de IA local (Ollama) para análisis de documentos

2. Resumen Ejecutivo del Módulo 3

Etapa	Duración aprox.	Nivel de uso IA	Errores corregidos	Control humano
23	Análisis del diseño Figma del Comité Técnico	Alto (análisis visual)	0	Muy alto
24	Diseño del backend (plan de endpoints)	Alto (arquitectura)	0	Alto
25	Generación de servicios y schemas	Total (generación)	3 (imports, campos inexistentes)	Crítico
26	Desarrollo del router principal	Alto (generación + corrección)	5 (404, AttributeError, SAWarning)	Crítico
27	Desarrollo del frontend (layout + páginas)	Alto (generación)	4 (imports, rutas, 403)	Alto
28	Corrección de enrutamiento y RBAC	Alto (diagnóstico)	6 (Login undefined, 403, 404, 422)	Crítico
29	Corrección de separación de roles	Medio (ajustes)	2 (Asistente viendo evaluación)	Alto
30	Corrección de lógica de "Propuestas Asignadas"	Alto (rediseño)	3 (subquery, join, datos incoherentes)	Alto
31	Corrección de seed data	Medio (SQL)	1 (estados terminales sin evaluadores)	Alto
32	Desarrollo de Bandeja de Evaluación	Alto (generación)	0	Alto
33	Desarrollo de la Rúbrica-02 Digital	Total (complejo)	2 (simplificación excesiva, IA real)	Crítico
34	Integración con IA local (Ollama)	Total (nueva tecnología)	1 (selección de modelo gratis)	Alto
35	Carga de documentos (PDF/DOCX)	Alto (generación)	0	Alto

Total de interacciones registradas:  ~200+ prompts específicos del Módulo 3.

3. Uso de IA por Etapa

ETAPA 23: Análisis del Diseño Figma del Comité Técnico

23.1 Qué se hizo con IA

* Análisis visual de las pantallas del Asistente  (3 vistas): Bandeja de Completitud, Propuestas Asignadas, Expediente de Propuesta.
* Análisis de las pantallas del Profesor Evaluador  (excepto la rúbrica): Bandeja de Evaluación, Expediente, Emitir Dictamen, Verificación de Requisitos.
* Análisis de las 3 pantallas de la Rúbrica-02 Digital  (Fortalecimiento, Básica/Aplicada, Desarrollo Tecnológico).
* Identificación de inconsistencias visuales  comparando con el Panel de Administrador ya aprobado.
* Plan de mejoras visuales  para alinear el diseño del Comité Técnico con el estándar del Panel Admin.

23.2 Problemas detectados por la IA

Elemento	Panel Admin (✅ bien)	Comité Técnico (❌ mal)
Cards de estadísticas	Con íconos SVG, barras de progreso, badges	Solo números grandes sin íconos
Botones de acción	Sólido azul TEC, hover elegante	Outline inconsistentes
Badges de estado	Redondeados, colores suaves	Naranja plano, verde básico
Tabla	Bordes sutiles, hover, espaciado	Bordes marcados, menos refinada
Indicadores de documentos	No aplica	"Form-04 ✓" en texto plano, amateur

23.3 Prompts representativos

"Ok ahora empezaremos con el comite tecnico empecemos por el backend, pero para eso hay que arreglar primero lo que esta mal con el prototipo Figma, tienes presente el estilo que estabamos siguiendo" "Pero se ve muy poco trabajadas comparadas con el estado de las otras pantallas" "Estas son las pantallas de la parte del profesor evaluador excepto la parte de la rubrica" "Asi es como estan las rubricas bastante mejorables a mi parecer, pero es lo que hay, todas siguen lo que dice el excel que te pase de la rubrica asi que en eso nos basamos para hacer los endpoints"

23.4 Decisiones exclusivamente humanas

* Postergar mejoras visuales de Figma : El usuario decidió primero definir todo el alcance del proyecto antes de ajustar el diseño.
* Mantener la estructura funcional : Aunque el diseño era "mejorable", la estructura seguía el Excel de la rúbrica correctamente.

ETAPA 24: Diseño del Backend (Plan de Endpoints)

24.1 Qué se hizo con IA

* Diseño de la arquitectura de endpoints  organizados por rol:
  * Asistente : Bandeja de Completitud, Solicitar Subsanación, Asignar Evaluadores, Propuestas Asignadas
  * Profesor Evaluador : Bandeja de Evaluación, Expediente, Guardar Borrador, Enviar Evaluación
  * Coordinador : Consolidar Evaluaciones, Emitir Dictamen
* Definición de la estructura de servicios : CompletitudService, EvaluacionService, DictamenService
* Plan de schemas Pydantic  para cada endpoint.

24.2 Prompts representativos

"Ok te vuelvo a pasar la base, y la estructura del proyecto, recuerda la separacion de services para la logica de negocio, modelos para el ORM que ya esta completo, api con sus routers y esquemas, trabajemos en los endpoints por favor"

24.3 Decisiones exclusivamente humanas

* Estructura de carpetas por servicio : Decisión de mantener services/comite_tecnico/ con archivos separados por servicio.
* Endpoints organizados por rol : Cada rol tiene su propio prefijo (/asistente/, /evaluador/, /coordinador/).

ETAPA 25: Generación de Servicios y Schemas

25.1 Qué se hizo con IA

* Generación de 3 servicios :
  * completitud_service.py - Lógica del Asistente
  * evaluacion_service.py - Lógica del Evaluador
  * dictamen_service.py - Lógica del Coordinador
* Generación de schemas Pydantic  organizados en:
  * completitud.py - BandejaCompletitudResponse, PropuestaCompletitudItem, SolicitarSubsanacionRequest, AsignarEvaluadoresRequest
  * evaluacion.py - BandejaEvaluacionResponse, ExpedientePropuestaResponse, GuardarBorradorRequest, DetalleEvaluacionItem
  * dictamen.py - ConsolidacionEvaluacionesResponse, EvaluadorConsolidado, EmitirDictamenRequest
* Generación del archivo init.py  con todos los exports.

25.2 Alucinaciones detectadas

Alucinación 1: Imports faltantes

* La IA omitió imports críticos en el router (Usuario, Evaluaciones, EstadosEvaluacion).
* Corrección:  Agregar manualmente todos los imports necesarios. Alucinación 2: Referencia a tabla inexistente
* El servicio completitud_service.py intentaba importar de src.models.integrantes_equipo que no existía con ese nombre.
* Corrección:  Ajustar imports a los nombres reales de los archivos de modelo. Alucinación 3: Estructura de respuesta incorrecta
* El schema ExpedientePropuestaResponse usaba propuesta: dict en lugar de una estructura tipada.
* Corrección:  Mantener el dict por flexibilidad, pero documentar la estructura esperada.

25.3 Prompts representativos

"No deberiamos crear tambien un esquemas como con los otros?"

25.4 Validación humana

* Revisión de imports : Verificar que cada archivo tenga todos los imports necesarios.
* Coherencia con el resto del proyecto : Mantener el patrón de services/ + schemas/ + routers/.

ETAPA 26: Desarrollo del Router Principal

26.1 Qué se hizo con IA

* Generación del archivo comite_tecnico.py  con todos los endpoints:
  * 4 endpoints del Asistente
  * 4 endpoints del Evaluador
  * 2 endpoints del Coordinador
* Registro del router en main.py .
* Múltiples correcciones de errores técnicos .

26.2 Errores y alucinaciones detectados (5 tipos)

Error 1: AttributeError: module 'src.api.routers.comite_tecnico' has no attribute 'router'

* Causa: El archivo se creó como carpeta en lugar de archivo único, o faltaba la línea router = APIRouter(...).
* Corrección:  Crear el archivo init.py con from .endpoints import router o usar archivo único. Error 2: Propuesta.activo no existe
* Causa: La IA asumió que la tabla Propuestas tenía un campo activo, pero NO lo tiene. Su ciclo de vida se controla vía estadoId.
* Corrección:  Eliminar Propuesta.activo == True y filtrar por EstadosPropuesta.codigoEstadoPropuesta == "EN_COMITE". Error 3: column propuestas.convocatorioid does not exist
* Causa: SQLAlchemy convierte automáticamente los nombres de atributos a minúsculas, pero PostgreSQL respetó las mayúsculas al crear las tablas con camelCase.
* Corrección:  Agregar name="convocatoriaId" (con mayúscula) en cada Column() del modelo Propuesta. Error 4: Evaluaciones.activo tampoco existe
* Causa: Mismo problema que con Propuesta. La tabla Evaluaciones no tiene campo activo.
* Corrección:  Eliminar Evaluaciones.activo == True de todas las consultas. Error 5: SAWarning: Coercing Subquery object into a select()
* Causa: SQLAlchemy 2.0 requiere select() explícito en IN(), no subquery() directo.
* Corrección:  Usar [row[0] for row in db.query(Evaluaciones.propuestaId).all()] para obtener una lista de IDs. Error 6: 'Evaluaciones' object has no attribute 'Usuario'
* Causa: El join no crea automáticamente un atributo .Usuario en el objeto Evaluaciones.
* Corrección:  Hacer una consulta separada: db.query(Usuario).join(Evaluaciones, Evaluaciones.evaluadorId == Usuario.usuarioId).filter(...).

26.3 Prompts representativos

"Process SpawnProcess-9: AttributeError: module 'src.api.routers.comite_tecnico' has no attribute 'router'" "Cometiste el mismo error que antes, no existe el campo activo en una propuesta solo se revisa si el estado es un estado final" "column propuestas.convocatorioid does not exist - HINT: Perhaps you meant to reference the column 'propuestas.convocatoriaid'" "Evaluaciones funciona como propuestas tampoco tiene campo activo" "SAWarning: Coercing Subquery object into a select() for use in IN()" "'Evaluaciones' object has no attribute 'Usuario'"

26.4 Validación humana

* Auditoría del script SQL : El usuario detectó que activo no existía en las tablas reales, forzando a la IA a corregir.
* Pruebas incrementales : Cada corrección se validaba reiniciando el backend y probando el endpoint.

ETAPA 27: Desarrollo del Frontend (Layout + Páginas)

27.1 Qué se hizo con IA

* Generación del ComiteTecnicoLayout.jsx : Layout principal con sidebar (logo TEC, secciones de navegación) y header (bienvenida, buscador, notificaciones, avatar).
* Generación de BandejaCompletitud.jsx : Página del Asistente con cards de estadísticas, alerta de plazo, tabla de propuestas con checklist de documentos, modal de subsanación.
* Generación de PropuestasAsignadas.jsx : Página con filtros (evaluador, estado, búsqueda), tabla moderna, paginación.
* Generación de comiteTecnicoService.js : Servicio frontend con todas las llamadas a la API.
* Generación de estilos CSS completos  en comite-tecnico.css.

27.2 Errores detectados

Error 1: Usuario hardcodeado en el layout

* El ComiteTecnicoLayout.jsx tenía un useState con un usuario "provisional" en lugar de usar el AuthContext real.
* Corrección:  Importar useAuth y obtener el usuario real del contexto. Error 2: Estilos CSS sobrescritos
* Al actualizar los estilos de la Bandeja de Completitud, se sobrescribieron accidentalmente las clases de Propuestas Asignadas.
* Corrección:  Crear un archivo CSS unificado con todas las clases de ambas páginas. Error 3: Diseño visual "plano"
* La versión inicial de la Bandeja de Completitud se veía "simplona" comparada con el Panel Admin.
* Corrección:  Reescritura completa con cards premium, tabla moderna, badges tipo píldora, modal pulido. Error 4: Falta de función en el servicio
* comiteTecnicoService.obtenerPropuestasAsignadas no existía en el archivo de servicios.
* Corrección:  Agregar la función faltante al servicio frontend.

27.3 Prompts representativos

"Ok entonces podemos hacer el frontend?" "Bueno siguiente pantalla entonces" "Hey estaba notando algo sin los ajustes correctos la funcionalidad de la pagina no sirve" "Sigo viendo la bandeja muy simplona comparada con otros" "Seguro que se lo agregaste?" "Mira el diseño esta horrible no lo modificaste ni le agregaste estilos"

27.4 Decisiones exclusivamente humanas

* Layout de 3 columnas para la rúbrica : Decisión de maximizar la productividad del evaluador con navegación izquierda, formulario central y panel de IA derecha.
* Identidad visual TEC : Mantener colores #002855 (azul) y #EF3340 (rojo) en todo el módulo.

ETAPA 28: Corrección de Enrutamiento y RBAC

28.1 Qué se hizo con IA

* Diagnóstico del problema : Todos los usuarios eran redirigidos al dashboard de admin sin importar su rol.
* Creación del componente DashboardRedirect : Lee los roles del usuario y redirige al dashboard correcto.
* Corrección del AdminPanel.jsx : Atrapa el error 403 y redirige al panel correcto.
* Corrección del App.jsx : Imports completos y rutas protegidas por rol.

28.2 Errores detectados (6 tipos)

Error 1: Login is not defined

* Causa: Se omitieron las líneas de import al pasar el código.
* Corrección:  Agregar TODOS los imports necesarios al inicio de App.jsx. Error 2: 403 Forbidden en AdminPanel
* Causa: El backend bloquea correctamente el acceso a usuarios sin rol de admin, pero el frontend mostraba el error en lugar de redirigir.
* Corrección:  Atrapar el 403 en el catch y redirigir según los roles del usuario. Error 3: 404 Not Found en endpoints del Comité Técnico
* Causa: El router comite_tecnico no estaba registrado en main.py.
* Corrección:  Agregar app.include_router(comite_tecnico.router) en main.py. Error 4: 422 Unprocessable Content en Propuestas Asignadas
* Causa: El frontend enviaba parámetros vacíos (?evaluador=&estado=&busqueda=) y FastAPI intentaba convertir "" a int.
* Corrección:  Filtrar parámetros vacíos antes de enviarlos: if (filtroEvaluador) params.evaluador = filtroEvaluador. Error 5: 500 Internal Server Error en Bandeja de Completitud
* Causa: Propuesta.activo no existe en la BD.
* Corrección:  Eliminar el filtro y usar EstadosPropuesta. Error 6: RutaProtegida no aceptaba rolesPermitidos
* Causa: El componente solo verificaba estaAutenticado pero no los roles.
* Corrección:  Agregar parámetro rolesPermitidos y verificar con usuario.roles.

28.3 Prompts representativos

"Me referia al como el sistema detecta cual dashboard debe abrir, porque ahora todos llevan al de admin incluso si no tienen ese rol" "No me pasaste el comite tecnico layout" "Dame las cosas completas carajo" "App.jsx:51 Uncaught ReferenceError: Login is not defined" "Failed to load resource: the server responded with a status of 403 (Forbidden)" "GET http://localhost:8000/api/comite-tecnico/asistente/bandeja-completitud 404 (Not Found)" "GET http://localhost:8000/api/comite-tecnico/asistente/propuestas-asignadas?evaluador=&estado=&busqueda= 422 (Unprocessable Content)"

28.4 Decisiones exclusivamente humanas

* Doble protección : El DashboardRedirect en App.jsx + el catch del 403 en AdminPanel.jsx garantizan que ningún usuario acceda a un panel que no le corresponde.
* SuperAdministrador con acceso total : Decisión de permitir que el admin pruebe todos los módulos durante el desarrollo.

ETAPA 29: Corrección de Separación de Roles

29.1 Qué se hizo con IA

* Diagnóstico del problema : El Asistente podía ver la "Bandeja de Evaluación" en el menú lateral, lo cual es incorrecto porque esa funcionalidad es solo para evaluadores.
* Corrección del ComiteTecnicoLayout.jsx : Filtrar los items del menú lateral según el rol del usuario.
* Corrección de la lógica de roles : Distinguir correctamente entre Asistente, Evaluador, Coordinador y SuperAdmin.

29.2 Errores detectados

Error 1: Asistente viendo Bandeja de Evaluación

* Causa: El menú lateral mostraba todos los items sin filtrar por rol.
* Corrección:  Agregar condicionales {esEvaluadorOCoordinador && (<Link>...</Link>)}. Error 2: Lógica de roles invertida
* Causa: Inicialmente se ocultó la Bandeja de Evaluación para el Asistente, pero se mostraba la Bandeja de Completitud para evaluadores (que no deberían verla).
* Corrección:  Separar correctamente:
  * Asistente → Bandeja de Completitud + Propuestas Asignadas
  * Evaluadores → Bandeja de Evaluación
  * Coordinador → Propuestas Asignadas + Bandeja de Evaluación

29.3 Prompts representativos

"A que en el dashboard no me salga lo de evaluaciones porque el asistente no tiene permisos para esos" "Creo que mas bien el problema esta en la identificacion de roles porque mira que mas bien el usuario no tiene el rol de asistente entonces no deberia mas bien ver las cosas del asistente asegurate de hacer bien la separacion de roles en la pantalla"

29.4 Decisiones exclusivamente humanas

* Mapeo de roles según el documento de análisis : Basar la separación en los perfiles prototípicos definidos en la Etapa 1, no en suposiciones.

ETAPA 30: Corrección de Lógica de "Propuestas Asignadas"

30.1 Qué se hizo con IA

* Diagnóstico del problema : La pantalla "Propuestas Asignadas" mostraba propuestas sin evaluadores asignados, lo cual es ilógico.
* Rediseño del endpoint : Filtrar solo propuestas que tienen al menos un registro en la tabla Evaluaciones.
* Mejora de la respuesta : Incluir los nombres reales de los evaluadores y el estado de la evaluación más reciente.

30.2 Errores detectados

Error 1: Propuestas sin evaluadores aparecían en "Propuestas Asignadas"

* Causa: El endpoint traía todas las propuestas sin filtrar por evaluadores asignados.
* Corrección:  Usar subconsulta para obtener solo propuestaId que existen en Evaluaciones. Error 2: SAWarning por uso de subquery en IN()
* Causa: SQLAlchemy 2.0 requiere select() explícito.
* Corrección:  Usar [row[0] for row in db.query(Evaluaciones.propuestaId).all()]. Error 3: AttributeError 'Evaluaciones' object has no attribute 'Usuario'
* Causa: El join no crea automáticamente el atributo .Usuario.
* Corrección:  Consulta separada: db.query(Usuario).join(Evaluaciones, ...).

30.3 Prompts representativos

"Ok pero ahora tengo una duda, porque propuestas asignadas esta mostrando propuestas sin asignar no es algo ilogico?" "Pero hazlo en el mismo archivo para no tener que cambiar tantas cosas todo en el archivo que trabajamos plis" "Faltan los imports" "Ahorita lo que ocurre es mas un error del ambiente de pruebas porque no tiene logica ver propuestas que no tienen a nadie asignado, pero si no lo tienen deberian estar con un estado diferente a uno terminal"

30.4 Decisiones exclusivamente humanas

* Mantener todo en un solo archivo : El usuario decidió NO separar en carpetas para evitar cambios innecesarios.
* Corregir el seed data : Decisión de actualizar los datos de prueba para que fueran coherentes con la lógica del endpoint.

ETAPA 31: Corrección de Seed Data

31.1 Qué se hizo con IA

* Generación de script SQL  para corregir la incoherencia de los datos de prueba:
  * Crear estados necesarios (EN_COMITE, EN_EVALUACION, EN_CONSEJO)
  * Crear tipos de evaluación (ComiteTecnico, Vinculacion, CIE)
  * Crear estados de evaluación (Borrador, EnProceso, Completada)
  * Crear usuarios evaluadores (Laura Pérez, Andrés Vargas, Carlos Méndez)
  * Asignar roles a los usuarios
  * Actualizar el estado de las propuestas de COMPLETADA a EN_EVALUACION
  * Crear registros en Evaluaciones vinculando propuestas con evaluadores reales
* Verificación final  con un SELECT que muestra la coherencia de los datos.

31.2 Problema detectado

* Las propuestas existentes tenían estados terminales (COMPLETADA) pero no tenían evaluadores asignados en la tabla Evaluaciones.
* Esto causaba que la pantalla "Propuestas Asignadas" apareciera vacía o con datos incoherentes.

31.3 Prompts representativos

"Corrijamos el seed data pues" "Hmm no"

31.4 Decisiones exclusivamente humanas

* Usar ON CONFLICT DO NOTHING : Para que el script sea idempotente y seguro de ejecutar múltiples veces.
* Actualizar secuencias : SELECT setval(...) para que los IDs auto-incrementales continúen correctamente.

ETAPA 32: Desarrollo de Bandeja de Evaluación

32.1 Qué se hizo con IA

* Generación de BandejaEvaluacion.jsx : Página para evaluadores con:
  * Header con título y alerta de plazo
  * 3 cards de estadísticas (Propuestas Asignadas, Pendientes, Completadas)
  * Tabla con propuestas asignadas al evaluador
  * Botón "Evaluar con Rúbrica-02" que enlaza al formulario
* Estilos CSS  alineados con el Panel Admin.

32.2 Prompts representativos

"Bueno terminemos el resto que paginas nos quedan las del dictamen, la bandeja de evaluacion y el form de la rubrica completo, bueno los 3"

ETAPA 33: Desarrollo de la Rúbrica-02 Digital

33.1 Qué se hizo con IA

* Análisis de las 3 rúbricas  según el Excel:
  * Fortalecimiento: 7 secciones sumativas + 1 no sumativa
  * Básica/Aplicada: 8 secciones sumativas + 1 no sumativa
  * Desarrollo Tecnológico: 8 secciones sumativas + 1 no sumativa
* Generación del componente RubricaDigital.jsx  con:
  * Layout de 3 columnas (navegación, formulario, panel IA)
  * Barra de progreso
  * Cards de criterios con 4 niveles (Deficiente/Regular/Bueno/Excelente)
  * Campos de justificación obligatorios
  * Cálculo automático de calificación
  * Resumen final con recomendación (≥ 0.70 = RECOMIENDA)
* Generación del componente DictamenComite.jsx  con:
  * Tabla de consolidación de evaluaciones
  * Verificación de requisitos obligatorios (⛔)
  * Opciones de dictamen (Recomendada/No Recomendada)
  * Campo de contenido del dictamen
  * Firmas del Comité Técnico
* Estilos CSS completos  para la rúbrica y el dictamen.

33.2 Alucinaciones detectadas

Alucinación 1: Simplificación excesiva

* La IA inicialmente simplificó la rúbrica a solo 2 secciones de ejemplo en lugar de las 8 reales.
* Corrección:  El usuario detectó:  "Te recuerdo como son los documentos reales porque creo que lo estas simplificando mucho" .
* Solución:  Crear rubricas_data.py con las 3 rúbricas completas, copiando literalmente las descripciones del Excel.

33.3 Prompts representativos

"Ok vamos por lo mas dificil la rubrica-02, en realidad son 3 dependiendo de la propuesta, ademas el profe pidio una integracion con una IA de revision y que se permita la carga del documento en lugar del rellenado como segunda opcion asi que es bastante trabajo" "Si continua" "OK no me sirve cosas a medio terminar hagasmolo uno a uno, como hago para conectar a un modelo real toma en cuenta el presupuesto de -1" "La gratis no tengo plata" "Te recuerdo como son los documentos reales porque creo que lo estas simplificando mucho" "Vamos paso a paso en orden para que tengas el maximo nivel de detalle porque esta es una de las partes fundamentales del proyecto"

33.4 Decisiones exclusivamente humanas

* Layout de 3 columnas : Maximizar la productividad del evaluador.
* Cálculo automático en tiempo real : El evaluador ve su calificación mientras evalúa.
* Bloqueo de requisitos obligatorios : Si un criterio ⛔ obtiene Deficiente (0) o Regular (6), el sistema emite dictamen desfavorable automáticamente.

ETAPA 34: Integración con IA Local (Ollama)

34.1 Qué se hizo con IA

* Evaluación de opciones de IA :
  * OpenAI GPT-4: Descartado por costo (presupuesto -1)
  * Ollama local: Seleccionado por ser 100% gratis
* Instalación de Ollama  en Windows con modelo phi3:mini (2.3 GB, 4 GB RAM).
* Creación del servicio IAService  con:
  * Método analizar_propuesta(texto, tipo_rubrica): Analiza el texto extraído y devuelve sugerencias de puntuación.
  * Método extraer_texto_pdf(archivo_bytes): Extrae texto de PDFs con pdfplumber.
  * Método extraer_texto_docx(archivo_bytes): Extrae texto de DOCX con python-docx.
* Creación del endpoint  POST /api/comite-tecnico/evaluador/{evaluacion_id}/analizar-con-ia que:
  1. Recibe un archivo PDF/DOCX
  2. Extrae el texto
  3. Determina el tipo de rúbrica según la modalidad
  4. Analiza con el modelo local
  5. Devuelve sugerencias de puntuación
* Creación del componente PanelIA.jsx  con:
  * Zona de carga de archivos (drag & drop visual)
  * Botón "Analizar con IA"
  * Visualización de resultados (criterios, puntajes, justificaciones)
  * Botones "Aplicar" para cada sugerencia

34.2 Decisiones clave

* Ollama sobre OpenAI : El usuario tiene presupuesto -1, por lo que se descartó cualquier opción de pago.
* Modelo phi3:mini : Mejor balance calidad/rendimiento en español, requiere solo 4 GB RAM.
* Procesamiento local : Los documentos no salen de la computadora del usuario, garantizando privacidad.

34.3 Prompts representativos

"OK no me sirve cosas a medio terminar hagasmolo uno a uno, como hago para conectar a un modelo real toma en cuenta el presupuesto de -1" "La gratis no tengo plata"

34.4 Validación humana

* Verificación de que Ollama esté corriendo  antes de probar el endpoint.
* Pruebas con documentos reales : Cargar un PDF de una propuesta y verificar que la IA devuelva sugerencias coherentes.

ETAPA 35: Carga de Documentos (PDF/DOCX)

35.1 Qué se hizo con IA

* Instalación de dependencias : pdfplumber (extracción de PDF) y python-docx (extracción de DOCX).
* Creación del DocumentoService  con métodos para extraer texto de ambos formatos.
* Integración con el endpoint de IA : El archivo subido se procesa automáticamente y se envía al modelo local.
* Componente CargaDocumento.jsx : Interfaz visual con zona de drag & drop, validación de formatos, y feedback visual.

35.2 Características implementadas

* Formatos soportados : PDF y DOCX
* Límite de páginas : Máximo 10 páginas para PDF (evitar saturar el modelo)
* Validación de tamaño mínimo : Si el texto extraído tiene menos de 100 caracteres, se rechaza.
* Manejo de errores : Mensajes claros si el archivo está corrupto o el formato no es soportado.

4. Métricas Totales del Módulo 3

Métrica	Valor aproximado
Total de interacciones (prompts del usuario)	~200+
Pantallas de Figma analizadas	9+ (3 Asistente + 3 Evaluador + 3 Rúbrica)
Errores técnicos diferentes resueltos	20+
Alucinaciones de la IA corregidas	8+
Archivos de código creados	15+ (3 servicios + 3 schemas + 1 router + 6 páginas + 1 servicio frontend + 1 CSS)
Endpoints REST implementados	11 (4 Asistente + 4 Evaluador + 2 Coordinador + 1 IA)
Componentes React creados	7 (Layout, BandejaCompletitud, PropuestasAsignadas, BandejaEvaluacion, RubricaDigital, DictamenComite, PanelIA)
Roles diferenciados	4 (Asistente, Evaluador, Coordinador, Director)
Tipos de rúbrica soportados	3 (Fortalecimiento, Básica/Aplicada, Desarrollo Tecnológico)
Herramientas de IA utilizadas	2 (LLM conversacional + Ollama local)
Librerías nuevas instaladas	4 (ollama, pdfplumber, python-docx, python-multipart)

5. Tipos de Errores de IA Detectados en el Módulo 3

Tipo de error	Frecuencia	Severidad	Mitigación
Asumir campos inexistentes (activo)	2 veces	Crítica	Auditoría del script SQL por el usuario
Incompatibilidad camelCase vs snake_case	1 vez	Alta	Agregar name= en Column()
SAWarning por subquery en IN()	1 vez	Media	Usar .all() para obtener lista
AttributeError por relación mágica	1 vez	Alta	Consulta separada en lugar de join
Imports faltantes en App.jsx	1 vez	Crítica	Agregar TODOS los imports
403 Forbidden no manejado	1 vez	Alta	Catch del error y redirección
404 Not Found por router no registrado	1 vez	Alta	Registrar router en main.py
422 Unprocessable por parámetros vacíos	1 vez	Media	Filtrar parámetros vacíos
Simplificación excesiva de la rúbrica	1 vez	Alta	Crear rubricas_data.py con datos reales
Usuario hardcodeado en layout	1 vez	Media	Usar AuthContext real
Estilos CSS sobrescritos	1 vez	Baja	Crear archivo CSS unificado
Separación de roles incorrecta	2 veces	Alta	Basarse en documento de análisis

6. Lecciones Aprendidas del Módulo 3

6.1 Sobre el uso de IA para generar código

1. La IA asume campos inexistentes : Repetidamente asumió que las tablas tenían activo cuando no era así. La auditoría humana del script SQL fue crucial.
2. La IA no entiende la convención de nomenclatura de la BD : Asume minúsculas por defecto, lo que causa errores con PostgreSQL que respeta mayúsculas/minúsculas.
3. La IA simplifica excesivamente : Cuando se le pide algo complejo (como la rúbrica), tiende a reducirlo a 2-3 ejemplos en lugar de implementar la estructura completa.
4. La IA omite imports : Al pasar código parcial, frecuentemente olvida las líneas de import críticas.

6.2 Sobre el control humano

1. El conocimiento del dominio es insustituible : El usuario detectó errores que la IA no podía conocer (campos inexistentes, simplificación excesiva, separación de roles).
2. Las pruebas incrementales son cruciales : Cada corrección se validaba inmediatamente en el navegador antes de avanzar.
3. La comunicación clara evita iteraciones : Cuando el usuario fue explícito ("no tengo plata", "hazlo completo", "no simplifiques"), la IA respondió mejor.

6.3 Sobre la integración de IA local

1. Ollama es una alternativa viable : Para proyectos con presupuesto cero, los modelos locales (phi3:mini, llama3.2:3b) ofrecen funcionalidad suficiente.
2. La extracción de documentos es compleja : PDFs con formato complejo pueden no extraerse correctamente, requiriendo manejo de errores robusto.
3. Los prompts deben ser específicos : El prompt para analizar propuestas debe incluir los criterios exactos de la rúbrica, no instrucciones genéricas.

7. Conclusión del Módulo 3

El Módulo 3: Comité Técnico fue  el módulo más complejo y con más errores  del proyecto, pero también el que más aprendizajes generó:

* 4 roles diferenciados  con permisos granulares
* 3 tipos de rúbrica  con estructuras diferentes
* Integración de IA local  (Ollama) para asistencia en evaluación
* Carga de documentos  (PDF/DOCX) con extracción de texto
* Cálculo automático  de calificaciones con validación de requisitos obligatorios
* Consolidación de evaluaciones  de múltiples evaluadores
* Emisión de dictámenes  con trazabilidad completa El módulo quedó  funcional  al final de esta fase, con todas las páginas implementadas, el backend conectado, y la IA local integrada. Sin embargo, la Rúbrica-02 Digital requiere todavía completar las 3 rúbricas con todas las descripciones reales del Excel (paso que se identificó pero no se completó en esta fase).

Documento generado:  Diciembre 2026  Versión:  6.0 (Módulo 3 - Comité Técnico)  Basado en:  Análisis del chat completo - Desarrollo del Módulo 3  Complementa:

* Documentacion_Uso_IA.md (Parte 1: Análisis y Diseño)
* Documentacion_Uso_IA_Parte2_Desarrollo.md (Parte 2: Desarrollo del software)
* Documentacion_Uso_IA_Parte3_Modulo5_Administracion.md (Parte 3: Módulo 5)
* Documentacion_Uso_IA_Parte4_Trazabilidad_Codigo.md (Parte 4: Backend Módulo 5)
* Documentacion_Uso_IA_Parte5_Trazabilidad_Frontend.md (Parte 5: Frontend Módulo 5)

Capítulo 2: Trazabilidad Técnica del Módulo 3 (Backend REST y Frontend React)

1. Introducción

Este documento describe  exactamente qué está programado  en el Módulo 3: Comité Técnico, con trazabilidad completa de cada endpoint, componente, servicio y estilo. Permite a cualquier persona buscar en el código fuente y verificar qué existe y qué hace.

Estructura del Módulo 3

backend/src/
├── api/
│   ├── routers/
│   │   └── comite_tecnico.py          # Router único con todos los endpoints
│   └── schemas/
│       └── comite_tecnico/
│           ├── __init__.py
│           ├── completitud.py          # Schemas del Asistente
│           ├── evaluacion.py           # Schemas del Evaluador
│           └── dictamen.py            # Schemas del Coordinador
├── services/
│   └── comite_tecnico/
│       ├── __init__.py
│       ├── completitud_service.py      # Lógica del Asistente
│       ├── evaluacion_service.py       # Lógica del Evaluador
│       ├── dictamen_service.py         # Lógica del Coordinador
│       ├── ia_service.py              # Integración con Ollama
│       └── documento_service.py       # Extracción de PDF/DOCX

frontend/src/
├── components/
│   ├── ComiteTecnicoLayout.jsx         # Layout principal con sidebar + header
│   └── rubrica/
│       └── PanelIA.jsx                # Panel de IA local
├── pages/
│   └── comiteTecnico/
│       ├── BandejaCompletitud.jsx      # Página del Asistente
│       ├── PropuestasAsignadas.jsx     # Lista con filtros
│       ├── BandejaEvaluacion.jsx       # Página del Evaluador
│       ├── RubricaDigital.jsx          # Formulario de evaluación
│       └── DictamenComite.jsx          # Consolidación y dictamen
├── services/
│   └── comiteTecnicoService.js         # Llamadas HTTP a la API
└── styles/
    └── comite-tecnico.css              # Estilos completos



2. Backend: Endpoints REST Implementados

2.1 Router Principal (src/api/routers/comite_tecnico.py)

Prefijo:  /api/comite-tecnico  Tags:  ["Comité Técnico"]

2.2 Endpoints del Asistente

Método	Ruta	Función	Descripción	Autenticación
GET	/api/comite-tecnico/asistente/bandeja-completitud	bandeja_completitud()	Lista propuestas en estado "EN_COMITE" con completitud de documentos	Bearer Token
POST	/api/comite-tecnico/asistente/{propuesta_id}/solicitar-subsanacion	solicitar_subsanacion()	Solicita corrección de documentos faltantes	Bearer Token
POST	/api/comite-tecnico/asistente/{propuesta_id}/asignar-evaluadores	asignar_evaluadores()	Asigna evaluadores a una propuesta completa	Bearer Token
GET	/api/comite-tecnico/asistente/propuestas-asignadas	propuestas_asignadas()	Lista propuestas que YA tienen evaluadores asignados	Bearer Token

Parámetros de Query del endpoint LISTAR COMPLETITUD:

GET /api/comite-tecnico/asistente/bandeja-completitud?convocatoria_id=1&escuela_id=2



Parámetro	Tipo	Default	Descripción
convocatoria_id	int	null	Filtrar por convocatoria
escuela_id	int	null	Filtrar por escuela

Respuesta de Bandeja de Completitud:

{
  "propuestas": [
    {
      "propuestaId": 1,
      "codigoPropuesta": "FVIE-2024-001",
      "titulo": "Inteligencia Artificial...",
      "investigador": "María Rodríguez",
      "escuela": "Ing. en Computación",
      "fechaEnvio": "2024-05-20T14:45:00",
      "esCompleta": true,
      "documentosFaltantes": [],
      "estado": "Completa"
    }
  ],
  "estadisticas": {
    "total": 5,
    "completas": 3,
    "incompletas": 2
  }
}



Lógica de Completitud:

1. Buscar estado "EN_COMITE"  en EstadosPropuesta
2. Filtrar propuestas  por estadoId (NO por activo, que no existe)
3. Para cada propuesta , verificar documentos requeridos:
  * Tipos requeridos: [1, 2, 3, 5] (Form-04, Form-05, Form-06, Dictamen Vinculación)
  * Consultar PropuestaDocumentos con activo == True
  * Marcar como "Completa" si todos los tipos están presentes
4. Construir respuesta  con estadísticas (total, completas, incompletas)

Parámetros de Query del endpoint PROPUESTAS ASIGNADAS:

GET /api/comite-tecnico/asistente/propuestas-asignadas?evaluador=1&estado=pendiente&busqueda=inteligencia



Parámetro	Tipo	Default	Descripción
evaluador	int	null	Filtrar por evaluador
estado	str	null	Filtrar por estado de evaluación
busqueda	str	null	Buscar por título o código

Lógica de Propuestas Asignadas:

1. Obtener IDs de propuestas con evaluadores : [row[0] for row in db.query(Evaluaciones.propuestaId).all()]
2. Filtrar propuestas  que están en esa lista (NO usar subquery directo)
3. Aplicar filtros adicionales  (búsqueda, estado)
4. Para cada propuesta , consultar evaluadores por separado:

db.query(Usuario).join(Evaluaciones, Evaluaciones.evaluadorId == Usuario.usuarioId).filter(...)



1. Obtener estado de evaluación más reciente  ordenando por fechaEvaluacion.desc()

2.3 Endpoints del Evaluador

Método	Ruta	Función	Descripción
GET	/api/comite-tecnico/evaluador/bandeja-evaluacion	bandeja_evaluacion()	Propuestas asignadas al evaluador actual
GET	/api/comite-tecnico/evaluador/expediente/{propuesta_id}	obtener_expediente()	Expediente completo para evaluación
POST	/api/comite-tecnico/evaluador/{evaluacion_id}/guardar-borrador	guardar_borrador()	Guarda evaluación parcial (no bloquea)
POST	/api/comite-tecnico/evaluador/{evaluacion_id}/enviar-evaluacion	enviar_evaluacion()	Envía evaluación final (bloquea cambios)
POST	/api/comite-tecnico/evaluador/{evaluacion_id}/analizar-con-ia	analizar_con_ia()	Sube PDF/DOCX y analiza con Ollama

Endpoint de Análisis con IA:

POST /api/comite-tecnico/evaluador/{evaluacion_id}/analizar-con-ia
Content-Type: multipart/form-data
Authorization: Bearer <token>

Body: archivo (PDF o DOCX)



Lógica:

1. Validar formato : Solo PDF o DOCX
2. Extraer texto : pdfplumber para PDF, python-docx para DOCX
3. Validar longitud mínima : Si el texto tiene < 100 caracteres, rechazar
4. Determinar tipo de rúbrica  según la modalidad de la propuesta
5. Analizar con Ollama : Enviar prompt al modelo local phi3:mini
6. Devolver sugerencias : JSON con criterios, puntajes, justificaciones

2.4 Endpoints del Coordinador

Método	Ruta	Función	Descripción
GET	/api/comite-tecnico/coordinador/consolidar/{propuesta_id}	consolidar_evaluaciones()	Consolida notas de todos los evaluadores
POST	/api/comite-tecnico/coordinador/{propuesta_id}/emitir-dictamen	emitir_dictamen()	Emite dictamen final (Recomienda/No Recomienda)

Lógica de Consolidación:

1. Obtener evaluaciones completadas  (estadoEvaluacionId == 3)
2. Calcular promedio  de calificaciones
3. Determinar recomendación : ≥ 0.70 = "RECOMIENDA", < 0.70 = "NO RECOMIENDA"
4. Devolver detalle  por evaluador con calificación individual

Lógica de Emisión de Dictamen:

1. Crear registro en Dictamenes  con contenido y remitente
2. Cambiar estado de la propuesta :
  * Si recomienda → estado "EN_CONSEJO"
  * Si no recomienda → estado "RECHAZADA"
3. Registrar en historial  (HistorialEstadosPropuesta)

3. Backend: Schemas de Pydantic

3.1 src/api/schemas/comite_tecnico/completitud.py

Schema	Uso	Campos clave
PropuestaCompletitudItem	Item en bandeja	propuestaId, codigoPropuesta, titulo, investigador, escuela, esCompleta, documentosFaltantes, estado
EstadisticasCompletitud	Estadísticas	total, completas, incompletas
BandejaCompletitudResponse	Respuesta completa	propuestas: List[PropuestaCompletitudItem], estadisticas: EstadisticasCompletitud
SolicitarSubsanacionRequest	POST subsanación	comentario (min 10, max 2000)
AsignarEvaluadoresRequest	POST asignación	evaluadorIds: List[int] (min 1, max 10)

3.2 src/api/schemas/comite_tecnico/evaluacion.py

Schema	Uso	Campos clave
PropuestaEvaluacionItem	Item en bandeja	evaluacionId, propuestaId, codigoPropuesta, titulo, fechaAsignacion, estadoEvaluacion, calificacion
BandejaEvaluacionResponse	Respuesta bandeja	propuestas: List[PropuestaEvaluacionItem], total
ExpedientePropuestaResponse	Expediente completo	propuesta: dict (datos completos)
DetalleEvaluacionItem	Detalle por criterio	criterioId, puntaje (0-10), justificacion, esObligatorioCumplido
GuardarBorradorRequest	POST borrador	detalles: List[DetalleEvaluacionItem]
EnviarEvaluacionRequest	POST final	detalles: List[DetalleEvaluacionItem]

3.3 src/api/schemas/comite_tecnico/dictamen.py

Schema	Uso	Campos clave
EvaluadorConsolidado	Evaluación individual	evaluacionId, evaluador, calificacion, recomendacion
ConsolidacionEvaluacionesResponse	Consolidación	propuestaId, calificacionFinal (0-1), evaluaciones: List[EvaluadorConsolidado], totalEvaluadores, recomendacion, umbralAprobacion
EmitirDictamenRequest	POST dictamen	contenido (min 50, max 5000), recomienda: bool

4. Backend: Servicios Implementados

4.1 src/services/comite_tecnico/completitud_service.py

Clase: CompletitudService

Método	Parámetros	Retorna	Descripción
obtener_bandeja_completitud()	db, usuario_id, convocatoria_id, escuela_id	dict	Lista propuestas en EN_COMITE con completitud
solicitar_subsanacion()	db, propuesta_id, usuario_id, comentario	dict	Crea registro de subsanación
asignar_evaluadores()	db, propuesta_id, evaluador_ids, usuario_id	dict	Crea evaluaciones para cada evaluador
obtener_propuestas_asignadas()	db, usuario_id, evaluador, estado, busqueda	dict	Lista propuestas con evaluadores reales

4.2 src/services/comite_tecnico/evaluador_service.py

Clase: EvaluadorService

Método	Parámetros	Retorna	Descripción
obtener_bandeja_evaluacion()	db, evaluador_id	dict	Propuestas asignadas al evaluador
obtener_expediente_propuesta()	db, propuesta_id, evaluador_id	dict	Expediente completo (verifica asignación)
guardar_evaluacion_borrador()	db, evaluacion_id, detalles, evaluador_id	dict	Guarda detalles sin bloquear
enviar_evaluacion_final()	db, evaluacion_id, detalles, evaluador_id	dict	Guarda y bloquea (cambia estado a "Enviada")

4.3 src/services/comite_tecnico/dictamen_service.py

Clase: DictamenService

Método	Parámetros	Retorna	Descripción
consolidar_evaluaciones()	db, propuesta_id	dict	Promedio de evaluaciones completadas
emitir_dictamen()	db, propuesta_id, coordinador_id, contenido, recomienda	dict	Crea dictamen y cambia estado de propuesta

4.4 src/services/comite_tecnico/ia_service.py

Clase: IAService

Método	Parámetros	Retorna	Descripción
analizar_propuesta()	texto_propuesta, tipo_rubrica	dict	Analiza con Ollama y devuelve sugerencias
extraer_texto_pdf()	archivo_bytes	str	Extrae texto de PDF con pdfplumber
extraer_texto_docx()	archivo_bytes	str	Extrae texto de DOCX con python-docx

Configuración de Ollama:

* Modelo : phi3:mini (2.3 GB, 4 GB RAM)
* Temperatura : 0.3 (respuestas consistentes)
* Max tokens : 1000
* Prompt : Específico para análisis de propuestas con criterios de la rúbrica

4.5 src/services/comite_tecnico/documento_service.py

Clase: DocumentoService

Método	Parámetros	Retorna	Descripción
extraer_texto()	archivo (UploadFile)	str	Detecta formato y extrae texto

5. Backend: Modelos ORM Utilizados

5.1 Modelos del Módulo 3

Modelo	Tabla BD	Archivo	Uso en Comité Técnico
Propuesta	propuestas	models/propuestas.py	Consulta de propuestas por estado
EstadosPropuesta	estadospropuesta	models/convocatorias.py	Filtrar por EN_COMITE, EN_EVALUACION
Evaluaciones	evaluaciones	models/evaluaciones.py	Consulta de evaluaciones por propuesta
EstadosEvaluacion	estadosevaluacion	models/evaluaciones.py	Filtrar por Borrador, EnProceso, Completada
PropuestaDocumentos	propuestadocumentos	models/propuesta_documentos.py	Verificar completitud de documentos
Usuario	usuarios	models/usuarios.py	Obtener nombres de investigadores y evaluadores
Escuela	escuelas	models/escuelas.py	Obtener nombre de escuela
Dictamenes	dictamenes	models/dictamenes.py	Crear dictamen final
HistorialEstadosPropuesta	historialestadospropuesta	models/catalogos.py	Registrar cambio de estado

5.2 Convención de Nomenclatura Aplicada

Elemento	Convención	Ejemplo
Tabla (tablename)	minúsculas	"propuestas", "evaluaciones"
Columna (atributo Python)	CamelCase con name=	convocatoriaId = Column(..., name="convocatoriaId")
Clase Python	PascalCase	Propuesta, Evaluaciones
Relationship	snake_case	evaluaciones, propuesta

⚠️ CORRECCIÓN CRÍTICA APLICADA:  Todas las columnas camelCase deben tener name="NombreExacto" para que SQLAlchemy respete las mayúsculas al generar SQL.

6. Frontend: Componentes Implementados

6.1 ComiteTecnicoLayout.jsx

Ubicación:  src/components/ComiteTecnicoLayout.jsx Función:  Layout principal que envuelve todas las páginas del Comité Técnico. Combina Sidebar + Header + área de contenido con <Outlet />. Características:

* Sidebar con secciones agrupadas:
  * General: Inicio
  * Comité técnico: Bandeja de completitud, Propuestas asignadas, Bandeja de evaluación
* Filtrado de items por rol:
  * Asistente → Bandeja de completitud + Propuestas asignadas
  * Evaluadores → Bandeja de evaluación
  * Coordinador → Propuestas asignadas + Bandeja de evaluación
  * SuperAdmin → Todo
* Header con:
  * Nombre y rol del usuario (desde AuthContext)
  * Buscador global
  * Notificaciones con badge
  * Avatar con inicial del nombre
* Logo TEC  en blanco sobre azul institucional Datos consumidos:  AuthContext (usuario, roles, estaAutenticado)

6.2 BandejaCompletitud.jsx

Ubicación:  src/pages/comiteTecnico/BandejaCompletitud.jsx Elementos:

* PageHeader con título + subtítulo + alerta de plazo
* 3 Cards de estadísticas:
  * Propuestas Recibidas (icono folder)
  * Requieren Subsanación (icono alerta ámbar)
  * Listas para Evaluar (icono check verde)
* Tabla con columnas: ID, Título, Investigador, Escuela, Documentación, Estado, Acciones
* Checklist de documentos visual (chips verde/rojo)
* Badges de estado (Completa/Incompleta)
* Botones: "Asignar Evaluadores" (primario) / "Solicitar Subsanación" (outline)
* Modal de subsanación con textarea y contador de caracteres Conexión API:

GET /api/comite-tecnico/asistente/bandeja-completitud
POST /api/comite-tecnico/asistente/{id}/solicitar-subsanacion
POST /api/comite-tecnico/asistente/{id}/asignar-evaluadores



6.3 PropuestasAsignadas.jsx

Ubicación:  src/pages/comiteTecnico/PropuestasAsignadas.jsx Elementos:

* PageHeader con título + subtítulo
* Filtros: Dropdown de evaluador, Dropdown de estado, Input de búsqueda con icono
* Tabla con columnas: ID, Título, Evaluadores, Fecha de Asignación, Estado, Acciones
* Badges de estado (Pendiente/En evaluación/Completada)
* Botón "Ver expediente" (outline)
* Paginación funcional
* Estado vacío con icono Conexión API:

GET /api/comite-tecnico/asistente/propuestas-asignadas?evaluador=&estado=&busqueda=



⚠️ CORRECCIÓN APLICADA:  Filtrar parámetros vacíos antes de enviar:

const params = {};
if (filtroEvaluador) params.evaluador = filtroEvaluador;
if (filtroEstado) params.estado = filtroEstado;
if (busqueda.trim()) params.busqueda = busqueda.trim();



6.4 BandejaEvaluacion.jsx

Ubicación:  src/pages/comiteTecnico/BandejaEvaluacion.jsx Elementos:

* PageHeader con título + alerta de plazo
* 3 Cards de estadísticas: Asignadas, Pendientes, Completadas
* Tabla con columnas: ID, Título, Fecha de Asignación, Estado, Acciones
* Botón dinámico según estado:
  * Pendiente → "Evaluar con Rúbrica-02"
  * En evaluación → "Continuar Evaluación"
  * Completada → "Ver Evaluación" Conexión API:

GET /api/comite-tecnico/evaluador/bandeja-evaluacion



6.5 RubricaDigital.jsx

Ubicación:  src/pages/comiteTecnico/RubricaDigital.jsx Layout de 3 columnas:

Columna	Ancho	Contenido	Scroll
Izquierda (Sidebar)	260px	Navegación de secciones + barra de progreso	Vertical
Centro (Main)	Flexible	Formulario de evaluación	Vertical
Derecha (AI Panel)	320px	Carga de documentos + panel de IA	Vertical

Elementos del formulario central:

* Header con código de propuesta y tipo de rúbrica
* Cards de criterios con:
  * Nombre del criterio
  * Peso (%)
  * Badge "OBLIGATORIO" (⛔) si aplica
  * 4 opciones de nivel (Deficiente/Regular/Bueno/Excelente) con colores
  * Campo de justificación (obligatorio si no es Excelente)
* Subtotal por sección
* Navegación: Anterior / Guardar Borrador / Siguiente
* Resumen final con calificación y recomendación Elementos del panel de IA:
* Zona de carga (drag & drop visual)
* Botón "Analizar con IA"
* Resultados: calificación sugerida, recomendación, criterios detectados
* Botones "Aplicar" para cada sugerencia Conexión API:

GET  /api/comite-tecnico/evaluador/expediente/{propuestaId}
POST /api/comite-tecnico/evaluador/{evaluacionId}/guardar-borrador
POST /api/comite-tecnico/evaluador/{evaluacionId}/enviar-evaluacion
POST /api/comite-tecnico/evaluador/{evaluacionId}/analizar-con-ia



6.6 DictamenComite.jsx

Ubicación:  src/pages/comiteTecnico/DictamenComite.jsx Elementos:

* Header con código de propuesta y título
* Tabla de consolidación: Evaluador, Rol, Calificación, Peso, Subtotal
* Fila de TOTAL con calificación final
* Resultado final destacado (verde si RECOMIENDA, rojo si NO RECOMIENDA)
* Sección de requisitos obligatorios con alerta
* Lista de requisitos con check (✓ cumplido / ✗ no cumplido)
* Sección de dictamen final:
  * 2 opciones visuales (Recomendada/No Recomendada)
  * Textarea para contenido del dictamen (max 5000)
  * Contador de caracteres
  * Líneas de firma (4 integrantes del Comité)
* Botones: Guardar Borrador / Emitir Dictamen Conexión API:

GET  /api/comite-tecnico/coordinador/consolidar/{propuestaId}
POST /api/comite-tecnico/coordinador/{propuestaId}/emitir-dictamen



6.7 PanelIA.jsx

Ubicación:  src/components/rubrica/PanelIA.jsx Elementos:

* Header "🤖 Asistente IA (Local)"
* Descripción de privacidad ("Tus datos NO salen de tu computadora")
* Zona de carga de archivos (PDF/DOCX)
* Botón "✨ Analizar con IA"
* Estado de procesamiento ("⏳ Analizando...")
* Resultados:
  * Calificación sugerida (%)
  * Recomendación (✅ RECOMIENDA / ⚠️ NO RECOMIENDA)
  * Lista de criterios con puntaje y justificación
  * Badge "OBLIGATORIO" para requisitos críticos
  * Botón "Aplicar" por cada sugerencia
* Manejo de errores con mensajes claros Conexión API:

POST /api/comite-tecnico/evaluador/{evaluacionId}/analizar-con-ia
Content-Type: multipart/form-data
Body: FormData con archivo



7. Frontend: Servicio de API

7.1 src/services/comiteTecnicoService.js

export const comiteTecnicoService = {
  // ASISTENTE
  obtenerBandejaCompletitud: (params) => api.get('/api/comite-tecnico/asistente/bandeja-completitud', { params }),
  obtenerPropuestasAsignadas: (params) => api.get('/api/comite-tecnico/asistente/propuestas-asignadas', { params }),
  solicitarSubsanacion: (propuestaId, data) => api.post(`/api/comite-tecnico/asistente/${propuestaId}/solicitar-subsanacion`, data),
  asignarEvaluadores: (propuestaId, data) => api.post(`/api/comite-tecnico/asistente/${propuestaId}/asignar-evaluadores`, data),
  
  // EVALUADOR
  obtenerBandejaEvaluacion: () => api.get('/api/comite-tecnico/evaluador/bandeja-evaluacion'),
  obtenerExpediente: (propuestaId) => api.get(`/api/comite-tecnico/evaluador/expediente/${propuestaId}`),
  guardarBorrador: (evaluacionId, data) => api.post(`/api/comite-tecnico/evaluador/${evaluacionId}/guardar-borrador`, data),
  enviarEvaluacion: (evaluacionId, data) => api.post(`/api/comite-tecnico/evaluador/${evaluacionId}/enviar-evaluacion`, data),
  
  // COORDINADOR
  consolidarEvaluaciones: (propuestaId) => api.get(`/api/comite-tecnico/coordinador/consolidar/${propuestaId}`),
  emitirDictamen: (propuestaId, data) => api.post(`/api/comite-tecnico/coordinador/${propuestaId}/emitir-dictamen`, data),
};



8. Frontend: Enrutamiento

8.1 Rutas del Comité Técnico en App.jsx

<Route path="/comite-tecnico" element={
  <RutaProtegida rolesPermitidos={[
    'AsistenteComiteTecnico',
    'CoordinadorComiteTecnico',
    'MiembroComiteTecnico',
    'DirectorEscuela',
    'SuperAdministrador',
    'Administrador'
  ]}>
    <ComiteTecnicoLayout />
  </RutaProtegida>
}>
  <Route index element={<Navigate to="bandeja-completitud" replace />} />
  <Route path="bandeja-completitud" element={<BandejaCompletitud />} />
  <Route path="propuestas-asignadas" element={<PropuestasAsignadas />} />
  <Route path="bandeja-evaluacion" element={<BandejaEvaluacion />} />
  <Route path="expediente/:propuestaId" element={<RubricaDigital />} />
  <Route path="dictamen/:propuestaId" element={<DictamenComite />} />
</Route>



8.2 Redirección Inteligente (DashboardRedirect)

const DashboardRedirect = () => {
  const { usuario } = useAuth();
  const roles = usuario?.roles?.map(r => r.nombreRol) || [];

  if (roles.includes('SuperAdministrador') || roles.includes('Administrador')) {
    return <Navigate to="/dashboard/admin" replace />;
  }
  if (roles.includes('AsistenteComiteTecnico') || 
      roles.includes('CoordinadorComiteTecnico') || 
      roles.includes('MiembroComiteTecnico') || 
      roles.includes('DirectorEscuela')) {
    return <Navigate to="/comite-tecnico/bandeja-completitud" replace />;
  }
  return <Navigate to="/dashboard" replace />;
};



8.3 Filtrado de Menú por Rol en ComiteTecnicoLayout.jsx

Rol	Bandeja Completitud	Propuestas Asignadas	Bandeja Evaluación
AsistenteComiteTecnico	✅	✅	❌
CoordinadorComiteTecnico	❌	✅	✅
MiembroComiteTecnico	❌	❌	✅
DirectorEscuela	❌	❌	✅
SuperAdministrador	✅	✅	✅

9. Tabla de Trazabilidad: Endpoint → Archivo

Endpoint	Archivo Router	Archivo Servicio	Archivo Schema
GET /asistente/bandeja-completitud	routers/comite_tecnico.py	services/comite_tecnico/completitud_service.py	schemas/comite_tecnico/completitud.py
POST /asistente/{id}/solicitar-subsanacion	routers/comite_tecnico.py	services/comite_tecnico/completitud_service.py	schemas/comite_tecnico/completitud.py
POST /asistente/{id}/asignar-evaluadores	routers/comite_tecnico.py	services/comite_tecnico/completitud_service.py	schemas/comite_tecnico/completitud.py
GET /asistente/propuestas-asignadas	routers/comite_tecnico.py	services/comite_tecnico/completitud_service.py	(inline)
GET /evaluador/bandeja-evaluacion	routers/comite_tecnico.py	services/comite_tecnico/evaluador_service.py	schemas/comite_tecnico/evaluacion.py
GET /evaluador/expediente/{id}	routers/comite_tecnico.py	services/comite_tecnico/evaluador_service.py	schemas/comite_tecnico/evaluacion.py
POST /evaluador/{id}/guardar-borrador	routers/comite_tecnico.py	services/comite_tecnico/evaluador_service.py	schemas/comite_tecnico/evaluacion.py
POST /evaluador/{id}/enviar-evaluacion	routers/comite_tecnico.py	services/comite_tecnico/evaluador_service.py	schemas/comite_tecnico/evaluacion.py
POST /evaluador/{id}/analizar-con-ia	routers/comite_tecnico.py	services/comite_tecnico/ia_service.py + documento_service.py	(inline)
GET /coordinador/consolidar/{id}	routers/comite_tecnico.py	services/comite_tecnico/dictamen_service.py	schemas/comite_tecnico/dictamen.py
POST /coordinador/{id}/emitir-dictamen	routers/comite_tecnico.py	services/comite_tecnico/dictamen_service.py	schemas/comite_tecnico/dictamen.py

10. Tabla de Trazabilidad: Página → Componentes → API

Página	Componentes que usa	Endpoints que consume
BandejaCompletitud	PageHeader, StatCard, DataTable, Badge, Modal	GET /asistente/bandeja-completitud, POST /asistente/{id}/solicitar-subsanacion
PropuestasAsignadas	PageHeader, FilterBar, DataTable, Badge, Pagination	GET /asistente/propuestas-asignadas
BandejaEvaluacion	PageHeader, StatCard, DataTable, Badge	GET /evaluador/bandeja-evaluacion
RubricaDigital	PageHeader, ProgressBar, CriterioCard, PanelIA	GET /evaluador/expediente/{id}, POST /evaluador/{id}/guardar-borrador, POST /evaluador/{id}/enviar-evaluacion, POST /evaluador/{id}/analizar-con-ia
DictamenComite	PageHeader, DataTable, Badge, AlertBox	GET /coordinador/consolidar/{id}, POST /coordinador/{id}/emitir-dictamen
PanelIA	UploadZone, Button, ResultCard	POST /evaluador/{id}/analizar-con-ia

11. Resumen de lo Programado

11.1 Cifras Finales del Módulo 3

Métrica	Valor
Archivos Python creados	12 (1 router + 5 servicios + 3 schemas + 1 init + 2 data)
Endpoints REST	11 (4 Asistente + 4 Evaluador + 2 Coordinador + 1 IA)
Schemas Pydantic	15+ (completitud + evaluación + dictamen)
Funciones de servicio	15+
Componentes React	7 (Layout + 5 páginas + PanelIA)
Roles diferenciados	4 (Asistente, Evaluador, Coordinador, Director)
Tipos de rúbrica	3 (Fortalecimiento, Básica/Aplicada, Desarrollo Tecnológico)
Líneas de código aprox.	2000+ (backend) + 1500+ (frontend)

11.2 Funcionalidades Implementadas

1. Asistente del Comité Técnico:
  * Bandeja de completitud con estadísticas
  * Verificación de documentos requeridos
  * Solicitud de subsanación con modal
  * Asignación de evaluadores
  * Seguimiento de propuestas asignadas
2. Profesor Evaluador:
  * Bandeja de evaluación personalizada
  * Visor de expediente completo
  * Rúbrica-02 Digital con 3 tipos según modalidad
  * 4 niveles de calificación (Deficiente/Regular/Bueno/Excelente)
  * Justificación obligatoria (excepto para Excelente)
  * Cálculo automático de calificación en tiempo real
  * Validación de requisitos obligatorios (⛔)
  * Guardado de borrador
  * Envío de evaluación final (bloquea cambios)
3. Coordinador del Comité:
  * Consolidación de evaluaciones de múltiples evaluadores
  * Cálculo de promedio ponderado
  * Verificación de requisitos obligatorios
  * Emisión de dictamen (Recomienda/No Recomienda)
  * Cambio automático de estado de la propuesta
  * Registro en historial de estados
4. Integración con IA Local:
  * Modelo: Ollama phi3:mini (100% gratis)
  * Extracción de texto de PDF (pdfplumber)
  * Extracción de texto de DOCX (python-docx)
  * Análisis de propuestas con prompt específico
  * Sugerencias de puntuación por criterio
  * Botones "Aplicar" para cada sugerencia
5. Seguridad y RBAC:
  * Filtrado de menú lateral por rol
  * Redirección inteligente tras login
  * Catch de error 403 con redirección
  * Rutas protegidas con rolesPermitidos

Documento generado:  Diciembre 2026  Versión:  7.0 (Trazabilidad Módulo 3)  Propósito:  Permitir verificación directa en el código fuente de cada funcionalidad implementada  Complementa:

* Documentacion_Uso_IA_Parte6_Modulo3_Comite_Tecnico.md (Proceso de desarrollo)

Capítulo 3: Correcciones Post-Migración Cloud y Módulo de Asignación de Evaluadores

1. Introducción

Este documento cubre la fase inmediatamente posterior al despliegue del sistema en la nube (Render + Vercel + Supabase), durante la cual se detectaron y corrigieron múltiples problemas surgidos al probar el sistema en un entorno real con datos de producción. Los principales bloques de trabajo documentados son:

1. Correcciones de routing del frontend : Inconsistencias en las rutas de App.jsx que causaban redirecciones al login y errores 404.
2. Corrección de visualización de documentos en la bandeja de completitud : Lógica invertida que mostraba faltantes como presentes.
3. Migración del módulo de archivos : archivos.py aún apuntaba a SeaweedFS local; se migró a Supabase Storage.
4. Implementación del módulo de asignación de evaluadores : Creación completa del flujo (tabla, ORM, endpoints, frontend, modal).
5. Correcciones de SQLAlchemy : Errores de case sensitivity en PostgreSQL, atributos faltantes en modelos.
6. Migración de la IA de análisis : De Ollama local a Gemini en la nube, y finalmente a Groq (Llama 3) tras múltiples errores.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
62	Correcciones de routing en App.jsx	Alto (análisis comparativo)	4 (Vinculación redirect, sintaxis form4, catch-all agresivo, rutas duplicadas)
63	Corrección de visualización de documentos en bandeja	Medio (inversión de lógica)	1 (lógica !includes incorrecta)
64	Migración de archivos.py a Supabase Storage	Alto (reescritura completa)	1 (endpoint SeaweedFS en localhost)
65	Corrección de FormData en frontend (subir documentos)	Alto (educación técnica)	2 (headers manuales Content-Type)
66	Inserción de estado "En Subsanación" en BD	Medio (script SQL)	0
67	Inserción de documentos de prueba para propuesta 13	Alto (script SQL)	1 (ON CONFLICT sin constraint)
68	Implementación completa del módulo de asignación	Total (end-to-end)	6 (constraint FK, mapper, atributos, minúsculas, etc.)
69	Endpoint inteligente de propuestas asignadas por rol	Alto (detección de rol)	1 (endpoint único vs separado)
70	Migración de IA: Ollama -> Gemini -> Groq	Total (migración forzada)	9 (modelos depreciados, API Key formato, timeouts, 503, modelo decommissionado)

Estadísticas adicionales:

* Errores corregidos totales:  24
* Alucinaciones detectadas:  5
* Archivos modificados/creados:  15+
* Iteraciones de debugging de IA:  10+

3. Detalle por Etapa

ETAPA 62: Correcciones de Routing en App.jsx

Contexto

Tras el despliegue, el usuario reportó que varias rutas fallaban o redirigían inesperadamente al login. La IA realizó un análisis línea por línea del App.jsx cruzando con la estructura de módulos.

Qué se hizo con IA

* Diagnóstico de 4 inconsistencias críticas :

1. Redirección de Vinculación incorrecta : El DashboardRedirect mandaba a /dashboard/vinculacion pero la ruta real se llamaba bandeja-vinculacion, lo que causaba caída al catch-all y expulsión al login.
2. Error de sintaxis en ruta de Formulario de Proyecto :

<Route path="/formulariodeproyecto:paso" ... />



Faltaba la barra / antes de :paso. React Router lo interpretaba literalmente, no como parámetro dinámico. 3.  Catch-all demasiado agresivo :

<Route path="*" element={<Navigate to="/login" replace />} />



Si un usuario autenticado escribía mal una URL, era expulsado al login. Solución inteligente:

<Route path="*" element={<RutaProtegida><Navigate to="/dashboard" replace /></RutaProtegida>} />



1. Rutas duplicadas en Gestora VIE : revision-vie/:expedienteId y expedientes/:expedienteId/revision apuntaban al mismo componente, generando imprevisibilidad.

Prompts representativos

"Puedes revisar porque algunas rutas estan fallando tanto, revisa de tu memoria a ver si ves inconsistencias de las rutas ahora"

Insight humano

El usuario detectó el problema de rutas fallando sin poder identificar cuál, y pidió explícitamente a la IA que buscara desde su memoria (contexto de la conversación) las inconsistencias. La IA respondió revisando sistemáticamente cada bloque.

ETAPA 63: Corrección de Visualización de Documentos en Bandeja

Contexto

El endpoint /asistente/bandeja-completitud devolvía correctamente los documentosFaltantes: [1, 2, 3, 5] en el JSON, pero la interfaz mostraba los documentos 1 y 2 en verde (presentes) y solo el 3 en rojo (faltante). El usuario notó:  "No se evidencia en pantalla los documentos realmente faltantes mas bien parece que el unico que no falta es el que aparece" .

Qué se hizo con IA

* Identificación del bug de lógica invertida :

// INCORRECTO: Mostraba en verde los faltantes
{!propuesta.documentosFaltantes?.includes(1) && <span style={{color:'#10b981'}}>✓ Form-04</span>}
{propuesta.documentosFaltantes?.includes(3) && <span style={{color:'#ef4444'}}>✗ Form-06</span>}



* Solución con doble render  (presentes y faltantes):

{/* Faltantes en rojo */}
{propuesta.documentosFaltantes?.includes(1) && <span style={{color:'#ef4444'}}>✗ Form-04</span>}
{/* Presentes en verde */}
{!propuesta.documentosFaltantes?.includes(1) && <span style={{color:'#10b981'}}>✓ Form-04</span>}



Lección

La IA reconoció que la confusión provenía de mezclar dos lógicas (negación !includes para presentes y afirmación includes para faltantes) en el mismo bloque de código, causando confusión visual.

ETAPA 64: Migración de archivos.py a Supabase Storage

Contexto

El archivo src/api/routers/archivos.py seguía usando SeaweedFS en localhost:8888, lo que hacía que fallara en producción en Render.

Qué se hizo con IA

* Reescritura completa  del endpoint guardar_archivo_propuesta:
  * Eliminado: SEAWEED_FILER_URL y función subir_a_seaweedfs
  * Agregado: Importación de subir_archivo y obtener_url_documento desde src/utils/s3_client
  * Uso de tempfile.NamedTemporaryFile para puente entre memoria y disco antes de subir a S3
  * Limpieza del archivo temporal con os.remove(temp_file_path)

Decisión humana

* Opción B elegida (Supabase Storage) en lugar de Opción A (desplegar SeaweedFS en VPS) : El usuario prefirió unificar el almacenamiento en Supabase en lugar de mantener dos servicios, simplificando la infraestructura.

ETAPA 65: Corrección de FormData en Frontend

Contexto

Tras migrar archivos.py, las subidas desde el frontend seguían fallando con error 422 Unprocessable Entity.

Qué se hizo con IA

* Identificación del error clásico : El frontend forzaba manualmente el header Content-Type: multipart/form-data, lo que  eliminaba el boundary  que el navegador necesita para separar los campos del FormData.
* Educación técnica : Se explicó que Axios detecta automáticamente los objetos FormData y agrega el boundary correcto.
* Regla de oro documentada : Nunca pongas headers: { 'Content-Type': 'multipart/form-data' } cuando envíes un objeto FormData. Déjalo vacío o simplemente no pases el tercer argumento de configuración.

Errores corregidos (en dos funciones)

1. subirDocumentoFormulario:

// ANTES (roto):
const response = await api.post(url, formData, {
  headers: { 'Content-Type': 'multipart/form-data' }
});

// DESPUÉS (correcto):
const response = await api.post(url, formData);



1. subirArchivoDictamen: Misma corrección.

Alucinación detectada

La IA inicialmente afirmó que el código era correcto porque "Axios lo maneja automáticamente", sin notar que el header manual estaba destruyendo la funcionalidad. Tras la objeción del usuario, se identificó el problema real.

ETAPA 66: Inserción de Estado "En Subsanación" en BD

Qué se hizo con IA

* Script SQL  para insertar el nuevo estado en el catálogo:

INSERT INTO estados_propuesta (nombre, descripcion, activo)
VALUES ('En Subsanación', 'La propuesta requiere correcciones o documentos faltantes por parte del investigador', true)
ON CONFLICT (nombre) DO NOTHING;



* Versión alternativa  para bases de datos que usan ENUM en lugar de tabla catálogo:

ALTER TYPE estado_propuesta_enum ADD VALUE IF NOT EXISTS 'En Subsanación';



Decisión humana

* Mantener tabla catálogo en lugar de migrar a ENUM : La IA ofreció ambas opciones y el usuario eligió según su arquitectura existente.

ETAPA 67: Inserción de Documentos de Prueba para Propuesta 13

Contexto

Para probar el flujo de asignación de evaluadores, la propuesta 13 necesitaba tener documentos asociados en la tabla propuesta_documentos.

Qué se hizo con IA

* Script SQL inicial  con ON CONFLICT (propuestaId, tipoDocumentoId) DO NOTHING.
* Error : 42P10: there is no unique or exclusion constraint matching the ON CONFLICT specification.
* Corrección : Eliminar la cláusula ON CONFLICT y hacer INSERT directo:

INSERT INTO propuesta_documentos (
  propuestaId, tipoDocumentoId, rutaArchivo, nombreArchivo,
  tamanioBytes, checksum, usuarioCargaId, activo,
  usuarioAuditoriaId, ultimaAuditoria
) VALUES 
  (13, 1, '/propuestas/13/formulario_04.pdf', 'Formulario_Proyecto.pdf', 154320, 'sha256_dummy_04', 1, true, 1, CURRENT_TIMESTAMP),
  (13, 2, '/propuestas/13/formulario_05.pdf', 'Plan_de_Riesgos.pdf', 98100, 'sha256_dummy_05', 1, true, 1, CURRENT_TIMESTAMP),
  (13, 3, '/propuestas/13/presupuesto.pdf', 'Presupuesto_Detallado.pdf', 210500, 'sha256_dummy_06', 1, true, 1, CURRENT_TIMESTAMP),
  (13, 4, '/propuestas/13/anexos.pdf', 'Anexos_Tecnicos.pdf', 55000, 'sha256_dummy_07', 1, true, 1, CURRENT_TIMESTAMP);



* Olvido de la IA : Se olvidó de insertar el dictamen (tipoDocumentoId=5). El usuario detectó: "Te falto el dictamen" Se corrigió con un INSERT adicional.

Alucinación detectada

* La IA inicialmente mencionó nombres de archivos como PDF (formulario_04.pdf) cuando el script Python generaba un .docx. El usuario lo notó: "Mandaste a guardar en la base un pdf animal" Corrección con UPDATE propuesta_documentos SET rutaArchivo='propuestas/13/Form-04.docx'.

ETAPA 68: Implementación Completa del Módulo de Asignación de Evaluadores

Contexto

La bandeja de completitud solo mostraba propuestas, pero faltaba el flujo crítico: asignarlas a evaluadores específicos del comité técnico.

Qué se hizo con IA

* Implementación end-to-end  del flujo:

1. Creación de tabla asignacionescomite  (SQL en Supabase):

CREATE TABLE IF NOT EXISTS asignacionescomite (
  asignacionId SERIAL PRIMARY KEY,
  propuestaId INT NOT NULL,
  evaluadorId INT NOT NULL,
  asignadoPorId INT NOT NULL,
  fechaAsignacion TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  comentarios varchar(200),
  activo BOOLEAN DEFAULT true,
  usuarioAuditoriaId INT,
  ultimaAuditoria TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (propuestaId) REFERENCES propuestas(propuestaId),
  FOREIGN KEY (evaluadorId) REFERENCES usuarios(usuarioId),
  FOREIGN KEY (asignadoPorId) REFERENCES usuarios(usuarioId)
);



1. Creación del ORM AsignacionComite  en src/models/asignaciones_comite.py:

class AsignacionComite(Base):
  __tablename__ = 'asignacionescomite'
  asignacionId = Column("asignacionid", Integer, primary_key=True, index=True)
  propuestaId = Column("propuestaid", Integer, ForeignKey("propuestas.propuestaid"), nullable=False)
  # ...



1. Endpoints backend  (src/api/routers/comite_tecnico/asignacion.py):
  * POST /asignar-evaluador: Crea la asignación
  * GET /evaluadores-disponibles: Lista evaluadores con rol correcto
  * GET /propuestas-asignadas/{evaluador_id}: Lista propuestas de un evaluador
2. Frontend service  (comiteTecnicoService.js):

obtenerEvaluadoresDisponibles: async () => {
  const response = await api.get('/api/comite-tecnico/evaluadores-disponibles');
  return response.data;
},
asignarEvaluador: async (propuestaId, evaluadorId, comentarios = '') => {
  const response = await api.post('/api/comite-tecnico/asignar-evaluador', {
    propuestaId, evaluadorId, comentarios
  });
  return response.data;
}



1. Modal de asignación  (AsignarEvaluadorModal.jsx): Componente completo con select de evaluadores, comentarios y estados de carga.
2. Integración en BandejaDeCompletitud.jsx : Botón "👥 Asignar" visible solo cuando esCompleta es true.

Errores corregidos durante la implementación

1. NoReferencedColumnError : Could not initialize target column for ForeignKey 'propuestas.propuestaId'
  * Causa: PostgreSQL convierte columnas a minúsculas
  * Solución: Mapeo explícito con Column("propuestaid", ...) en minúsculas
2. InvalidRequestError : Mapper 'Mapper[Propuesta(propuestas)]' has no property 'asignaciones'
  * Causa: La relación inversa no estaba definida en ambos modelos
  * Solución: Eliminar la relación inversa o definirla en ambos lados con back_populates
3. AttributeError : 'Usuario' object has no attribute 'nombre'
  * Causa: El modelo Usuario usa nombreUsuario, apellido1Usuario, apellido2Usuario
  * Solución: Construir nombre completo: f"{e.nombreUsuario} {e.apellido1Usuario} {e.apellido2Usuario or ''}"
4. AttributeError : 'Escuela' object has no attribute 'nombre'
  * Causa: El modelo Escuela usa nombreEscuela
  * Solución: Usar getattr(u.escuela, 'nombreEscuela', ...) con fallback seguro
5. UndefinedColumn : column asignacionescomite.asignacionId does not exist
  * PostgreSQL hint:  "Perhaps you meant to reference the column 'asignacionescomite.asignacionid'"
  * Solución: Mapeo explícito a minúsculas en el ORM
6. 404 en frontend : Endpoint llamado sin el prefijo /api/
  * Causa: El service usaba /comite-tecnico/evaluadores-disponibles en lugar de /api/comite-tecnico/evaluadores-disponibles
  * Solución: Ajuste de rutas en el frontend service

Decisiones humanas

* Filtrar evaluadores por rol : El usuario detectó que listar a todos los usuarios activos era incorrecto. Se filtró a los roles MiembroComiteTecnico, CoordinadorComiteTecnico, DirectorEscuela, SuperAdministrador, Administrador.

ETAPA 69: Endpoint Inteligente de Propuestas Asignadas por Rol

Contexto

El endpoint /asistente/propuestas-asignadas mostraba todas las propuestas del comité, pero los evaluadores no debían ver todas, solo las suyas.

Qué se hizo con IA

* Primer intento (incorrecto) : Crear dos endpoints separados (/asistente/propuestas-asignadas y /evaluador/propuestas-asignadas).
* Objeción del usuario : "Me referia en el frontend, que estas haciendo que solo llame al del evaluador"   "Pero propuestas asignadas debe funcionar tanto para el evaluador como para el asistente"
* Solución final : Endpoint único /propuestas-asignadas que detecta el rol automáticamente:

@router.get("/propuestas-asignadas")
def propuestas_asignadas(usuario: Usuario = Depends(obtener_usuario_actual), ...):
    # Detectar rol del usuario
    roles_gestores = ['AsistenteComiteTecnico', 'CoordinadorComiteTecnico', 'SuperAdministrador', 'Administrador']
    es_gestor = rol_usuario in roles_gestores
    
    if es_gestor:
        # Ver TODAS las propuestas en estados del comité
        query = db.query(Propuesta).filter(Propuesta.estadoId.in_(estado_ids))
    else:
        # Ver SOLO sus asignaciones activas
        asignaciones = db.query(AsignacionComite).filter(
            AsignacionComite.evaluadorId == usuario.usuarioId,
            AsignacionComite.activo == True
        ).all()
        propuesta_ids = [asig.propuestaId for asig in asignaciones]
        query = db.query(Propuesta).filter(Propuesta.propuestaId.in_(propuesta_ids))



Lección

La IA inicialmente sobre-ingenieró la solución creando endpoints separados. El usuario prefirió simplicidad: un solo endpoint que se adapta al contexto, evitando duplicación de código en el frontend.

ETAPA 70: Migración de IA de Análisis (Ollama → Gemini → Groq)

Contexto

El análisis de IA con Ollama local (localhost:11434) fallaba en Render porque el servidor no tenía Ollama instalado. Esta fue la etapa más prolongada y frustrante del proyecto, con múltiples iteraciones de prueba y error.

Cadencia de errores y soluciones

Error 1 : HTTPConnectionPool(host='localhost', port=11434): Connection refused

* Causa: Ollama no está en Render
* Solución inicial: Migrar a Gemini API Error 2 : ModuleNotFoundError: No module named 'docx'
* Causa: Falta python-docx en requirements.txt
* Solución: Agregar dependencia Error 3 : 404 models/gemini-1.5-flash is not found for API version v1beta
* Causa: Nombre de modelo depreciado
* Solución intentada: Cambiar a gemini-1.5-flash-latest Error 4 : 404 models/gemini-1.5-flash-latest is not found
* Solución intentada: Cambiar a gemini-2.0-flash Error 5 : 404 This model models/gemini-2.0-flash is no longer available
* Solución intentada: Cambiar a gemini-2.5-flash Error 6 : 404 This model models/gemini-2.5-flash is no longer available to new users
* Solución intentada: Usar API REST directa con requests (sin librería) Error 7 : Mismo 404 con API REST directa
* La IA sugirió que el problema era la API Key (formato AQ. vs AIza)
* El usuario  objetó correctamente : La clave AQ. SÍ era válida (Google cambió su formato)
* Insight humano crítico: El usuario insistió en probar localmente antes de subir Error 8 : Con script de prueba local, se identificó el modelo disponible real: gemini-3.8-flash
* Pero al probar, dio  Timeout  (problema de red local, no de API)
* Probó con gemini-flash-latest:  Error 503 (high demand) Error 9 : En Render, con gemini-flash-latest:
* Errores 503 persistentes + timeouts de hasta 266 segundos
* Decisión final:  Migrar a Groq  con modelo llama-3.1-70b-versatile Error 10 (final) : 400 - The model 'llama-3.1-70b-versatile' has been decommissioned
* Modelo de Groq también depreciado
* (Este error queda pendiente de resolver al cierre de esta documentación)

Qué se hizo con IA

* Script de prueba local  (test_gemini.py): Permite probar la API Key sin necesidad de desplegar a Render, evitando ciclos lentos de feedback.
* Detección automática de modelos disponibles : La IA implementó una función que lista los modelos disponibles con la API Key del usuario:

def obtener_modelo_disponible():
    url = f"https://generativelanguage.googleapis.com/v1beta/models?key={GEMINI_API_KEY}"
    response = requests.get(url, timeout=10)
    modelos = response.json().get("models", [])
    modelos_validos = [m["name"].replace("models/", "") for m in modelos if "generateContent" in m.get("supportedGenerationMethods", [])]
    # Buscar el primer flash disponible
    for modelo in modelos_validos:
        if "flash" in modelo.lower():
            return modelo



* Migración a Groq  con librería openai (compatible):

client = OpenAI(
    api_key=os.getenv("GROQ_API_KEY"),
    base_url="https://api.groq.com/openai/v1"
)
# Llama 3 con JSON forzado
response = client.chat.completions.create(
    model="llama-3.1-70b-versatile",
    messages=[...],
    response_format={"type": "json_object"}
)



Alucinaciones detectadas

1. Afirmación incorrecta sobre API Key : La IA afirmó que las claves de Gemini "SIEMPRE empiezan con AIza", pero Google cambió el formato y la clave AQ. del usuario era perfectamente válida.
2. Recomendaciones prematuras de modelos : La IA recomendó nombres de modelos (gemini-1.5-flash, gemini-2.0-flash, gemini-2.5-flash) sin verificar si estaban disponibles para claves nuevas.
3. URL con espacio en blanco : En un momento se copió una URL con un espacio (https://uuhejjfivuwp hsahpqhf.supabase.co) que el usuario tuvo que detectar.
4. Afirmación de "clave inválida" : Cuando la clave AQ. funcionaba perfectamente para listar modelos, la IA insistió en que era inválida.
5. Sobre-ingeniería de soluciones : Creación de endpoints separados cuando el usuario pedía uno unificado.

Insight humano crítico

"Hagamos una prueba directa en python hasta que sirva porque recargar todo el proyecto cada que hay que probarlo es un dolor" Esta solicitud del usuario fue  decisiva : permitió identificar que el problema era de red local (timeout) y no de código o API Key, ahorrando horas de deploys innecesarios a Render.

Lección final

La migración de IA local → cloud es un proceso que:

1. Requiere probar localmente antes de desplegar (ciclo de feedback rápido)
2. Está sujeto a la inestabilidad de los nombres de modelos (Google los deprecia rápidamente)
3. Puede requerir migrar entre proveedores (Gemini → Groq → otro) según disponibilidad
4. Necesita mecanismos de detección automática en lugar de nombres hardcodeados

4. Estadísticas Finales de la Parte 10

Interacciones con IA

* Total de mensajes del usuario documentados:  ~40
* Prompts significativos:  ~30
* Respuestas extensas de la IA:  ~35

Errores corregidos

* Routing frontend:  4
* Visualización de bandeja:  1
* Backend archivos/storage:  2
* SQLAlchemy/mapeo:  5  (constraint FK, mapper, atributos, minúsculas, relación inversa)
* Frontend service/headers:  2
* Endpoints/backend asignación:  3
* IA (Ollama → Gemini → Groq):  10
* Total: 27 errores corregidos

Alucinaciones detectadas

* API Key formato AIza: 1
* Modelos Gemini disponibles: 3
* URL con espacio: 1
* Total: 5 alucinaciones

Archivos afectados

* Frontend : App.jsx, BandejaDeCompletitud.jsx, propuestaService.js, comiteTecnicoService.js, AsignarEvaluadorModal.jsx (nuevo)
* Backend : archivos.py, asignacion.py (nuevo), asignaciones_comite.py (nuevo), comite_tecnico.py, ia_service.py
* Infraestructura : Tabla asignacionescomite (nueva en Supabase), estado "En Subsanación" (nuevo), requirements.txt (múltiples actualizaciones)
* Scripts auxiliares : test_gemini.py, test_gemini_v2.py, test_gemini_v3.py, generar_formulario_real.py
* Total: 15+ archivos modificados/creados

5. Lecciones Aprendidas

5.1 Sobre el despliegue en la nube

1. El entorno local no es el de producción : Los problemas que no aparecen en local (CORS, dependencias faltantes, red local bloqueando DNS) explotan en producción.
2. Los nombres de modelos de IA son volátiles : Google deprecia modelos semanalmente. Implementar detección automática en lugar de nombres hardcodeados es crítico.
3. Probar localmente antes de desplegar : El insight del usuario de crear scripts de prueba aislados (test_gemini.py) ahorró horas de deploys lentos a Render.
4. CORS falso es un síntoma : Cuando el backend falla con 500, el navegador reporta falsamente CORS. El error real está en los logs del backend.

5.2 Sobre SQLAlchemy y PostgreSQL

1. PostgreSQL convierte columnas a minúsculas : A menos que se entrecomillen, los nombres CamelCase se convierten a minúsculas. El mapeo explícito Column("nombreminuscula", ...) es obligatorio.
2. Las relaciones inversas requieren back_populates en ambos lados : Si una relación falla al configurarse, eliminar la relación inversa suele ser la solución más rápida.
3. getattr con fallback evita AttributeError : Cuando se accede a atributos de modelos relacionados que pueden tener nombres distintos, getattr(obj, 'nombreEsperado', 'fallback') evita crashes.

5.3 Sobre el control humano

1. El usuario debe cuestionar las afirmaciones de la IA : Cuando la IA dijo "ambas versiones son idénticas", el usuario objetó con  "Si son iguales porque uno tiene mas lineas" , revelando diferencias estructurales importantes.
2. El usuario debe exigir simplicidad : Cuando la IA creó endpoints separados innecesariamente, el usuario exigió uno unificado:  "Pero propuestas asignadas debe funcionar tanto para el evaluador como para el asistente" .
3. El usuario debe proponer enfoques alternativos : La sugerencia de  "Hagamos una prueba directa en python"  fue decisiva para resolver el problema de la IA.

5.4 Sobre la documentación de IA

1. La IA debe pedir disculpas cuando se equivoca : Tras múltiples iteraciones fallidas con modelos de Gemini, la IA reconoció:  "Tienes razón en estar molesto, y te pido una disculpa sincera" .
2. La honestidad sobre limitaciones es crítica : La IA debe admitir cuando no conoce algo (ej. formato de API Key) en lugar de afirmar reglas que ya no aplican.
3. Las soluciones robustas requieren iteración : La migración Ollama → Gemini → Groq no fue un fallo de la IA, sino el proceso natural de encontrar el proveedor adecuado para las restricciones del proyecto.

6. Conclusión

Esta décima parte del proyecto documenta la fase más desafiante del desarrollo:  resolver problemas que solo aparecen en producción , donde el ciclo de deploy-feedback-fix es lento (5-10 minutos por iteración en Render). Las lecciones más importantes son:

1. La IA es excelente para diagnóstico , pero requiere supervisión humana rigurosa cuando se trata de afirmaciones sobre configuración externa (nombres de modelos, formatos de API Key, disponibilidad de servicios).
2. La iteración local es esencial : Crear scripts de prueba aislados (test_gemini.py, test_gemini_v3.py) permitió resolver en minutos lo que habría tomado horas con deploys a Render.
3. La arquitectura de módulos debe ser inteligente : El endpoint único de propuestas asignadas que detecta el rol automáticamente demostró que la sobre-ingeniería (múltiples endpoints) suele ser peor que la abstracción correcta.
4. La migración entre proveedores de IA es inevitable : Lo que empieza con Ollama local puede terminar en Groq en la nube. El código debe diseñarse para facilitar estos cambios (abstracción del cliente de IA). El proyecto quedó con:

* ✅ Frontend con rutas corregidas y catch-all inteligente
* ✅ Bandeja de completitud mostrando correctamente documentos faltantes/presentes
* ✅ Migración de almacenamiento unificada en Supabase Storage
* ✅ Módulo completo de asignación de evaluadores (tabla, ORM, endpoints, frontend)
* ✅ Endpoint inteligente que adapta respuestas según rol del usuario
* ✅ Script de prueba local para verificar APIs antes de desplegar
* ⚠️ IA de análisis en proceso de migración final (Gemini fallando por deprecación de modelos, Groq con modelo decommissionado)

Documento generado:  Diciembre 2026  Versión:  10.0 (Correcciones tras Migración a la Nube y Módulo de Asignación de Evaluadores)  Complementa:

* Partes 1-9 (Documentación anterior)

Capítulo 4: Implementación de la Rúbrica Oficial en Excel (openpyxl) y Refinamientos

1. Introducción

Esta parte documenta la implementación completa de la funcionalidad de  descarga y carga de la rúbrica oficial en formato Excel , que permite a los evaluadores trabajar offline y sincronizar sus evaluaciones con el sistema. El proceso fue particularmente desafiante porque requirió migrar la generación del Excel del frontend (JavaScript) al backend (Python) debido a limitaciones técnicas de las librerías disponibles en el navegador. Adicionalmente, se documentan refinamientos finales: eliminación de emojis por iconos SVG profesionales, soporte de alto contraste en componentes de la rúbrica, y el diagnóstico de un problema crítico donde los documentos no se guardaban en SeaweedFS porque el frontend nunca llamaba a la API de subida.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
101	Implementación inicial Excel con xlsx (frontend)	Alto (código completo)	1 (sin formato oficial)
102	Migración a exceljs con formato profesional	Alto (celdas combinadas, colores)	1 (sin dropdowns)
103	Fix: Agregar dropdowns (DataValidation)	Medio (importación)	1 (dropdowns faltantes)
104	Fix: Fórmulas no recalculan en navegador	Alto (diagnóstico)	1 (exceljs browser limitation)
105	Migración definitiva a openpyxl (backend Python)	Total (reescritura)	1 (fórmulas reales)
106	Fix: Endpoint 500 (datos inventados de BD)	Alto (corrección schema)	1 (uso de schema real)
107	Fix: Faltaba endpoint en frontend service + requirements	Medio (integración)	2 (service method, pip install)
108	Fix: api is not defined en RubricaDigital	Bajo (cambio de import)	1 (usar service en lugar de api directo)
109	Fix: Error 500 (endpoint con TODOs hardcodeados)	Alto (reescritura endpoint)	1 (usar rubricas_data.py real)
110	Fix: Cálculo de peso de sección incorrecto (2.0 vs 0.20)	Alto (matemática escala 0-1)	1 (normalización /10)
111	Fix: NaN% en calificación al cargar Excel	Medio (validación parseFloat)	1 (NaN propagation)
112	Fix: Validación demasiado estricta (0 criterios válidos)	Alto (flexibilización)	1 (aceptar 0-10 + derivar de nivel)
113	Eliminación de emojis → iconos SVG profesionales	Alto (7 componentes icono)	0 (mejora visual)
114	Soporte alto contraste en RubricaDigital, PanelDocumentos, AnalisisIA	Alto (CSS específico)	0 (mejora accesibilidad)
115	Diagnóstico: Documentos no se guardan en SeaweedFS	Alto (análisis causa raíz)	1 (frontend no llamaba API)

Estadísticas adicionales:

* Errores corregidos:  13
* Alucinaciones detectadas:  3  (datos inventados de BD, endpoint con TODOs, validación excesivamente estricta)
* Archivos creados/modificados:  8+
* Migración de tecnología: exceljs (JS) → openpyxl (Python)

3. Detalle por Etapa

ETAPA 101: Implementación Inicial Excel con xlsx (Frontend)

Contexto

Tras implementar el Visor Universal de Documentos (Parte 12), el siguiente feature pendiente era la capacidad de descargar la rúbrica en Excel, llenarla offline y subirla de vuelta.

Qué se hizo con IA

* Plan de implementación en 4 pasos :
  1. Botón para descargar la rúbrica en Excel
  2. Botón para cargar el Excel completado
  3. Validaciones de integridad de datos
  4. Confirmación antes de sobrescribir
* Generador inicial usando xlsx (SheetJS) :
  * Estructura básica con columnas: Sección, Criterio, Peso, Puntaje, Nivel, Justificación
  * Sin formato profesional (tabla plana tipo CSV)
  * Sin dropdowns ni celdas combinadas

Prompts representativos

"Ok crees que ahora podemos hacer lo otro de que se pueda llenar la rubrica cargando el excel prerellenado"

ETAPA 102: Migración a exceljs con Formato Profesional

Contexto

El usuario indicó que el Excel debía verse  exactamente igual al oficial institucional , con celdas combinadas, colores institucionales y listas desplegables. "Te pediria que si es posible que fuera exactamente esa ya que es un documento oficial. Y no seria bueno que se pierda el formato tanto"

Qué se hizo con IA

* Instalación de exceljs y file-saver  (reemplazando xlsx que no soporta estilos en su versión gratuita)
* Generador oficial con formato profesional :
  * Celdas combinadas en encabezados (ws.mergeCells('A1:I1'))
  * Colores institucionales TEC (azul 002855, azul claro E6F0FA)
  * Bordes en todas las celdas
  * Ajuste automático de anchos de columna
  * Altura de fila configurable (row.height = 80)
  * Wrap text para descripciones largas
* Estructura completa del Excel oficial :
  * Encabezado institucional (título, convocatoria, fecha)
  * Advertencia de requisitos obligatorios (⛔)
  * Tabla de referencia de puntajes
  * Encabezados de columna (9 columnas)
  * Secciones con título y peso
  * Criterios con descripciones de 4 niveles
  * Subtotales por sección
  * Calificación final
  * Sección 8: Productos Académicos
  * Espacios para firmas

ETAPA 103: Fix: Agregar Dropdowns (DataValidation)

Contexto

El Excel generado no tenía listas desplegables en la columna "Nivel (seleccione)", por lo que el evaluador tenía que escribir manualmente "Deficiente", "Regular", etc.

Qué se hizo con IA

* Importación de DataValidation  desde openpyxl
* Creación del dropdown :

dv_nivel = DataValidation(
    type="list",
    formula1='"Deficiente,Regular,Bueno,Excelente"',
    allow_blank=True
)
ws.add_data_validation(dv_nivel)



* Aplicación a cada celda  de la columna G con dv_nivel.add(nivel_cell)

Resultado

Al abrir el Excel, la columna G muestra un dropdown real con las 4 opciones, evitando errores de tipeo.

ETAPA 104: Fix: Fórmulas No Recalculan en Navegador

Contexto

"Sigue sin calcularlos" Las fórmulas escritas con exceljs en el navegador no se recalculaban al abrir el archivo en Excel.

Qué se hizo con IA

* Diagnóstico : exceljs en el navegador no puede escribir el flag fullCalcOnLoad que Excel necesita para forzar el recálculo al abrir. Las fórmulas se escriben en el XML pero Excel las ignora.
* Intento 1 : Valores estáticos calculados en JavaScript → funcionaban pero no se actualizaban al cambiar un nivel manualmente.
* Intento 2 : Fórmulas con {formula, result: null} → Excel no las recalculaba.

Alucinación detectada

La IA inicialmente afirmó que exceljs podía escribir fórmulas que Excel recalcularía, pero esto solo funciona en Node.js, no en el navegador.

ETAPA 105: Migración Definitiva a openpyxl (Backend Python)

Contexto

"Nop tan poco sirvio. No se que hacer" Tras múltiples intentos fallidos con exceljs en el frontend, la solución definitiva fue migrar la generación del Excel al backend usando openpyxl.

Qué se hizo con IA

* Instalación de openpyxl  en el backend:

pip install openpyxl



* Creación de src/services/rubrica_excel_generator.py  con:
  * Fórmulas reales de Excel (=IF(G11="Deficiente",0,...))
  * SUMPRODUCT para subtotales ponderados
  * SUM para calificación final
  * fullCalcOnLoad = True para forzar recálculo al abrir
  * Formato condicional (verde si ≥ 0.70, rojo si < 0.70)
  * Dropdowns con DataValidation
  * Sección completa de Productos Académicos
  * Fórmula =MAX(1,CEILING(C10/10,1)) para calcular mínimo de productos
  * Fórmula =IF(C{cantidad_row}>=C{minimo_row},"✓ CUMPLE","✗ NO CUMPLE") para verificación
  * Fórmula =IF(AND(G{calificacion_row}>=0.7,...),"RECOMENDADA","NO RECOMENDADA") para dictamen
  * Espacios para firmas
* Endpoint en FastAPI  que genera y devuelve el Excel como StreamingResponse

Lección

openpyxl en Python es el estándar de la industria para generar Excel con fórmulas reales. exceljs en el navegador tiene limitaciones técnicas que no se pueden superar.

ETAPA 106: Fix: Endpoint 500 (Datos Inventados de BD)

Contexto

"Es que me las diste incompletas eso fue" El endpoint del backend tenía datos hardcodeados y TODOs en lugar de usar el schema real de la base de datos.

Alucinación detectada

La IA inventó nombres de columnas que no existían en el schema:

* propuesta.tipoRubrica (no existe, la modalidad está en tabla Modalidades)
* propuesta.horasSemanales (no existe, las horas están en IntegrantesEquipoPropuesta)
* propuesta.cantidadProductos (no existe, los productos están en ProductosAcademicos)
* propuesta.tiposProductos (no existe)
* EvaluacionDetalle (la tabla real es DetalleEvaluacion)

Qué se hizo con IA

* Usuario compartió el schema completo de la BD  (script SQL completo)
* Endpoint reescrito  usando JOINs reales:
  * Modalidades para obtener la modalidad
  * IntegrantesEquipoPropuesta con SUM(horasSemanales) para horas totales
  * ProductosAcademicos JOIN TiposProductosAcademicos para productos
  * DetalleEvaluacion JOIN Evaluaciones para evaluaciones previas
  * Derivación del nivel desde puntajeObtenido (0→Deficiente, 6→Regular, 8→Bueno, 10→Excelente)

Lección

La IA  nunca debe inventar nombres de columnas . Debe pedir explícitamente el schema de la BD o el archivo de modelos antes de escribir código que interactúa con la base de datos.

ETAPA 107: Fix: Faltaba Endpoint en Frontend Service + Requirements

Contexto

"Faltan dos cosas, la declaracion del endpoint en el api del frontend para que lo pueda leer y segundo agregar la libreria al requirements"

Qué se hizo con IA

* Frontend : Agregar método al service:

descargarRubricaExcel: (propuestaId) => 
  api.get(`/api/comite-tecnico/evaluador/${propuestaId}/rubrica/excel`, {
    responseType: 'blob'
  }),



* Backend : Agregar openpyxl==3.1.2 al requirements.txt

ETAPA 108: Fix: api is not defined en RubricaDigital

Contexto

Error: ReferenceError: api is not defined

Causa

La función handleDescargarOficial usaba api.get(...) directamente, pero api no estaba importado en RubricaDigital.jsx.

Solución

Reemplazar api.get(...) por comiteTecnicoService.descargarRubricaExcel(...) que ya estaba importado.

ETAPA 109: Fix: Error 500 (Endpoint con TODOs Hardcodeados)

Contexto

"Error al descargar Excel: AxiosError: Request failed with status code 500"

Qué se hizo con IA

* Usuario compartió rubricas_data.py  completo (las 3 rúbricas oficiales con 60 criterios)
* Endpoint reescrito  usando:
  * obtener_rubrica(tipo_modalidad) desde rubricas_data.py
  * calcular_minimo_productos(tipo_modalidad, horas_totales)
  * Mapeo correcto: Modalidades.nombreModalidad → claves de rubricas_data.py

ETAPA 110: Fix: Cálculo de Peso de Sección Incorrecto

Contexto

"Creo que el peso de la seccion esta mal calculado porque le estas poniendo 2.0 en lugar de 20"

Causa

La fórmula (Promedio de 10) * 20% = 2.0 producía un total máximo de 10.0 en lugar de 1.0.

Solución

Normalizar la escala de 0-10 a 0-1 dividiendo entre 10:

# ANTES (incorrecto):
formula = f"=SUMPRODUCT(H{start}:H{end},B{start}:B{end})/SUM(B{start}:B{end})*({peso}/100)"
# Resultado: 2.0 para una sección del 20% con puntaje perfecto

# DESPUÉS (correcto):
formula = f"=(SUMPRODUCT(H{start}:H{end},B{start}:B{end})/SUM(B{start}:B{end})/10)*({peso}/100)"
# Resultado: 0.20 para una sección del 20% con puntaje perfecto
# Total máximo: 1.00 (que es el 100%)



ETAPA 111: Fix: NaN% en Calificación al Cargar Excel

Contexto

Al cargar un Excel, la calificación mostraba NaN% en lugar de un número.

Causa

Los valores de puntaje podían venir como strings o undefined desde el Excel, y al hacer operaciones matemáticas, JavaScript devolvía NaN.

Solución

Validación estricta con parseFloat y isNaN:

const puntajeNum = parseFloat(ev.puntaje);
if (!isNaN(puntajeNum)) {
  sub += (puntajeNum / 10) * c.peso;
  peso += c.peso;
}



ETAPA 112: Fix: Validación Demasiado Estricta

Contexto

"Dice que 0 criterios validos cuando la primera vez permitio los 22"

Causa

La validación solo aceptaba puntajes exactamente iguales a 0, 6, 8 o 10. Si el Excel tenía fórmulas sin calcular o valores ligeramente diferentes, todos los criterios eran rechazados.

Solución

1. Aceptar cualquier número entre 0 y 10  (no solo 0, 6, 8, 10)
2. Derivar puntaje del nivel  si existe (Deficiente→0, Regular→6, Bueno→8, Excelente→10)
3. Mensaje claro : "Se encontraron X de Y criterios válidos"

ETAPA 113: Eliminación de Emojis → Iconos SVG Profesionales

Contexto

"Puedes eliminar los emojis y reemplazarlos por iconos normales"

Qué se hizo con IA

* Creación de 7 componentes de iconos SVG :
  * IconDownload (flecha hacia abajo)
  * IconUpload (flecha hacia arriba)
  * IconAlert (círculo con signo de exclamación)
  * IconBook (libro)
  * IconClipboard (portapapeles)
  * IconCheck (check mark)
  * IconCross (X)
* Reemplazo completo  en:
  * RubricaDigital.jsx: Botones de Excel, sidebar, badges, estados
  * PanelDocumentos.jsx: Botones Ver/Descargar, cerrar modal
  * AnalisisIA.jsx: Botón analizar, progreso, error, aplicar

Ventajas de SVG sobre emojis

1. Escalables : Se ajustan al tamaño del texto
2. Color dinámico : Usan currentColor y se adaptan al contexto
3. Accesibles : Pueden tener aria-hidden="true"
4. Consistentes : Se ven igual en todos los sistemas operativos
5. Profesionales : Apariencia corporativa institucional

ETAPA 114: Soporte Alto Contraste en Componentes de Rúbrica

Qué se hizo con IA

* Bloques <style> inyectados  en cada componente con reglas específicas para .high-contrast-mode: RubricaDigital.jsx :
* Botones Excel: fondo negro, texto blanco, borde blanco
* Badge "Obligatorio": amarillo sobre negro
* Estados CUMPLE/NO CUMPLE: verde/rojo puro
* Tarjetas de nivel seleccionadas: borde amarillo grueso
* Caja de calificación final: borde verde/rojo según resultado
* Items del sidebar activos: amarillo sobre negro PanelDocumentos.jsx :
* Botones Ver/Descargar: fondo negro, texto blanco
* Modal overlay: más oscuro (95% opacidad)
* Items de documento: fondo negro, borde blanco
* Nombres de archivo: blanco/gris claro AnalisisIA.jsx :
* Contenedor: fondo negro, borde blanco
* Botón analizar: negro con borde blanco
* Botón aplicar: negro con borde verde
* Tarjetas de sugerencias: fondo negro
* Caja de error: fondo negro con borde rojo
* Texto de progreso: amarillo

ETAPA 115: Diagnóstico: Documentos No Se Guardan en SeaweedFS

Contexto

"Ok ahora ocupo revisar una cosa de porque no se estan generando los documentos que se deben guardar en seaweed al crear una propuesta"

Qué se hizo con IA

* Análisis de causa raíz : El frontend nunca llamaba a la API de subida de archivos. En FormularioProyecto.jsx, cuando el usuario seleccionaba un archivo, el código solo guardaba el nombre y tamaño en el estado local (setArchivoPlanRiesgos), pero  nunca ejecutaba la subida real  a SeaweedFS.
* Confirmación : El endpoint /api/propuestas/{propuesta_id}/archivos SÍ existía y funcionaba correctamente en el backend (archivos.py), pero nadie lo llamaba desde el frontend.
* Solución propuesta :
  1. Guardar el objeto File completo (no solo metadatos)
  2. Llamar a propuestaService.subirDocumentoFormulario() al guardar

Lección

Un endpoint puede estar perfectamente implementado en el backend, pero si el frontend nunca lo invoca, la funcionalidad no existe para el usuario. El diagnóstico de "por qué no funciona X" debe siempre verificar ambos extremos: frontend (¿llama a la API?) y backend (¿la API funciona?).

4. Estadísticas Finales de la Parte 13

Interacciones con IA

* Total de mensajes del usuario documentados:  ~35
* Prompts significativos:  ~30
* Respuestas extensas de la IA:  ~35

Errores corregidos

* Excel sin formato:  1  (xlsx → exceljs → openpyxl)
* Fórmulas no recalculan:  1  (migración a backend)
* Endpoint 500:  2  (datos inventados, TODOs hardcodeados)
* Service method faltante:  1
* api is not defined:  1
* Cálculo de escala incorrecto:  1  (2.0 vs 0.20)
* NaN en calificación:  1
* Validación estricta:  1
* Dropdowns faltantes:  1
* Documentos no se guardan:  1
* Total: 13 errores corregidos

Alucinaciones detectadas

* Datos de BD inventados: 1
* Endpoint con TODOs: 1
* Validación excesivamente estricta: 1
* Total: 3 alucinaciones

Archivos afectados

* Backend :
  * src/services/rubrica_excel_generator.py (nuevo, openpyxl)
  * src/api/routers/comite_tecnico.py (endpoint nuevo)
  * requirements.txt (openpyxl)
* Frontend :
  * src/pages/comiteTecnico/RubricaDigital.jsx (botones Excel, iconos SVG, alto contraste)
  * src/components/PanelDocumentos.jsx (iconos SVG, alto contraste)
  * src/components/AnalisisIA.jsx (iconos SVG, alto contraste)
  * src/services/comiteTecnicoService.js (método descargarRubricaExcel)
* Total: 7+ archivos

Librerías instaladas

* Backend: openpyxl==3.1.2
* Frontend: exceljs, file-saver (intentados pero reemplazados por backend)

5. Lecciones Aprendidas

5.1 Sobre generación de Excel con fórmulas

1. exceljs en el navegador no puede escribir fórmulas que Excel recalcule : Falta el flag fullCalcOnLoad. La solución es generar el Excel en el backend con openpyxl.
2. openpyxl es el estándar de la industria : Soporta fórmulas reales, formato condicional, validaciones de datos (dropdowns), celdas combinadas, colores, y fullCalcOnLoad = True.
3. La escala debe normalizarse : Si los puntajes son 0-10 pero la calificación final debe ser 0-1, hay que dividir entre 10 antes de aplicar el peso.

5.2 Sobre el schema de la base de datos

1. La IA nunca debe inventar nombres de columnas : Debe pedir explícitamente el schema o los modelos antes de escribir código que interactúa con la BD.
2. Las relaciones entre tablas importan : Las horas semanaales no están en Propuestas, están en IntegrantesEquipoPropuesta. Los productos no están en Propuestas, están en ProductosAcademicos. La modalidad no está en Propuestas, está en Modalidades.
3. El nivel se deriva del puntaje : Si la tabla no tiene columna nivel, se puede derivar: 0→Deficiente, 6→Regular, 8→Bueno, 10→Excelente.

5.3 Sobre validación de datos importados

1. La validación no debe ser demasiado estricta : Si solo se aceptan valores exactamente iguales a 0, 6, 8, 10, cualquier variación (fórmulas sin calcular, strings) será rechazada.
2. Derivar de múltiples fuentes : Si el nivel está seleccionado, usar el puntaje correspondiente. Si el puntaje está escrito, validar que esté entre 0 y 10.
3. Mensaje claro al usuario : "Se encontraron X de Y criterios válidos" es más útil que "0 criterios válidos".

5.4 Sobre iconos vs emojis

1. Los emojis no son profesionales : Se ven diferentes en cada sistema operativo, no escalan bien, y pueden no estar disponibles.
2. Los SVG son el estándar : Escalables, color dinámico con currentColor, accesibles con aria-hidden, y consistentes en todas las plataformas.
3. El alto contraste funciona mejor con SVG : Los colores de los SVG se adaptan automáticamente al modo alto contraste porque usan currentColor.

5.5 Sobre diagnóstico de problemas

1. Verificar ambos extremos : Un endpoint puede funcionar perfectamente en el backend, pero si el frontend nunca lo llama, la funcionalidad no existe.
2. Seguir el flujo completo : Usuario → Frontend → API → Backend → BD → Storage. Si algo no funciona en cualquier punto de la cadena, el usuario lo percibe.
3. No asumir que el problema está en un solo lado : El problema de "documentos no se guardan" no era de SeaweedFS ni del backend, era del frontend que no llamaba la API.

6. Conclusión

Esta decimotercera parte documenta la fase más técnica del proyecto, donde la IA demostró:

Fortalezas

1. Generación de código completo : El generador de Excel con openpyxl es un componente complejo de ~400 líneas que incluye fórmulas, formato condicional, dropdowns y estructura completa del documento oficial.
2. Diagnóstico sistemático : Identificación paso a paso de por qué las fórmulas no funcionaban, por qué el endpoint fallaba, y por qué los documentos no se guardaban.
3. Adaptación a feedback : Migración de frontend a backend tras detectar limitaciones técnicas, ajuste de validación tras detectar exceso de rigor.

Debilidades

1. Invención de datos : La IA inventó nombres de columnas de BD que no existían, causando errores 500.
2. Validación excesivamente estricta : La primera versión del parser rechazaba todos los criterios porque solo aceptaba valores exactos.
3. No verificar el flujo completo : El problema de "documentos no se guardan" requirió que el usuario lo diagnosticara, no que la IA lo detectara proactivamente. El proyecto quedó con:

* Excel oficial descargable con fórmulas reales, dropdowns y formato institucional
* Carga de Excel completado que pre-llena la rúbrica digital
* Cálculo correcto en escala 0-1
* Iconos SVG profesionales (sin emojis)
* Soporte de alto contraste en todos los componentes de la rúbrica
* Diagnóstico del problema de documentos no guardados en SeaweedFS
* Pendiente: Conectar la subida de archivos en FormularioProyecto.jsx

Cobertura de features

* Descargar rúbrica Excel oficial : Implementado con openpyxl en backend
* Cargar rúbrica Excel completado : Implementado con parser en frontend
* Subir documentos a SeaweedFS : Diagnóstico completo, fix pendiente de implementar
