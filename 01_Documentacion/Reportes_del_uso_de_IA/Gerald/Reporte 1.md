Reporte 1: Marco General, Análisis de Requisitos y Módulo de Administración (Core)

Este volumen documenta la fase conceptual, arquitectónica e inicial del Sistema de Gestión de Propuestas de Investigación (SGPI - Fondos VIE 2027) del Instituto Tecnológico de Costa Rica (TEC). Integra de forma exhaustiva la declaración de transparencia sobre el uso supervisado de Inteligencia Artificial generativa, el análisis de requisitos y personas/roles institucionales, la definición del entorno de desarrollo backend/frontend, y la trazabilidad técnica completa del Módulo 5 (Administración del Sistema y Autenticación), conservando todos los endpoints REST, esquemas de modelos SQLAlchemy, servicios Axios de React y registros de auditoría de prompts.

Capítulo 1: Declaración de Transparencia, Análisis y Diseño de Requisitos

1. Declaración de Transparencia

Este documento describe, de manera honesta y trazable, el uso de herramientas de  Inteligencia Artificial generativa  durante el desarrollo del proyecto SGPI-Fondos-VIE. La IA se utilizó como  asistente metodológico y de productividad , nunca como tomadora de decisiones. Todas las decisiones de diseño, arquitectura y contenido fueron validadas y refrendadas por el equipo humano. El proyecto utilizó principalmente dos tipos de IA:

1. Asistente conversacional basado en LLM  (durante todo el proyecto)
2. IA de Figma (Make Designs)  (durante la etapa de prototipado visual)

2. Resumen Ejecutivo

El proyecto se desarrolló en  6 grandes etapas , en cada una de las cuales el uso de IA tuvo un propósito, intensidad y nivel de validación diferente:

#	Etapa	Duración aprox.	Nivel de uso IA	Control humano
1	Arquitectura de Información (Análisis de Personas)	~15% del chat	Alto (análisis y redacción)	Muy alto (auditorías línea por línea)
2	Análisis Competitivo	~3% del chat	Bajo (evaluación)	Alto (hecho por Nahomy)
3	Prototipo en Figma + Design System	~10% del chat	Medio (orientación + IA Figma)	Alto (diseño manual)
4	Estructura del repositorio y Git	~2% del chat	Medio (generación de comandos)	Alto (decisión del equipo)
5	Base de Datos (PostgreSQL + Docker)	~5% del chat	Alto (diseño de esquema + seed data)	Alto (corrección de alucinaciones)
6	Prototipo funcional (estructura de directorios)	~65% del chat	Medio (estructura y README)	Alto (criterio del equipo)

Total de interacciones registradas:  ~1,749 prompts del usuario a lo largo del proyecto.

3. Uso de IA por Etapa

ETAPA 1: Arquitectura de Información (Análisis de Personas)

Esta fue la etapa más extensa e intensiva en uso de IA, y donde se detectaron y corrigieron la mayor cantidad de alucinaciones.

3.1.1 Qué se hizo con IA

* Análisis comprensivo de documentos institucionales:  Se procesaron los 7 documentos oficiales del TEC (Disposiciones Fondos VIE 2027, Rúbricas de Evaluación, Form-04, Form-05, Form-06, Form-07, Form-08) y los apuntes de clase para extraer actores, reglas de negocio y requisitos formales.
* Construcción iterativa de perfiles de usuario:  Se generaron múltiples versiones de los perfiles prototípicos, pasando de 6 perfiles iniciales a 13 perfiles finales con subdivisiones operativas.
* Auditorías de rigor documental:  Se solicitaron verificaciones cruzadas entre cada afirmación del análisis y su fuente documental exacta (sección, página,Disposition number).
* Estructuración de matrices de necesidades:  Se construyeron 3 tablas cruzando 13 perfiles con necesidades funcionales del sistema.
* Redacción de la reflexión final sobre Arquitectura de Información.

3.1.2 Prompts representativos utilizados

"Mi profesor indico que para este avance debemos empezar con el analisis de lo existente. Analisis de personas, analisis competitivo, inventario de contenidos." "No desarrolles el analisis aun esperate a tener la informacion completa pues si no podrias omitir cosas." "Quisiera analizar el perfil de la persona uno, siento que hay cosas que no estan especificadas en los documentos y que tu las estas agregando." "Ahora hagamos de nuevo la revision persona por persona para verificar que la informacion es sacada de los documentos sin inferencias." "Estas seguro que todo esto esta realmente basado en los documentos del proyecto." "Ok revisa nuevamente los documentos y mira si la matriz de necesidades no le falta nada revisa que cada etapa del proceso este documentada basado en toda la informacion que te di." "Ok ahora si con los 13 roles, revisa cada documento y mira que todo este cubierto cada cosa necesidad y dato necesario."

3.1.3 Alucinaciones detectadas y corregidas

Durante esta etapa se detectaron  al menos 3 tipos de alucinaciones  que fueron corregidas por el equipo:

1. Asumir contexto de proyectos anteriores:  En los primeros mensajes, la IA asumió que el proyecto trataba sobre un "sistema de mantenimiento de equipos" basándose en historiales anteriores. El usuario corrigió explícitamente:  "Ese no es mi proyecto aun no te he dado informacion de este" .
2. Inferencias emocionales no documentadas:  Frases como "cruzar manualmente bases de datos" o "miedo a que sea rechazada" eran inferencias sobre el estado emocional de los usuarios. Se transformaron en "riesgos documentados de no cumplimiento" con cita directa a la sección normativa correspondiente.
3. Datos sin respaldo documental:  En iteraciones iniciales se incluyeron fechas exactas (28 de setiembre), porcentajes de rúbricas (6%, 7%) y menciones a TRL que no estaban en los fragmentos de texto proporcionados. Se eliminaron o se confirmaron contra el documento fuente.

3.1.4 Validación humana

* Auditoría línea por línea:  Cada afirmación de cada perfil fue contrastada manualmente contra el documento fuente original (Disposiciones, Form-04, Rúbricas).
* Incorporación de retroalimentación del profesor:  La subdivisión de roles (Asistente, Coordinador, 3 Profesores Evaluadores dentro del Comité Técnico; Asistente, Consejo de Profesores, Dirección dentro del Consejo de Escuela; Gestora, CIE, Dirección dentro de la VIE) se incorporó tras indicación directa del profesor, no por sugerencia de la IA.
* Decisión de agrupamiento:  El criterio de mantener 6 perfiles principales pero con subdivisiones internas (en lugar de crear 13 perfiles separados) fue decisión del equipo basada en principios de Arquitectura de Información.
* Ajustes de formato:  Múltiples iteraciones para que el formato coincidiera con el ejemplo del profesor (párrafos cortos con Contexto, Objetivo, Frustraciones, en lugar de tablas complejas).

3.1.5 Decisiones exclusivamente humanas

* Qué perfiles crear y cuándo subdividirlos
* Qué formato visual usar (tabla vs párrafo)
* Qué incluir en la matriz de necesidades y qué omitir
* Cuándo aceptar inferencias lógicas de software (ej. notificaciones, guardar borrador) y cuándo rechazarlas

ETAPA 2: Análisis Competitivo

3.2.1 Qué se hizo

Esta etapa fue desarrollada principalmente por la compañera Nahomy, basándose en las presentaciones del profesor. La IA intervino solo como  evaluadora y sugeridora de mejoras .

3.2.2 Qué hizo la IA

* Evaluó el documento elaborado por Nahomy.
* Sugirió 3 mejoras concretas:
  1. Reducir redundancia en la conclusión (3 párrafos decían lo mismo).
  2. Agregar el criterio "Gestión de flujos de aprobación multinivel" a la matriz comparativa.
  3. Ajustar el "valor diferenciador" para que no se centrara solo en accesibilidad (que es estándar de la industria) sino en la especialización normativa exacta del TEC.

3.2.3 Validación humana

* El análisis competitivo sobre InfoReady y Reviewr fue elaborado por Nahomy con base en las diapositivas del profesor.
* La matriz comparativa base fue construida por la estudiante.
* La IA solo agregó criterios y refinó la conclusión.

ETAPA 3: Prototipo en Figma + Design System

Esta etapa combinó dos tipos de IA: el asistente conversacional (para orientación) y la IA nativa de Figma (para generación de componentes).

3.3.1 Uso del asistente conversacional como tutor

Como el equipo nunca había usado Figma, la IA actuó como  tutor paso a paso . Se solicitaron instrucciones detalladas para:

* Crear el primer Frame (F en el teclado, tamaño Desktop 1440x900)
* Cambiar colores de fondo y relleno (usando códigos HEX)
* Ajustar radio de esquina y trazos
* Usar Auto Layout (Shift + A)
* Alinear elementos (Align horizontal/vertical center)
* Crear componentes y variants
* Conectar pantallas en modo Prototipo (arrastrar flechas)
* Medir distancias con la tecla Alt Prompt representativo: "Ok como inicio jamas he usado esta herramienta" "Yo no veo ese cuadradito con la esquina doblada" "Me referia a esa ventana me parece muy simplona, y no estoy seguro que cumpla con todas las reglas de un buen diseño, me refiero a que no se si es lo suficientemente profesional, ademas de cumplir con lo que prometimos de un diseño que tome grandemente en cuenta la accesibilidad en terminos de tamaños de letra y todo."

3.3.2 Construcción del Design System

La IA proporcionó orientación metodológica para construir el Design System en 3 horas, dividido en 11 secciones:

1. Introducción y principios
2. Paleta de colores
3. Tipografía
4. Iconografía
5. Botones (con 4 estados: Default, Hover, Disabled, Focus)
6. Inputs y formularios
7. Badges y estados
8. Cards y contenedores
9. Tablas
10. Navegación (Sidebar + Header)
11. Reglas de espaciado y grid Decisión humana clave:  El equipo decidió incorporar el  libro de marca oficial del TEC  como referencia para los colores y la tipografía, lo que ajustó la paleta inicial sugerida por la IA.

3.3.3 Uso de la IA de Figma (Make Designs)

Durante el diseño de las pantallas del módulo de Vinculación, se utilizó una  estrategia mixta :

1. Trabajo manual:  El usuario creaba el Frame base, el rectángulo contenedor y posicionaba los elementos estructurales.
2. Generación por IA:  Se le daban prompts específicos a la IA de Figma para que generara o modificara componentes individuales (un rectángulo de upload, una tabla con datos reales, un badge de estado). Prompts representativos enviados a la IA de Figma: "Dame el prompt para ese segundo rectangulo." "Pantalla 06: Mis Dictámenes. Hagamoslo misma estrategia dime las partes que hago en Figma manualmente y luego dame el prompt por rectangulo para que la IA lo trabaje." "Recuerda que ya tenemos en el design system esta tabla base dale indicaciones para que la modifique." "Dame el prompt de correcciones para la IA."

3.3.4 Validación humana en Figma

* Verificación de accesibilidad:  Se validó manualmente que los contrastes cumplieran con WCAG 2.1 AA (mínimo 4.5:1 para texto normal).
* Revisión del libro de marca TEC:  Se contrastó la paleta generada contra los colores institucionales oficiales del TEC.
* Revisión iterativa entre compañeros:  El equipo revisaba los diseños de cada uno (ej. Gerald revisó el Dashboard de Nahomy y le dio recomendaciones específicas sobre el sidebar).
* Corrección de datos reales:  El profesor prohibió explícitamente el uso de Lorem Ipsum, por lo que la IA no podía generar texto de relleno. El equipo suministró datos reales del TEC (escuelas, líneas de investigación, nombres de propuestas).

3.3.5 Decisiones exclusivamente humanas

* La paleta de colores final (basada en el libro de marca del TEC)
* La decisión de usar botones transparentes con texto blanco sobre el sidebar azul (vs. la sugerencia inicial de la IA de botones sólidos)
* La estructura visual del sidebar (decisión del equipo, no de la IA)
* Los datos reales mostrados en cada pantalla (títulos de propuestas, IDs, fechas)
* La distribución final de pantallas por módulo

ETAPA 4: Estructura del Repositorio y Git

3.4.1 Qué se hizo con IA

* Generación de comandos bash para crear la estructura de carpetas del proyecto.
* Sugerencia de estructura de directorios basada en proyectos anteriores.
* Generación del comando para inicializar Git y la estructura de un proyecto React. Prompt representativo: "habia un comando que generaba la estructura de carpetas del react solo que antes me dabas pero cual era" "Ok realiza unos ajustes al readme para documentar todo esto y que mis compañeros tengan nocion de la estructura del proyecto."

3.4.2 Validación humana

* El equipo modificó la estructura sugerida para adaptarla a un proyecto anterior propio:  "No pero vamos a mantener los otros 4 carpetas solo que dentro de la de codigo fuente ira todo eso" .
* Se separó la documentación de la base de datos del código fuente de la base de datos (decisión del equipo).

ETAPA 5: Base de Datos (PostgreSQL + Docker)

3.5.1 Qué se hizo con IA

* Diseño del esquema SQL completo:  Generación de scripts SQL para crear todas las tablas del sistema (Usuarios, Propuestas, ObjetivosEspecificos, InformesAvance, PreferenciasAccesibilidad, Escuelas, etc.).
* Generación de seed data (datos semilla):  Creación de inserts realistas para poblar la base de datos con escuelas, líneas de investigación y usuarios de prueba.
* Configuración de Docker y docker-compose:  Generación de archivos Dockerfile, docker-compose.yml y scripts de inicialización.
* Debugging de errores:  Diagnóstico de errores en los logs de PostgreSQL durante el levantamiento del contenedor Docker.

3.5.2 Alucinaciones detectadas y corregidas

Se detectaron  alucinaciones significativas  en la generación de seed data:

1. Códigos de escuelas incorrectos:  La IA generó códigos de escuelas del TEC que no correspondían a los reales. El usuario corrigió:  "De donde los sacaste porque los tienes mal, primero el de compu es IC" .
2. Escuelas inexistentes:  La IA inventó escuelas que no existen en el TEC. El usuario corrigió:  "Hmmm no No existe la escuela de estudios generales ni la mitad de las que pusiste creo que no estas investigando realmente en internet los nombres" . Estas correcciones demuestran el  control humano riguroso  sobre la salida de la IA, especialmente cuando se trataba de datos institucionales reales.

3.5.3 Prompts representativos

"Ok bueno hagamos el primer avance para el proyecto que creo que en orden seria la base de datos." "De donde los sacaste porque los tienes mal, primero el de compu es IC." "Hmmm no No existe la escuela de estudios generales ni la mitad de las que pusiste creo que no estas investigando realmente en internet los nombres." "Ok como ejecutamos la base de datos para ver si hago el commit."

3.5.4 Validación humana

* Verificación manual de los nombres y códigos reales de las escuelas del TEC.
* Corrección de los inserts para que reflejaran las escuelas reales (IC para Ingeniería en Computación, etc.).
* Revisión de los logs de Docker para identificar problemas.
* Pruebas funcionales del levantamiento del contenedor PostgreSQL.

3.5.5 Decisiones exclusivamente humanas

* Qué tablas crear y cómo relacionarlas
* Qué datos semilla incluir (escuelas reales del TEC)
* Cómo estructurar los archivos SQL (separación de schemas, inserts de catálogos, etc.)

ETAPA 6: Backend (Estructura de Directorios)

3.6.1 Qué se hizo con IA

* Diseño de la arquitectura de directorios del backend:  Propuesta inicial de carpetas (api/routers, models, schemas, services).
* Generación del README del backend  para que los compañeros tuvieran la información estructurada.
* Refinamiento iterativo:  Múltiples ajustes a la estructura tras retroalimentación del equipo.

3.6.2 Decisiones clave tomadas por el equipo (no por la IA)

1. Separación por roles:  El usuario decidió que los servicios se separarían por roles (investigador, comité, VIE, etc.) en lugar de por entidades, para facilitar el trabajo paralelo entre los 3 integrantes: "Excelente solo una correccion, separemos los models en archivos independientes ademas de asegurarnos de que los servicios no solo esten separados por objetos de la tabla sino tambien por roles, porque puede ser muy confuso tener 1000 lineas de codigo de propuestas solo para satisfacer las necesidades de todos los roles."
2. Renombrado de carpetas:  El equipo cambió el nombre de "modulos de servicio" a "services" por simplicidad.
3. Servicios genéricos:  Decisión de mantener auth, notificaciones y reportes como servicios genéricos transversales, no atados a un rol específico.
4. Mapeo por los 6 roles principales:  El equipo decidió mapear las carpetas a los 6 roles principales definidos en el Análisis de Personas, no a los 13 perfiles subdivididos.

3.6.3 Prompts representativos

"Ya todo eso esta ahora quiero empezar con el backend de mi sistema y posteriormente con el login y el dashboard principal para que quede la base para mis compañeros." "Pero entonces a ver si entendi porque esquemas y routers no pueden ir en una carpeta llamada api?" "Por eso te pedi que leyeras el documento para que separaras las carpetas en los 6 roles de la seccion de roles identificados y tareas del sistema." "Porque mejor no me das un readme para el backen asi mis compañeros tienen la informacion mas estructurada de esa parte."

3.6.4 Alucinación detectada y corregida

* En una primera versión, la IA mezcló tareas entre módulos (asignó responsabilidades incorrectas a carpetas equivocadas). El usuario corrigió: "Te dije que lo reescribieras basado en el documento por que las tareas estan hechas un desorden entre modulos."

4. Principios Éticos Aplicados

Durante todo el proyecto se siguieron estos principios:

4.1 Transparencia

Se documenta abiertamente qué se hizo con asistencia de IA y qué no. Este documento es prueba de ello.

4.2 Trazabilidad

Cada afirmación importante del análisis (Análisis de Personas, Roles, Matriz de Necesidades) se respalda en un documento fuente verificable del TEC.

4.3 Control humano

La IA actuó siempre como asistente. Las decisiones de diseño, arquitectura, contenido y código fueron del equipo. En particular:

* Las subdivisiones de roles se incorporaron tras indicación del profesor.
* La paleta de colores se ajustó al libro de marca oficial del TEC.
* Los datos semilla de la base de datos se corrigieron contra la lista real de escuelas del TEC.
* La estructura del backend se decidió con base en la conveniencia del equipo de 3 personas.

4.4 Honestidad académica

No se presentó contenido generado por IA como propio sin revisión ni validación humana. Cuando la IA alucinó (escuelas inexistentes, códigos incorrectos, datos sin respaldo documental), se detectó y corrigió explícitamente.

4.5 Rigor metodológico

Se evitaron las alucinaciones mediante auditorías cruzadas contra documentos fuente. Se realizaron  múltiples iteraciones  (en algunos casos más de 5 por sección) hasta que el contenido fue 100% fiel a las fuentes.

4.6 Uso complementario de IA de Figma

La IA nativa de Figma se usó con una  estrategia mixta : el equipo generaba la estructura base manualmente y delegaba en la IA la generación de componentes individuales con prompts específicos. Esto aseguró que el diseño visual siguiera siendo controlado por humanos.

5. Limitaciones del Uso de IA Detectadas

Durante el proyecto se identificaron las siguientes limitaciones:

Limitación	Impacto en el proyecto	Mitigación aplicada
Alucinaciones sobre datos institucionales  (escuelas, códigos, fechas)	Medio	Verificación manual contra fuentes oficiales del TEC
Tendencia a agregar inferencias no documentadas	Alto	Auditorías línea por línea y transformación de "frustraciones" en "riesgos documentados"
Asumir contexto de proyectos anteriores	Bajo	Instrucciones explícitas al inicio del proyecto
Dependencia del prompt	Medio	Múltiples iteraciones hasta obtener resultados precisos
No puede generar diseño visual directamente	Nulo (limitación natural)	Diseño 100% manual en Figma
Texto genérico tipo Lorem Ipsum	Alto (prohibido por el profesor)	Suministro manual de datos reales del TEC
Mezcla de tareas entre módulos  (backend)	Medio	Revisión y reescritura del README del backend

6. Tipos de Tareas Delegadas a la IA

Tipo de tarea	¿Se delegó?	Ejemplos
Análisis comprensivo de documentos	Sí	Lectura de Disposiciones, Rúbricas, Formularios
Síntesis y estructuración	Sí	Perfiles, roles, matrices
Redacción técnica	Sí	Reflexión, documentación, README
Generación de comandos	Sí	Bash, Docker, SQL
Generación de código SQL	Sí	Esquema de base de datos
Generación de seed data	Parcial	Se generó pero se corrigió manualmente
Diseño visual en Figma	No	100% manual
Decisiones de arquitectura	No	Criterio del equipo
Decisiones de subdivisión de roles	No	Indicación del profesor
Validación con usuarios reales	No	No se realizó (no aplica al alcance)
Selección de paleta de colores	Parcial	Sugerida por IA, ajustada al libro de marca TEC
Generación de prompts para IA de Figma	Sí	Co-creación con el asistente conversacional

7. Métricas de Uso

Métrica	Valor aproximado
Total de interacciones (prompts del usuario)	~1,749
Iteraciones por perfil de usuario	5-8 (en promedio)
Iteraciones de la Matriz de Necesidades	~10
Alucinaciones detectadas y corregidas	Mínimo 4 documentadas
Etapas principales del proyecto	6
Herramientas de IA utilizadas	2 (LLM conversacional + IA de Figma)

8. Conclusión

El uso de IA en este proyecto fue  significativo pero estrictamente supervisado . La IA demostró ser una herramienta valiosa para:

* Acelerar el análisis documental  de los 7 documentos oficiales del TEC.
* Estructurar información compleja  (13 perfiles con subdivisiones, 3 matrices de necesidades).
* Tutorizar el aprendizaje de Figma  para un equipo sin experiencia previa.
* Generar código repetitivo  (scripts SQL, comandos Docker). Sin embargo, también demostró limitaciones importantes que requirieron  control humano activo :
* Alucinaciones sobre datos institucionales reales.
* Tendencia a agregar inferencias no documentadas.
* Mezcla de responsabilidades entre módulos. El proyecto final refleja el  criterio y trabajo del equipo humano , con la IA actuando como una herramienta de productividad y orientación metodológica, no como fuente de verdad. Las decisiones de diseño, arquitectura y contenido son responsabilidad exclusiva de Gerald, Nahomy y Felix, validadas contra los documentos oficiales del TEC y la retroalimentación directa del profesor del curso.

Documento generado:  Diciembre 2026  Versión:  1.0  Basado en:  Análisis del chat completo del proyecto (1,749 interacciones registradas)

Capítulo 2: Fase de Desarrollo del Software y Configuración Inicial del Entorno

1. Introducción

Esta documento complementa la documentación previa (Parte 1: Análisis y Diseño) y cubre  exclusivamente la fase de desarrollo del software : diseño de arquitectura backend, modelos ORM, configuración de entorno, base de datos, módulo de autenticación y distribución del trabajo entre el equipo. Esta fase fue  la más intensiva en uso de IA  del proyecto, y donde se detectaron y corrigieron la mayor cantidad de  alucinaciones, errores técnicos y decisiones de arquitectura  que requerían control humano activo.

2. Resumen Ejecutivo de la Fase de Desarrollo

#	Etapa de Desarrollo	Nivel de uso IA	Errores corregidos	Control humano
7	Diseño de Arquitectura Backend	Alto (estructura + README)	1 (mezcla de tareas entre módulos)	Muy alto
8	Configuración Inicial	Alto (generación de archivos)	2 (.env, driver BD)	Alto
9	Modelos ORM (SQLAlchemy)	Muy alto (60+ modelos)	6+ (datetime, campos faltantes, relaciones, mayúsculas)	Crítico
10	Resolución de Problemas de Entorno	Medio (diagnóstico)	4 (Python 3.14, psycopg, passlib, venv)	Alto
11	Base de Datos + Docker	Alto (scripts SQL + seed)	3 (tablas duplicadas, comillas, contraseñas)	Alto
12	Módulo de Autenticación	Alto (código completo)	3 (relaciones ambiguas, bcrypt, mapeo)	Alto
13	Distribución del Trabajo	Medio (comunicación)	0	Total

3. Uso de IA por Etapa de Desarrollo

ETAPA 7: Diseño de Arquitectura del Backend

7.1 Qué se hizo con IA

* Diseño de la arquitectura por capas:  API → Services → Models → Database, alineada a los 6 módulos institucionales del proyecto.
* Estructura de carpetas completa:  Generación del árbol de directorios para backend/src/ con separación por módulos (investigador/, comite_tecnico/, consejo_escuela/, vie/, administracion/, consulta_historica/).
* Distribución de tareas entre el equipo:  Tabla con responsables (Nahomy, Félix, Deryan, Gerald) y alcance por módulo.
* README completo del backend:  Documentación técnica con instalación, configuración, endpoints, convenciones y troubleshooting.

7.2 Prompts representativos

"Ok me das la estructura completa para agregarla al README" "Porque mejor no me das un readme para el backen asi mis compañeros tienen la informacion mas estructurada de esa parte" "Te dije que lo reescribieras basado en el documento por que las tareas estan hechas un desorden entre modulos"

7.3 Alucinación detectada y corregida

La IA mezcló tareas entre módulos en la tabla de distribución:

* Asignó "Subsanaciones" al Consejo de Escuela (Módulo 3) en lugar de la VIE (Módulo 4)
* Asignó "Catálogos" a la VIE en lugar de Administración El usuario corrigió explícitamente basándose en el documento de Análisis de lo Existente, forzando a la IA a reescribir la tabla  alineada estrictamente con la fuente documental .

7.4 Decisiones exclusivamente humanas

* Separación de servicios por roles  (no por entidades), para facilitar el trabajo paralelo entre 4 personas.
* Renombrado de carpetas:  "módulos de servicio" → services/ por simplicidad.
* Mantenimiento de servicios genéricos  transversales (auth, notificaciones, auditoría).
* Mapeo por los 6 roles principales  (no los 13 perfiles subdivididos) para simplificar el desarrollo.
* Adición del Módulo 7 (Consulta Histórica)  como trabajo colaborativo de todo el equipo.

ETAPA 8: Configuración Inicial del Backend

8.1 Qué se hizo con IA

* requirements.txt:  Generación inicial de dependencias con versiones específicas.
* config.py:  Configuración con variables de entorno usando pydantic-settings.
* database.py:  Conexión SQLAlchemy + generador de sesiones.
* main.py:  Punto de entrada de FastAPI con CORS y routers.
* .env.example:  Plantilla de variables de entorno.

8.2 Alucinaciones detectadas y corregidas

1. Uso innecesario de .env:  La IA propuso inicialmente usar variables de entorno con pydantic-settings. El usuario decidió  eliminar el .env  para simplificar la configuración del equipo: "Me referia en que para que hacer un .env si es mas facil evitarlo" Se simplificó a un config.py directo con valores predeterminados.
2. Driver de PostgreSQL incorrecto:  Se propuso psycopg2-binary que requiere compilación en Windows. Se cambió a psycopg[binary] v3 (moderno, sin compilación).

8.3 Prompts representativos

"Ok empecemos ahora si a desarrollar, primero lo primero hagamos los utils para tener la base necesaria para todo" "No seria mejor que cada clase quede en un archivo separado digo por si se debe hacer un cambio que solo se cambien los archivos referentes al modulo trabajado"

8.4 Decisiones exclusivamente humanas

* Eliminar el .env por simplicidad académica.
* Separar cada clase ORM en un archivo independiente (decisión arquitectónica para evitar conflictos de Git).
* Crear scripts .bat (install.bat, run.bat) para automatizar el setup para el equipo.

ETAPA 9: Modelos ORM (SQLAlchemy)

Esta fue  la etapa más compleja y con más iteraciones  de todo el proyecto. Se generaron más de 60 modelos ORM mapeando las tablas de PostgreSQL, y se detectaron  al menos 6 tipos diferentes de errores  que requirieron corrección.

9.1 Qué se hizo con IA

* Generación de 19 archivos de modelos  con ~60 clases SQLAlchemy, una por tabla del script SQL.
* Mapeo de relaciones  entre entidades (one-to-one, one-to-many, many-to-many).
* Validación de tipos de datos  (Integer, String, Boolean, DateTime, Numeric, JSONB).
* Generación del archivo init.py  con todos los imports.

9.2 Errores y alucinaciones detectados (6 tipos)

Error 1: datetime.utcnow deprecado

* La IA generó código con datetime.utcnow() que está deprecado en Python 3.12+.
* Corrección:  Cambio a datetime.now(timezone.utc) con objetos timezone-aware. Error 2: Campos faltantes en el modelo Usuario
* La IA omitió los campos contrasenaHash y ultimoAcceso en el modelo ORM.
* El usuario detectó:  "Acabo de darme cuenta nunca pusiste la contrasenaHash en el modelo de datos"  y  "Me referia a que te falto el campo de la contrasenaHash en el script sql" .
* Corrección:  Se agregaron los campos al modelo y al script SQL con ALTER TABLE. Error 3: Relaciones ambiguas (AmbiguousForeignKeysError)
* La IA creó relaciones sin especificar foreign_keys, causando ambigüedad entre múltiples FKs hacia la misma tabla.
* Corrección:  Se especificó explícitamente foreign_keys=[columna] en cada relación ambigua. Error 4: Tablas duplicadas en PostgreSQL
* El comando Base.metadata.create_all(bind=engine) en main.py creaba tablas duplicadas junto con el script SQL.
* El usuario detectó:  "Si de hecho duplicaste toda la base de datos xd"  y  "Hay un problema por alguna razon que desconozco se crearon dos tablas usuarios identicas por eso me daba errror" .
* Corrección:  Se comentó la línea Base.metadata.create_all para que SQLAlchemy solo mapee, no cree tablas. Error 5: Incompatibilidad PascalCase vs snake_case
* Los modelos usaban correoInstitucional (CamelCase) pero PostgreSQL guardaba correoinstitucional (minúsculas) al crear tablas sin comillas.
* Error: relation "Usuarios" does not exist.
* Corrección inicial:  Cambiar todos los modelos a snake_case estricto.
* Corrección final (decisión del usuario):  Mantener atributos Python en CamelCase pero mapear explícitamente a columnas en minúsculas: Column("correoinstitucional", String(100)). Error 6: ForeignKey con mayúsculas residuales
* Quedaron referencias como "usuarios.usuarioId" (con 'I' mayúscula) en lugar de "usuarios.usuarioid".
* Error: NoReferencedColumnError: table 'usuarios' has no column named 'usuarioId'.
* Corrección:  Reescritura completa de los 3 archivos críticos (usuarios.py, roles.py, escuelas.py) + limpieza de caché pycache.

9.3 Prompts representativos

"Dame todas las clases plis para copiarlas ademas toma encuenta esto - The method 'utcnow' in class 'datetime' is deprecated" "Por aquello aqui esta el script de bases de datos para que no hagas asumciones de los nombres de las tablas" "Revisa tambien las relaciones porque hay varias relationships que pusiste que me pregunto yo de donde la sacaste, regeneralo basado en el script de sql" "Siento que siempre es mejor tenerlos sin comillas por temas de scripts y otras cosas, asi que prefiero el cambiar el modelo" "Revisa que todo este bien alineado con el script" "Completa las demas tablas que faltan tenemos que arreglar este error lo mas pronto posible" "Se que es mucho joder pero podemos agregar una nueva regla para el modelo, si bien los nombres de las tablas estan en minusculas en las bases, los nombres de las variables no tienen porque estarlo, siento que se ven mas limpios si estan en CamelCase"

9.4 Validación humana

* Auditoría contra el script SQL:  Se proporcionó el script SQL completo a la IA para que verificara cada columna, tipo de dato y FK contra la fuente de verdad.
* Limpieza de caché de Python:  Tuvo que borrarse manualmente las carpetas pycache para que SQLAlchemy releera los modelos corregidos.
* Pruebas iterativas en Swagger:  Cada corrección se validaba intentando el login hasta que funcionara.
* Decisión final de nomenclatura:  El usuario optó por atributos CamelCase en Python mapeados explícitamente a columnas snake_case en PostgreSQL, como compromiso entre legibilidad y compatibilidad.

9.5 Métricas de iteración

* Iteraciones por archivo de modelo:  3-5 en promedio.
* Archivos reescritos completamente:  3 (usuarios.py, escuelas.py, roles.py).
* Limpiezas de caché requeridas:  2.
* Tipos de errores diferentes encontrados:  6.

ETAPA 10: Resolución de Problemas de Entorno

10.1 Qué se hizo con IA

* Diagnóstico de errores de instalación  en Windows con Python 3.14.
* Migración de psycopg2 a psycopg v3  (driver moderno sin compilación).
* Migración de passlib a bcrypt directo  (incompatibilidad con bcrypt 5.x).
* Resolución de ExecutionPolicy de PowerShell  para activar venv.
* Selección de versión de Python  adecuada (3.13 vs 3.14 vs 3.11).

10.2 Errores de entorno resueltos

Error 1: pg_config executable not found

* psycopg2-binary intentaba compilarse desde el código fuente en Windows.
* Solución:  Migrar a psycopg[binary]==3.2.3 (versión moderna con wheels precompilados). Error 2: module 'bcrypt' has no attribute 'about'
* passlib 1.7.4 no es compatible con bcrypt 5.x instalado.
* Solución:  Eliminar passlib y usar bcrypt directo con funciones nativas. Error 3: running scripts is disabled on this system
* PowerShell bloquea la ejecución de Activate.ps1 por seguridad.
* Solución:  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser. Error 4: Python 3.14 no tiene wheels para librerías clave
* pydantic-core, psycopg-binary no tenían soporte para Python 3.14 (versión beta).
* Solución:  Usar py -3.13 explícitamente para crear el entorno y ejecutar comandos.

10.3 Prompts representativos

"Pregunta no es complicarse la vida meter todo en un env porque a mi me lo parece ademas" "No seria mejor usar python 1.13" "PS C:\Users\geral\Diseño\Proyectos\SGPI-Fondos-VIE\05_Codigo_Fuente\backend> python --version - Python 3.14.4 - Como cambio el interprete sin usar env como habiamos acordado" "Falta los requirements correctos para esa version especifica"

10.4 Decisiones exclusivamente humanas

* Eliminar el uso de venv:  Decisión del usuario para simplificar el setup.
* Usar py -3.13 explícitamente:  En lugar de cambiar el PATH del sistema.
* Crear scripts .bat:  Para que el equipo no tuviera que recordar comandos complejos.
* Migrar de passlib a bcrypt directo:  Eliminación de una capa de abstracción obsoleta.

ETAPA 11: Base de Datos PostgreSQL + Docker

11.1 Qué se hizo con IA

* Configuración de Docker Compose  con PostgreSQL 15 y pgAdmin.
* Generación de scripts SQL:  01_create_tables.sql (~60 tablas), 02_insert_catalogs.sql (datos semilla).
* Debugging de PostgreSQL  mediante docker logs y psql.
* Uso de pgAdmin  para administración visual de la base de datos.

11.2 Errores y alucinaciones detectados

Error 1: Tablas duplicadas en PostgreSQL

* La línea Base.metadata.create_all(bind=engine) en main.py creaba tablas adicionales a las del script SQL.
* Solución:  Comentar esa línea y dejar que solo el script SQL sea la fuente de verdad. Error 2: UPDATE 0 al asignar contraseña
* El campo contrasenaHash no existía en el script SQL original.
* Solución:  ALTER TABLE "Usuarios" ADD COLUMN "contrasenaHash" VARCHAR(255) NULL;. Error 3: Incompatibilidad de comillas en PostgreSQL
* El script SQL creaba Usuarios (sin comillas) → PostgreSQL guardaba usuarios (minúsculas).
* SQLAlchemy generaba consultas con "Usuarios" (con comillas y mayúsculas) → no encontraba la tabla.
* Solución:  Mapear atributos Python a nombres de columnas en minúsculas.

11.3 Prompts representativos

"Si sabes que tenemos pgadmin por algo no?" "Acabo de darme cuenta nunca pusiste la contrasenaHash en el modelo de datos" "Me referia a que te falto el campo de la contrasenaHash en el script sql" "Si de hecho duplicaste toda la base de datos xd"

11.4 Validación humana

* Uso intensivo de pgAdmin  para verificación visual de tablas, columnas y datos.
* Consulta manual de la estructura:  SELECT table_name FROM information_schema.tables.
* Verificación de usuarios:  Confirmar que sistema@tec.ac.cr existiera antes de probar el login.
* Debugging paso a paso:  Cada error se diagnosticaba consultando la BD directamente.

11.5 Decisiones exclusivamente humanas

* Mantener el script SQL sin comillas  (estándar de la industria) en lugar de agregar comillas dobles.
* Usar pgAdmin  como herramienta principal de administración (no solo comandos docker exec).
* Comentar Base.metadata.create_all  para evitar duplicación de tablas.

ETAPA 12: Módulo de Autenticación (Login JWT)

12.1 Qué se hizo con IA

* utils/seguridad.py:  Hashing bcrypt, generación/validación de JWT.
* utils/dependencias.py:  Dependencias FastAPI (obtener_usuario_actual, requerir_rol).
* utils/auxiliares.py:  Helpers del negocio (código FVIE-YYYY-NNN, cálculo de productos académicos, validación de correo TEC).
* api/schemas/autenticacion.py:  Validación Pydantic para login y perfil.
* services/servicio_autenticacion.py:  Lógica de autenticación (verificar credenciales, generar token).
* api/routers/autenticacion.py:  Endpoints POST /auth/login y GET /auth/perfil.
* Actualización de main.py:  Registro del router de autenticación.

12.2 Errores y alucinaciones detectados

Error 1: Incompatibilidad passlib + bcrypt 5.x

* AttributeError: module 'bcrypt' has no attribute 'about'
* Solución:  Reemplazar passlib por bcrypt directo. Error 2: AmbiguousForeignKeysError
* Múltiples FKs entre Usuarios y Escuelas causaban ambigüedad en las relaciones.
* Solución:  Especificar foreign_keys=[columna] explícitamente en cada relación. Error 3: NameError: name 'usuario' is not defined
* La IA usó cadenas como "Usuario.escuelaid" en foreign_keys pero con minúsculas incorrectas.
* Solución:  Pasar el objeto de la columna directamente: foreign_keys=[escuelaid].

12.3 Prompts representativos

"Ok con todo listo ahora si empezemos a desarrollar, primero lo primero hagamos los utils para tener la base necesaria para todo" "Ok dejame crear un branch para la autentificacion y trabajamos" "Pero el codigo en español no?" "Me gusta la idea del hibrido pero si preferiria que la parte de la logica del negocio estuviera en español" "Dame el comando para activar el backend"

12.4 Decisiones exclusivamente humanas

* Hibridación de idiomas:  Código técnico en inglés (sintaxis, librerías), lógica de negocio en español (nombres de funciones del dominio TEC, comentarios, mensajes).
* Renombrado de archivos utils:  security.py → seguridad.py, dependencies.py → dependencias.py, helpers.py → auxiliares.py.
* Renombrado de funciones:  verify_password → verificar_contrasena, create_access_token → crear_token_acceso, etc.
* Función requerir_rol dinámica:  Permite proteger endpoints por rol mediante Depends(requerir_rol(["SuperAdministrador"])).
* Branch de Git:  Creación de feature/autenticacion antes de empezar a programar.

ETAPA 13: Distribución del Trabajo entre el Equipo

13.1 Qué se hizo con IA

* Redacción del informe de comunicación al equipo:  Mensaje estructurado para Nahomy, Félix y Deryan con arquitectura, distribución de tareas, metodología de Git y próximos pasos.
* Actualización del README del backend:  Alineación con las decisiones finales (Python 3.13, psycopg v3, sin .env, scripts .bat).

13.2 Qué hizo la IA

* Generó un mensaje profesional con emojis, secciones claras y tono motivador.
* Estructuró la información en: estado actual, arquitectura, distribución de tareas, metodología Git, próximos pasos, canales de comunicación.

13.3 Decisiones exclusivamente humanas

* Distribución final de módulos:
  * Nahomy → Módulo 1 (Investigador) + Módulo 2 (Vinculación)
  * Gerald → Módulo 3 (Comité Técnico) + Módulo 6 (Administración) + Base transversal
  * Deryan → Módulo 4 (Consejo de Escuela)
  * Félix → Módulo 5 (VIE)
  * Equipo completo → Módulo 7 (Consulta Histórica)
* Tono del mensaje:  Profesional pero cercano, con emojis para WhatsApp/Discord.
* Reglas de Git:  Ramas por módulo (feature/modulo-investigador), Conventional Commits, PR obligatorio.

4. Métricas Totales de la Fase de Desarrollo

Métrica	Valor aproximado
Total de interacciones en la fase de desarrollo	~500+ prompts
Errores técnicos diferentes resueltos	16+
Alucinaciones de la IA corregidas	9+
Iteraciones por archivo de modelo ORM	3-5 (promedio)
Archivos de modelo reescritos completamente	3
Limpiezas de caché pycache	2
Migraciones de librerías	2 (psycopg2→psycopg, passlib→bcrypt)
Versiones de Python probadas	3 (3.11, 3.13, 3.14)
Módulos completados	1 (Autenticación) + Base transversal
Módulos pendientes	6 (Investigador, Vinculación, Comité, Consejo, VIE, Admin, Histórico)

5. Tipos de Errores de IA Detectados en Desarrollo

Tipo de error	Frecuencia	Severidad	Mitigación
Alucinación de campos faltantes	1 vez	Alta	Auditoría contra script SQL
Incompatibilidad de versiones de librerías	2 veces	Alta	Migración a versiones modernas
Errores de nomenclatura (CamelCase vs snake_case)	3+ veces	Media	Decisión final híbrida
Relaciones SQLAlchemy ambiguas	2 veces	Alta	foreign_keys explícito
Tablas duplicadas por create_all	1 vez	Alta	Comentar la línea
Caché de Python obsoleta	2 veces	Media	Borrado manual de pycache
Mezcla de tareas entre módulos	1 vez	Media	Reescritura basada en documento fuente

6. Lecciones Aprendidas de la Fase de Desarrollo

6.1 Sobre el uso de IA para generar código

1. La IA es excelente para scaffolding pero requiere revisión línea por línea.  Generar 60 modelos ORM en minutos es valioso, pero cada uno debe auditarse contra el script SQL real.
2. Las alucinaciones son frecuentes en detalles técnicos.  La IA omitió campos críticos (contrasenaHash), mezcló convenciones de nomenclatura, y propuso librerías obsoletas (passlib, psycopg2).
3. La IA no entiende el contexto de versiones.  Sugirió versiones incompatibles con Python 3.14 y no detectó la deprecación de datetime.utcnow.

6.2 Sobre el control humano

1. La validación con herramientas visuales (pgAdmin, Swagger) es crucial.  Permitió detectar errores que la IA no podía ver (tablas duplicadas, campos faltantes).
2. Las decisiones de arquitectura deben ser humanas.  La separación por roles, la eliminación del .env, la hibridación de idiomas y la nomenclatura final fueron decisiones del equipo.
3. La iteración es inevitable.  Algunos archivos se reescribieron 3-5 veces antes de funcionar correctamente. La paciencia y el rigor son más importantes que la velocidad.

6.3 Sobre el trabajo en equipo

1. La comunicación clara es tan importante como el código.  El informe al equipo definió responsabilidades, metodología de Git y próximos pasos, evitando conflictos futuros.
2. La IA puede ayudar a redactar comunicación profesional.  El mensaje a Nahomy, Félix y Deryan fue generado con la IA pero revisado y ajustado por el humano.
3. Los scripts de automatización (.bat) ahorran tiempo.  Permitieron que el equipo setup el entorno en minutos, no en horas.

7. Conclusión de la Fase de Desarrollo

La fase de desarrollo del software demostró que  la IA es una herramienta poderosa pero imperfecta  para la generación de código. Permitió:

* Acelerar la creación de la estructura inicial  (60+ modelos, 4 capas de arquitectura, README completo).
* Resolver problemas de entorno complejos  (migración de librerías, compatibilidad de versiones).
* Generar código funcional para el módulo de autenticación  (login JWT, hashing bcrypt, validación de roles). Sin embargo, también demostró limitaciones importantes:
* Alucinaciones en campos críticos  que requirieron auditoría manual.
* Incompatibilidades de versiones  que la IA no detectó.
* Mezcla de convenciones  que requirió múltiples iteraciones. El módulo de  Autenticación quedó 100% funcional  al final de esta fase, sirviendo como base sólida para que Nahomy, Félix y Deryan puedan desarrollar sus módulos respectivos en paralelo. La arquitectura por capas, la separación por roles y la documentación completa garantizan que el trabajo colaborativo sea ordenado y sin conflictos.

Documento generado:  Diciembre 2026  Versión:  2.0 (Fase de Desarrollo)  Basado en:  Análisis del chat completo - Fase de desarrollo del backend  Complementa:  Documentacion_Uso_IA.md (Parte 1: Análisis y Diseño)

Capítulo 3: Módulo 5 - Administración del Sistema (Generación, Auditoría y Postman)

1. Introducción

Este documento cubre exclusivamente el desarrollo del  Módulo 5: Administración del Sistema , que fue el primer módulo funcional completo en implementarse después del módulo de autenticación base. Este módulo incluyó: gestión de catálogos dinámicos (29 catálogos × 5 endpoints = 145 rutas automáticas), gestión de usuarios y roles, configuración de convocatorias, asignación de escuelas a gestoras VIE, y bitácora de auditoría forense. La fase de desarrollo del Módulo 5 fue  la más larga y compleja  del proyecto hasta la fecha, involucrando análisis de diseño en Figma, generación de código con IA externa (Qwen Coder), revisión humana rigurosa, y depuración de múltiples errores técnicos.

2. Resumen Ejecutivo del Módulo 5

Etapa	Duración aprox.	Nivel de uso IA	Errores corregidos	Control humano
14	Análisis de diseño Figma (30 pantallas de Nahomy)	Alto (análisis visual)	0	Muy alto
15	Generación de prompt para Figma AI	Medio (generación)	0	Alto
16	Mejora del diseño propio en Figma	Bajo (orientación)	0	Total
17	Creación de diagrama de procesos (Mermaid)	Alto (generación + corrección)	3 (sintaxis, colores, alineación)	Alto
18	Creación de diagramas de secuencia	Alto (generación)	4 (sintaxis, colores, sobrecarga)	Alto
19	Generación de código con Qwen Coder	Total (generación)	9+ (duplicados, schemas, eventos)	Crítico
20	Revisión y corrección del código generado	Total (auditoría)	9+	Crítico
21	Pruebas con Postman	Medio (diagnóstico)	7+ (BD, schemas, Pylance)	Alto
22	Depuración de bitácora silenciosa	Alto (diagnóstico profundo)	3 (eventos inexistentes)	Crítico

Total de interacciones registradas:  ~150+ prompts específicos del Módulo 5.

3. Uso de IA por Etapa

ETAPA 14: Análisis de Diseño Figma (30 pantallas de Nahomy)

14.1 Qué se hizo con IA

* Análisis visual exhaustivo de 30 pantallas  que Nahomy diseñó en Figma para el módulo de Investigador.
* Identificación de 54 patrones de diseño  diferentes aplicados consistentemente.
* Categorización de 45+ componentes reutilizables  necesarios para replicar el sistema.
* Extracción de la paleta de colores institucional  (10 colores con códigos HEX exactos).
* Documentación de reglas tipográficas  (Roboto 300-900, jerarquía de tamaños).

14.2 Prompts representativos

"Recuerda que ya tenemos el diseño pero debemos mejorarlo mira el excelente trabajo de mi compañera Nahomy" "Pero esperate a que te pase todos plis" "Y esto seria lo que hizo Nahomy"

14.3 Patrones identificados (categorizados)

Layout y Estructura (5 patrones):

* Título + Subtítulo + Acción
* Layout 2 columnas asimétrico
* KPI Cards horizontales
* Sidebar de contexto
* Breadcrumbs Componentes Visuales (5 patrones):
* Badges con fondo suave
* Avatares de iniciales
* Tags/Chips
* Progress bar
* Toggles/Switches Tablas y Listas (6 patrones):
* Tabla moderna con hover
* Cards verticales para info densa
* Tabla editable inline
* Tabla seleccionable con radios
* Tabla con cronograma visual (Gantt)
* Lista dinámica con "Agregar" Formularios (8 patrones):
* Radio cards
* Checkbox cards
* Wizard con pasos
* Campos condicionales
* Textarea con contador
* Textarea con validación
* Fila de inputs para agregar
* Calculadora automática Búsqueda y Navegación (4 patrones):
* Buscador tipo Google
* Highlighting de términos
* Filtros en línea
* Empty states amigables

14.4 Validación humana

* Revisión visual iterativa:  Cada pantalla se analizó individualmente, identificando elementos específicos.
* Categorización manual:  Los patrones se agruparon por tipo para facilitar la replicación.
* Decisiones de prioridad:  Se identificaron los 10 componentes más críticos para implementar primero.

ETAPA 15: Generación de Prompt para Figma AI

15.1 Qué se hizo con IA

* Generación de un prompt estructurado de ~500 palabras  para Figma AI (o plugins como Magician/Musho).
* Especificación detallada de 5 pantallas  del módulo de administración: Panel Admin, Gestión de Usuarios, Catálogos, Configuración de Convocatoria, Asignación de Escuelas.
* Definición del sistema de diseño completo:  paleta, tipografía, border-radius, sombras, espaciado.
* Inclusión de mejoras específicas  para superar el diseño de Nahomy.

15.2 Prompts representativos

"Pasame el prompt para la IA de Figma entonces" "Que te parece"

15.3 Decisiones exclusivamente humanas

* Mejoras específicas propuestas:
  1. KPIs con tendencias (↑↓→ + porcentaje)
  2. Avatares en tabla de usuarios (Nahomy no los usó)
  3. Menú de 3 puntos en lugar de botones Editar/Eliminar
  4. Timeline visual en configuración de convocatoria
  5. Búsqueda interna en listas de asignación

ETAPA 16: Mejora del Diseño Propio en Figma

16.1 Qué se hizo con IA

* Análisis comparativo  entre el diseño mejorado de Gerald y el original de Nahomy.
* Identificación de 5 áreas donde Gerald superó a Nahomy:
  * KPIs inteligentes con tendencias
  * Avatares en tabla de usuarios
  * Menú de 3 puntos (más limpio)
  * Timeline visual en convocatoria
  * Breadcrumbs en todas las páginas
* Identificación de 2 áreas donde Nahomy mantuvo ventaja:
  * Badges tipo píldora (más redondeados)
  * Colores de avatares más saturados

16.2 Prompts representativos

"Que te parece"

16.3 Decisiones exclusivamente humanas

* Aplicación de 3 ajustes finales:
  1. Badges de estado tipo píldora (border-radius 12px)
  2. Colores de avatares más saturados
  3. Banner de SuperAdmin con gradiente suave

ETAPA 17: Diagrama de Procesos (Mermaid)

17.1 Qué se hizo con IA

* Generación de diagrama de flujo (flowchart)  con 32 pasos que modela el ciclo de vida completo de una propuesta.
* Iteraciones múltiples  por problemas de sintaxis y renderizado.
* Corrección de colores  que no se veían correctamente en la exportación a PDF.

17.2 Errores y alucinaciones detectados

Error 1: classDef no funciona en sequenceDiagram

* La IA sugirió usar classDef para aplicar colores, pero esta sintaxis solo funciona en flowchart, no en sequenceDiagram.
* Corrección:  Cambiar a rect #HEX que sí es compatible. Error 2: Colores amarillos en exportación a PDF
* Los códigos HEX (lightblue, lightyellow) se veían todos amarillos al exportar.
* Corrección:  Usar códigos HEX específicos ajustados (#E3F2FD, #FFEDD5, #FFE4E6, etc.). Error 3: Bloques desalineados
* Los títulos largos de las fases se salían de los bloques rect.
* Corrección:  Acortar títulos y usar rangos consistentes en Note over.

17.3 Prompts representativos

"Crees poder mejorar este diagrama de procesos para hacerlo mas legible" "Es que no se porque en el markdown pierde los colores no se como arreglarlo pero si entiendo tus puntos, pero yo no veo un problema con los pasos, de hecho eso demuestra el conocimiento del proceso" "Pero todo se ve amarillo, no se yo lo veo feo" "Ordenalo un poquito mejor mira que los cuadrados quedan desalineados"

17.4 Decisiones exclusivamente humanas

* Mantener los 32 pasos:  El usuario decidió NO simplificar el diagrama porque demuestra dominio del proceso.
* Usar colores por nombre en lugar de HEX:  Más compatible con todos los renderizadores.
* Estructura final:  5 fases claramente separadas por colores (Azul, Naranja, Rosa, Morado, Verde) + Bitácora.

ETAPA 18: Diagramas de Secuencia (Mermaid)

18.1 Qué se hizo con IA

* Generación de diagramas de secuencia UML  que modelan las interacciones entre actores, API, BD y bitácora.
* Propuesta de 3 niveles de detalle:
  1. Vista Ejecutiva (5-7 nodos)
  2. Fase Administrativa + Formulación (detalle técnico)
  3. Evaluación + Validación + Seguimiento
* Adición de patrones avanzados:  activate/deactivate, loop, alt/else, opt, Note over.

18.2 Errores y alucinaciones detectados

Error 1: Sobrecarga visual (32 pasos en un solo diagrama)

* La IA inicialmente generó un diagrama de 32 pasos que violaba la regla del 7±2.
* Corrección:  Dividir en 3 diagramas separados por fase. Error 2: rect rgb() no renderiza en GitHub
* La sintaxis rect rgb(230, 240, 255) no funcionaba en todos los visores.
* Corrección:  Cambiar a rect #E3F2FD (código HEX directo). Error 3: Colores por defecto sobrescritos
* Mermaid aplicaba un tema por defecto que ignoraba los colores personalizados.
* Corrección:  Agregar %%{init}%% al inicio para forzar el tema. Error 4: alt mal usado para casos opcionales
* La IA usaba alt con una sola rama, lo cual es semánticamente incorrecto.
* Corrección:  Usar opt para comportamiento condicional.

18.3 Prompts representativos

"Este diagrama lo puedes mejorar?" "Puedes darmelo para guardarlo en un markdown"

18.4 Decisiones exclusivamente humanas

* Mantener los 32 pasos:  A pesar de la sobrecarga visual, el usuario insistió en mantener el detalle técnico.
* Exportar a PDF:  El usuario decidió que el PDF permite zoom, por lo que la longitud no era un problema.

ETAPA 19: Generación de Código con Qwen Coder

19.1 Qué se hizo con IA externa

* Uso de Qwen Coder  (IA de código externa) para generar los archivos del Módulo 5:
  * src/api/routers/admin/catalogos.py (router de catálogos dinámicos)
  * src/api/routers/admin/usuarios.py (router de usuarios y roles)
  * src/api/routers/admin/auditoria.py (router de bitácora)
  * src/api/schemas/admin/catalogos.py (29 schemas × 3 clases = 87 clases)
  * src/api/schemas/auth.py (schemas de autenticación)
  * src/services/admin/catalogo_service.py (servicio genérico de catálogos)
  * src/services/admin/usuario_service.py (servicio de usuarios)
  * src/services/admin/auditoria_service.py (servicio de auditoría)
  * src/services/auth_service.py (servicio de autenticación)
  * src/utils/seguridad.py (utilidades de seguridad)

19.2 Alucinaciones detectadas en el código generado

Alucinación 1: Implementación duplicada de recuperación de contraseña

* Qwen Coder generó dos implementaciones que competían:
  * Router auth.py: diccionario en memoria _tokens_recuperacion
  * Servicio auth_service.py: tabla en BD TokenRecuperacion
* Consecuencia:  Si se reiniciaba el servidor, se perdían todos los tokens. Alucinación 2: Schemas duplicados en el router
* Qwen Coder definió clases locales (RolResumen, RespuestaPerfil) en el router que ya existían en schemas/auth.py.
* Consecuencia:  Mantenimiento doble y riesgo de inconsistencia. Alucinación 3: Schema inexistente CredencialesLogin
* El router referenciaba esquemas.CredencialesLogin que no estaba definido.
* Consecuencia:  Error ImportError al iniciar FastAPI. Alucinación 4: Eventos de bitácora con nombres incorrectos
* Qwen Coder generó eventos como CREATE_PROPOSAL, CHANGE_STATUS, LOGIN, LOGOUT que NO existen en la tabla TiposEvento (que usa nombres como AUTH.LOGIN_EXITOSO, ADMIN.CATALOGO_MODIFICADO).
* Consecuencia:  Los logs fallaban silenciosamente por el bloque try/except que atrapaba RuntimeError. Alucinación 5: Atributos Python en minúsculas vs schemas en camelCase
* Los modelos SQLAlchemy usaban usuarioId, correoInstitucional (camelCase).
* Pero el schema RespuestaPerfil esperaba usuario_id, correo_institucional (snake_case).
* Consecuencia:  Error de validación Pydantic: Field required [type=missing]. Alucinación 6: Función inexistente roles_completos_del_usuario
* El router llamaba a auth_service.roles_completos_del_usuario que no existía en el servicio.
* Consecuencia:  AttributeError: module 'src.services.auth_service' has no attribute. Alucinación 7: MAPEO_ESQUEMAS con tipo incorrecto
* La anotación dict[str, tuple[type, type, type]] causaba error de Pylance.
* Consecuencia:  Error reportInvalidTypeForm: Variable not allowed in type expression. Alucinación 8: BaseModel en firmas dinámicas
* Para silenciar a Pylance, se cambió el tipo a BaseModel, pero FastAPI no podía instanciarlo.
* Consecuencia:  Error PydanticUserError: BaseModel cannot be instantiated directly. Alucinación 9: Falta de validación de roles duplicados
* El servicio usuario_service.py no validaba si el usuario ya tenía el rol asignado.
* Consecuencia:  Posible violación de constraint UNIQUE en la tabla UsuarioRol.

19.3 Prompts representativos

"Ya use qwen coder para programar pero quisiera que me ayudaras a revisarlo para despues probarlo porque coder ya me esta estresando, puedes esperar a que te pase todos los archivos y ver si todo esta bien" "Faltan mas archivos, estos son los ultimos"

ETAPA 20: Revisión y Corrección del Código Generado

20.1 Qué se hizo con IA

* Auditoría exhaustiva de todos los archivos  generados por Qwen Coder.
* Identificación de 9+ problemas críticos  organizados por criticidad.
* Generación de código corregido  para los archivos problemáticos.
* Unificación de la lógica de autenticación  (eliminación de duplicados).
* Alineación de nombres de eventos  con la tabla TiposEvento de 70 eventos.

20.2 Correcciones aplicadas

Corrección 1: Unificación de recuperación de contraseña

* Se eliminó el diccionario en memoria _tokens_recuperacion.
* Se delegó toda la lógica al servicio auth_service que usa BD. Corrección 2: Eliminación de schemas duplicados
* Se borraron las clases locales del router.
* Se importaron desde schemas/auth.py. Corrección 3: Corrección de schema CredencialesLogin
* Se cambió a SolicitudLogin que sí existe. Corrección 4: Nombres de eventos semánticos
* LOGIN → AUTH.LOGIN_EXITOSO (ID 1)
* LOGOUT → AUTH.LOGOUT (ID 3)
* CREATE_PROPOSAL → ADMIN.CATALOGO_MODIFICADO (ID 55)
* CHANGE_STATUS → ADMIN.CATALOGO_MODIFICADO (ID 55)
* RECUPERACION_CONTRASENA_SOLICITADA → AUTH.TOKEN_RECUPERACION (ID 4)
* CAMBIO_CONTRASENA → AUTH.PASSWORD_CAMBIADO (ID 5) Corrección 5: Schemas en camelCase
* Se reescribió schemas/auth.py con campos en camelCase (usuarioId, correoInstitucional).
* Se agregó RolResumen como schema independiente. Corrección 6: Implementación de roles completos en el router
* Se eliminó la llamada a la función inexistente.
* Se implementó la consulta directa a UsuarioRol y RolesSistema. Corrección 7: MAPEO_ESQUEMAS con Dict[str, Tuple[Any, Any, Any]]
* Se cambió la anotación de tipo para satisfacer a Pylance. Corrección 8: Comentarios # type: ignore[reportInvalidTypeForm]
* Se agregaron en las firmas dinámicas para silenciar a Pylance sin afectar FastAPI. Corrección 9: Validación de roles duplicados
* Se agregó consulta previa antes de asignar un rol.

20.3 Prompts representativos

"Entonces cuales son las correcciones que debemos hacer que mencionaste" "Si dame el completo de routers auth" "Catalogos dice tener problemas con los esquemas" "Si revisa ambos y dame los corregidos" "Variable not allowed in type expressionPylancereportInvalidTypeForm" "Falta el esquema de respuesta perfil" "Lo que en realidad falta es esto 'RolResumen' is not definedPylancereportUndefinedVariable"

20.4 Validación humana

* Revisión línea por línea  de cada archivo corregido.
* Verificación de importaciones  y dependencias circulares.
* Pruebas incrementales  después de cada corrección.

ETAPA 21: Pruebas con Postman

21.1 Qué se hizo con IA

* Plan de pruebas estructurado  con casos de prueba priorizados.
* Diagnóstico de errores en tiempo de ejecución  mediante análisis de tracebacks.
* Generación de comandos cURL y PowerShell  como alternativas a Postman.
* Guía paso a paso  para configurar Postman y probar cada endpoint.

21.2 Errores detectados durante las pruebas

Error 1: Servicio PostgreSQL apagado

* psycopg.OperationalError: connection failed: Socket is not connected
* Solución:  Iniciar el servicio de PostgreSQL desde services.msc. Error 2: Usuario sin rol SuperAdministrador
* Los endpoints de admin devolvían 403 Forbidden.
* Solución:  Query SQL para asignar el rol al usuario base. Error 3: Router de auditoría no registrado
* GET /api/admin/bitacora devolvía 404 Not Found.
* Solución:  Agregar app.include_router(auditoria.router) en main.py. Error 4: Endpoint /perfil fallaba por función inexistente
* AttributeError: module 'src.services.auth_service' has no attribute 'roles_completos_del_usuario'
* Solución:  Implementar la consulta directamente en el router. Error 5: Validación Pydantic fallaba por snake_case vs camelCase
* ValidationError: 5 validation errors for RespuestaPerfil
* Solución:  Reescribir el schema en camelCase. Error 6: BaseModel cannot be instantiated directly
* FastAPI no podía validar el cuerpo de la petición.
* Solución:  Volver a usar esquema_crear con # type: ignore. Error 7: Bitácora silenciosamente vacía
* Los logs de catálogos no aparecían.
* Solución:  Cambiar nombres de eventos a los exactos de la BD.

21.3 Prompts representativos

"Me hizo entrar al folder de mi proyecto ahora que hago" "Me referia a que en postman estoy en la carpeta del backend pero no se que hacer" "INFO: 127.0.0.1:49676 - 'POST /api/auth/login HTTP/1.1' 500 Internal Server Error..." "Ah si es cierto perdon" "Sip funciono que sigue" "Hice tanto el post como el get para ver si servia" "Si todo funciono bien creo la escuela y esta aparecio en el json del get"

21.4 Decisiones exclusivamente humanas

* Uso de Postman  (en lugar de Thunder Client que limita colecciones gratuitas).
* Verificación visual en pgAdmin  para confirmar que los datos se persistían.
* Pruebas incrementales  después de cada corrección.

ETAPA 22: Depuración de Bitácora Silenciosa

22.1 Qué se hizo con IA

* Diagnóstico profundo  del problema de logs que no se registraban.
* Identificación del bloque try/except silencioso  en auditoria_service.py.
* Generación del script SQL completo  de 70 eventos con ON CONFLICT DO UPDATE.
* Alineación final de nombres de eventos  entre el código Python y la BD.

22.2 El problema raíz identificado

El servicio de auditoría tenía este patrón:

try:
    tipo_evento_id = _id_por_nombre(sesion, TiposEvento, ..., evento)
    # ... crear log
except (SQLAlchemyError, RuntimeError):
    sesion.rollback()
    return None  # ← ¡Falla silenciosamente!



Cuando el nombre del evento no existía en la tabla TiposEvento, la función _id_por_nombre lanzaba RuntimeError, el bloque except lo capturaba, hacía rollback y retornaba None  sin registrar el log ni avisar del error .

22.3 Solución aplicada

1. Script SQL de 70 eventos  con ON CONFLICT DO UPDATE para garantizar que todos existan.
2. Alineación de nombres en el código Python:
  * LOGIN → AUTH.LOGIN_EXITOSO (ID 1)
  * LOGOUT → AUTH.LOGOUT (ID 3)
  * CREATE_PROPOSAL → ADMIN.CATALOGO_MODIFICADO (ID 55)
  * CHANGE_STATUS → ADMIN.CATALOGO_MODIFICADO (ID 55)
  * Para convocatorias: ADMIN.CONVOCATORIA_CREADA (ID 56)
  * Para etapas: ADMIN.ETAPA_CONFIGURADA (ID 57)
  * RECUPERACION_CONTRASENA_SOLICITADA → AUTH.TOKEN_RECUPERACION (ID 4)
  * CAMBIO_CONTRASENA → AUTH.PASSWORD_CAMBIADO (ID 5)

22.4 Prompts representativos

"Sigue sin realizar los logs podemos ver que falla" "Es que la base de datos tiene estos eventos..." "No crees que es mejor dejar esos porque ya estan funcionando el login con esos y mejor cambiar los otros en el codigo para que sigan esta misma linea" "Ok ahora el auth que usaba los viejos hay que cambiarlo" "Sigue sin haber los eventos de admin en el sistema" "Especificamente los que pide el backend mira" "Entonces porque sigue sin generar los logs como podemos ver donde falla"

22.5 Decisiones exclusivamente humanas

* Mantener el script SQL de 70 eventos  en lugar de simplificarlo.
* Usar nombres con prefijo jerárquico  (AUTH., ADMIN., PROPUESTA., etc.) para organizar los eventos.
* Usar ON CONFLICT DO UPDATE  para que el script sea idempotente y seguro de ejecutar múltiples veces.

4. Métricas Totales del Módulo 5

Métrica	Valor aproximado
Total de interacciones (prompts del usuario)	~150+
Pantallas de Figma analizadas	30
Patrones de diseño identificados	54
Componentes reutilizables catalogados	45+
Errores técnicos diferentes resueltos	16+
Alucinaciones de Qwen Coder corregidas	9+
Archivos de código revisados/corregidos	10+
Catálogos dinámicos implementados	29
Endpoints REST generados automáticamente	145
Eventos de bitácora alineados	70
Iteraciones del diagrama de procesos	4+
Herramientas de IA utilizadas	3 (LLM conversacional, Figma AI, Qwen Coder)

5. Tipos de Errores de IA Detectados en el Módulo 5

Tipo de error	Frecuencia	Severidad	Mitigación
Alucinación de funciones inexistentes	1 vez	Alta	Implementación directa en el router
Duplicación de implementaciones	1 vez	Alta	Unificación en el servicio
Schemas inexistentes referenciados	1 vez	Crítica	Corrección del nombre del schema
Nombres de eventos de BD incorrectos	6+ eventos	Alta	Alineación con script SQL de 70 eventos
Incompatibilidad camelCase vs snake_case	2 veces	Alta	Reescritura del schema en camelCase
Errores de tipado estático (Pylance)	3 veces	Media	Dict[str, Tuple[Any, Any, Any]] + # type: ignore
BaseModel no instanciable en FastAPI	1 vez	Alta	Volver a variable dinámica con type: ignore
Sintaxis Mermaid incompatible	3 veces	Media	Cambio de classDef a rect #HEX
Colores no renderizados en PDF	2 veces	Media	Códigos HEX ajustados
Servicios externos apagados	1 vez	Media	Verificación en services.msc

6. Lecciones Aprendidas del Módulo 5

6.1 Sobre el uso de IA externa para generar código

1. Qwen Coder es excelente para scaffolding pero requiere auditoría rigurosa.  Generó 10+ archivos en minutos, pero cada uno necesitó revisión línea por línea.
2. Las alucinaciones más peligrosas son las silenciosas.  El bloque try/except que atrapaba RuntimeError en el servicio de auditoría hizo que los logs fallaran sin avisar, dificultando el diagnóstico.
3. La IA no entiende el contexto de la base de datos.  Aunque se le proporcionó el script SQL, Qwen Coder inventó nombres de eventos que no coincidían con los reales.

6.2 Sobre el control humano

1. Las pruebas incrementales son cruciales.  Cada corrección se validaba inmediatamente en Postman antes de avanzar, evitando acumular errores.
2. La verificación visual en pgAdmin  complementa las pruebas de API, permitiendo confirmar que los datos se persistían correctamente.
3. La comunicación con el equipo es vital.  El análisis del diseño de Nahomy permitió elevar la calidad del diseño propio de Gerald, demostrando que el trabajo colaborativo supera al individual.

6.3 Sobre el diseño visual

1. Los diagramas de Mermaid requieren ajustes manuales.  La IA generó la estructura, pero los colores, alineación y compatibilidad con PDF necesitaron iteraciones humanas.
2. El análisis visual sistemático de 30 pantallas  permitió identificar 54 patrones de diseño reutilizables, demostrando el valor de la IA como herramienta de análisis.
3. La hibridación de diseños  (tomar lo mejor de Nahomy + mejoras propias) resultó en un diseño superior al original.

7. Conclusión del Módulo 5

El Módulo 5: Administración del Sistema fue  el módulo más complejo y completo  desarrollado hasta la fecha, y demostró que  la combinación de múltiples IAs (LLM conversacional + Figma AI + Qwen Coder) con control humano riguroso  puede producir un sistema de calidad profesional. El módulo incluye:

* 145 endpoints REST  generados automáticamente para 29 catálogos dinámicos.
* Sistema de bitácora forense  con 70 tipos de eventos alineados con el código.
* Autenticación JWT completa  con recuperación de contraseña persistente en BD.
* Diseño visual profesional  en Figma que superó al trabajo de referencia.
* Diagramas de procesos y secuencia  que documentan el flujo completo de 32 pasos. Sin embargo, el proceso también reveló limitaciones importantes:
* Qwen Coder alucinó 9+ problemas críticos  que requirieron auditoría humana.
* Los logs silenciosos  demostraron que los patrones de error-handling pueden ocultar problemas.
* La incompatibilidad de convenciones  (camelCase vs snake_case, nombres de eventos) requirió múltiples iteraciones. El Módulo 5 quedó  100% funcional  al final de esta fase, sirviendo como base sólida para que el equipo (Nahomy, Félix, Deryan) pueda desarrollar los módulos restantes (Investigador, Vinculación, Comité Técnico, Consejo de Escuela, VIE, Consulta Histórica) en paralelo.

Documento generado:  Diciembre 2026  Versión:  3.0 (Módulo 5 - Administración)  Basado en:  Análisis del chat completo - Desarrollo del Módulo 5  Complementa:

* Documentacion_Uso_IA.md (Parte 1: Análisis y Diseño)
* Documentacion_Uso_IA_Parte2_Desarrollo.md (Parte 2: Desarrollo del software)

Capítulo 4: Trazabilidad Técnica del Backend del Módulo 5 y Autenticación JWT

1. Introducción

Este documento describe  exactamente qué está programado  en el backend del SGPI, con trazabilidad completa de cada archivo, función, endpoint y modelo. Permite a cualquier persona (profesor, evaluador, compañero) buscar en el código fuente y verificar qué existe y qué hace. La estructura del backend es:

backend/src/
├── main.py                    # Punto de entrada FastAPI
├── config.py                  # Configuración directa (sin .env)
├── database.py                # Conexión SQLAlchemy + sesión
├── api/
│   ├── routers/
│   │   ├── auth.py           # Autenticación JWT
│   │   └── admin/
│   │       ├── catalogos.py   # 29 catálogos dinámicos
│   │       ├── usuarios.py    # Gestión de usuarios y roles
│   │       └── auditoria.py   # Bitácora de auditoría
│   └── schemas/
│       ├── auth.py           # Schemas de autenticación
│       └── admin/
│           ├── catalogos.py   # 87 schemas de catálogos
│           ├── usuarios.py    # Schemas de usuarios
│           ├── auditoria.py   # Schemas de auditoría
│           └── comunes.py     # Schemas compartidos
├── models/                    # 19 archivos con 60+ modelos ORM
├── services/
│   ├── auth_service.py       # Lógica de autenticación
│   └── admin/
│       ├── catalogo_service.py  # CRUD genérico de catálogos
│       ├── usuario_service.py   # Lógica de usuarios
│       └── auditoria_service.py # Lógica de auditoría
└── utils/
    ├── seguridad.py          # JWT, bcrypt, hashing
    ├── dependencias.py       # get_db, get_current_user, requerir_rol
    └── auxiliares.py         # Helpers de negocio



2. Módulo de Autenticación (Auth)

2.1 Endpoints REST Implementados

Método	Ruta	Función	Descripción	Autenticación
POST	/api/auth/login	login()	Inicia sesión y emite JWT	Pública
GET	/api/auth/me	yo()	Retorna el usuario autenticado	Bearer Token
GET	/api/auth/perfil	obtener_perfil()	Perfil completo con roles y escuela	Bearer Token
POST	/api/auth/logout	logout()	Cierra sesión (registra en bitácora)	Bearer Token
POST	/api/auth/recuperacion	solicitar_recuperacion_contrasena()	Genera token de recuperación	Pública
GET	/api/auth/recuperacion/verificar/{token}	verificar_token_recuperacion()	Verifica si el token es válido	Pública
POST	/api/auth/recuperacion/reset/{token}	recuperar_contrasena_con_token()	Restablece contraseña con token	Pública

2.2 Schemas de Pydantic (src/api/schemas/auth.py)

SolicitudLogin

class SolicitudLogin(BaseModel):
    correo: str          # min_length=5, max_length=100
    contrasena: str      # min_length=8, max_length=128



RespuestaToken

class RespuestaToken(BaseModel):
    token_acceso: str    # Token JWT
    tipo_token: str      # Siempre "bearer"



RolResumen

class RolResumen(BaseModel):
    rolId: int
    nombreRol: str
    descripcionRol: Optional[str]



RespuestaPerfil

class RespuestaPerfil(BaseModel):
    usuarioId: int
    correoInstitucional: str
    nombreUsuario: str
    apellido1Usuario: str
    apellido2Usuario: Optional[str]
    telefono: Optional[str]
    escuelaId: Optional[int]
    nombreEscuela: Optional[str]
    roles: List[RolResumen] = []
    activo: bool
    fechaCreacion: Optional[datetime]
    ultimoAcceso: Optional[datetime]



SolicitudRecuperacionContrasena

class SolicitudRecuperacionContrasena(BaseModel):
    correoInstitucional: str  # Validador: debe terminar en @tec.ac.cr



SolicitudResetConToken

class SolicitudResetConToken(BaseModel):
    nuevaContrasena: str  # Validador: mínimo 8 chars, 1 mayúscula, 1 minúscula, 1 número, 1 especial



2.3 Servicio de Autenticación (src/services/auth_service.py)

Funciones implementadas:

Función	Parámetros	Retorna	Descripción
autenticar_usuario()	sesion, correo, contrasena	(Usuario, None) o (None, error)	Verifica credenciales contra BD
obtener_roles_usuario()	sesion, usuario_id	list[str]	Lista de nombres de roles activos
generar_token_para_usuario()	usuario, roles	str	Genera JWT con sub, correo, roles
generar_token_recuperacion()	sesion, correo, ip, user_agent	(token, mensaje)	Crea token en BD (tabla TokenRecuperacion)
validar_token_recuperacion()	sesion, token	(Usuario, mensaje)	Verifica token en BD
resetear_contrasena_con_token()	sesion, token, nueva_contrasena	(exito, mensaje, correo)	Resetea contraseña y marca token como usado

2.4 Lógica de Negocio del Login

El endpoint /api/auth/login ejecuta:

1. Autenticación:  Busca usuario por correoinstitucional en tabla usuarios
2. Validación de estado:  Verifica que activo = true
3. Verificación de contraseña:  Compara con contrasenahash usando bcrypt.checkpw()
4. Actualización de último acceso:  Guarda ultimoacceso = datetime.now(timezone.utc)
5. Obtención de roles:  Consulta usuariorol + rolessistema para roles activos
6. Generación de JWT:  Crea token con payload {"sub": usuarioId, "correo": correo, "roles": [...], "exp": ...}
7. Bitácora:  Registra evento AUTH.LOGIN_EXITOSO (ID 1) en tabla logs

2.5 Eventos de Bitácora de Autenticación

Evento	ID	Severidad	Cuándo se registra
AUTH.LOGIN_EXITOSO	1	INFO	Login exitoso
AUTH.LOGIN_FALLIDO	2	AVISO	Login fallido (no implementado aún)
AUTH.LOGOUT	3	INFO	Cierre de sesión
AUTH.TOKEN_RECUPERACION	4	AVISO	Solicitud de recuperación
AUTH.PASSWORD_CAMBIADO	5	AVISO	Reset de contraseña

3. Módulo 5: Administración - Catálogos Dinámicos

3.1 Arquitectura del CRUD Genérico

El sistema de catálogos usa un  patrón descriptor  que permite generar automáticamente 5 endpoints CRUD por cada catálogo, sin escribir código repetitivo.

Componentes clave:

1. CatalogoDescriptor  (en catalogo_service.py): Clase que describe cada catálogo (tabla, modelo, PK, campos de búsqueda, etc.)
2. DESCRIPTORES : Diccionario con 29 catálogos configurados
3. MAPEO_ESQUEMAS  (en catalogos.py router): Mapea cada catálogo a sus 3 schemas (Create, Update, Response)
4. registrar_rutas_catalogo() : Función que genera automáticamente las 5 rutas CRUD por catálogo

3.2 Los 29 Catálogos Implementados

#	Clave (URL)	Tabla BD	Modelo SQLAlchemy
1	lineas-investigacion	lineasinvestigacion	LineasInvestigacion
2	tipos-hora	tiposhora	TiposHora
3	niveles-trl	nivelestrl	NivelesTrl
4	modalidades	modalidades	Modalidades
5	tipos-innovacion	tiposinnovacion	TiposInnovacion
6	roles-equipo	rolesequipo	RolesEquipo
7	tipos-responsabilidad	tiposresponsabilidad	TiposResponsabilidad
8	rubros	rubrospropuesta	RubrosPropuesta
9	tipos-documento	tiposdocumento	TiposDocumento
10	tipos-financiamiento	tiposfinanciamiento	TiposFinanciamiento
11	entidades-emisoras	entidadesemisoras	EntidadesEmisoras
12	entes-regulatorios	entesregulatorios	EntesRegulatorios
13	estados-aval	estadosaval	EstadosAval
14	estados-subsanacion	estadosubsanacion	EstadosSubsanacion
15	tipos-acuerdo	tiposacuerdo	TiposAcuerdo
16	tipos-producto	tiposproductosacademicos	TiposProductosAcademicos
17	tipos-evaluacion	tiposevaluacion	TiposEvaluacion
18	tipos-recomendacion	tiposrecomendacion	TiposRecomendacion
19	estados-evaluacion	estadosevaluacion	EstadosEvaluacion
20	tipos-dictamen	tiposdictamen	TiposDictamen
21	campus	campus	Campus
22	escuelas	escuelas	Escuela
23	estados-propuesta	estadospropuesta	EstadosPropuesta
24	modulos	modulossistema	ModulosSistema
25	tamanios-fuente	tamaniosfuente	TamaniosFuente
26	filtros-daltonismo	filtrosdaltonismo	FiltrosDaltonismo
27	configuraciones	configuracionessistema	ConfiguracionesSistema
28	convocatorias	convocatorias	Convocatorias
29	etapas	etapasconvocatoria	EtapasConvocatoria

3.3 Endpoints Generados por Catálogo

Para cada catálogo (ej: escuelas), se generan automáticamente  5 endpoints :

Método	Ruta	Función	Descripción
GET	/api/admin/escuelas	listar_registros()	Lista paginada con búsqueda y filtros
GET	/api/admin/escuelas/{id}	obtener_registro()	Obtiene un registro por ID
POST	/api/admin/escuelas	crear_registro()	Crea nuevo registro
PATCH	/api/admin/escuelas/{id}	actualizar_registro()	Actualiza campos específicos
PUT	/api/admin/escuelas/{id}/estado	cambiar_estado()	Activa/desactiva (soft-delete)

Total: 29 catálogos × 5 endpoints = 145 endpoints REST automáticos

3.4 Parámetros de Query del Endpoint LISTAR

GET /api/admin/{catalogo}?pagina=1&tamanoPagina=50&busqueda=texto&incluirInactivos=false



Parámetro	Tipo	Default	Descripción
pagina	int	1	Número de página (≥1)
tamanoPagina	int	50	Registros por página (1-200)
busqueda	str	null	Texto de búsqueda (max 100 chars)
incluirInactivos	bool	false	Incluir registros con activo=false

3.5 Respuesta Paginada

Todos los endpoints LISTAR retornan este envelope:

{
  "items": [...],
  "total": 11,
  "pagina": 1,
  "tamanoPagina": 50,
  "totalPaginas": 1
}



3.6 Serialización Especial para Escuelas

La función _serializar() en catalogos.py tiene lógica especial:

def _serializar(clave: str, registro, esquema_item: type):
    datos = esquema_item.model_validate(registro).model_dump()
    # Solo para escuelas: agrega el nombre del campus (JOIN)
    if clave == "escuelas" and getattr(registro, "campus", None) is not None:
        datos["nombreCampus"] = registro.campus.nombreCampus
    return datos



Esto significa que cuando listas escuelas, cada item incluye:

{
  "escuelaId": 1,
  "codigoEscuela": "IC",
  "nombreEscuela": "Escuela de Ingeniería en Computación",
  "campusId": 1,
  "nombreCampus": "Campus Central Cartago",  // ← JOIN automático
  "activo": true,
  ...
}



3.7 Validaciones Específicas por Catálogo

La función _validaciones_especificas() aplica reglas de negocio adicionales:

def _validaciones_especificas(clave, datos, sesion, existente=None):
    if clave == "convocatorias":
        catalogo_service.validar_convocatoria(datos, existente)
    elif clave == "etapas":
        catalogo_service.validar_etapa(datos, sesion, existente)



* Convocatorias:  Valida que fechas de apertura/cierre sean coherentes
* Etapas:  Valida que las fechas de etapa estén dentro del rango de la convocatoria

3.8 Eventos de Bitácora de Catálogos

Acción	Evento	ID	Severidad
Crear convocatoria	ADMIN.CONVOCATORIA_CREADA	56	INFO
Crear etapa	ADMIN.ETAPA_CONFIGURADA	57	INFO
Crear cualquier otro catálogo	ADMIN.CATALOGO_MODIFICADO	55	INFO
Actualizar catálogo	ADMIN.CATALOGO_MODIFICADO	55	WARNING
Cambiar estado (activo/inactivo)	ADMIN.CATALOGO_MODIFICADO	55	WARNING

Cada log incluye:

* descripcion: "sistema@tec.ac.cr creó Escuela #11 en catálogo 'escuelas'"
* datosNuevos: JSON con los datos creados/actualizados
* datosAnteriores: JSON con los datos antes de la actualización (solo en PATCH)
* referenciaId1: ID del registro afectado
* usuarioId: ID del admin que ejecutó la acción

4. Módulo 5: Administración - Gestión de Usuarios

4.1 Endpoints REST Implementados

Método	Ruta	Función	Descripción
GET	/api/admin/usuarios	listar_usuarios()	Lista paginada de usuarios
GET	/api/admin/usuarios/{id}	obtener_usuario()	Obtiene un usuario por ID
POST	/api/admin/usuarios	crear_usuario()	Crea nuevo usuario
PATCH	/api/admin/usuarios/{id}	actualizar_usuario()	Actualiza datos de usuario
PUT	/api/admin/usuarios/{id}/estado	cambiar_estado_usuario()	Activa/desactiva usuario
PUT	/api/admin/usuarios/{id}/contrasena	cambiar_contrasena()	Cambia contraseña (admin)
GET	/api/admin/usuarios/{id}/roles	listar_roles()	Lista roles de un usuario
POST	/api/admin/usuarios/{id}/roles	asignar_rol()	Asigna rol a usuario
DELETE	/api/admin/usuarios/{id}/roles/{rol_id}	remover_rol()	Remueve rol de usuario
GET	/api/admin/usuarios/{id}/accesibilidad	obtener_preferencias()	Preferencias de accesibilidad
PUT	/api/admin/usuarios/{id}/accesibilidad	actualizar_preferencias()	Actualiza preferencias

4.2 Lógica de Negocio del Usuario

crear_usuario():

1. Valida correo:  Debe terminar en @tec.ac.cr
2. Verifica unicidad:  No debe existir otro usuario con el mismo correo
3. Hashea contraseña:  Usa bcrypt.hashpw() con salt automático
4. Crea registro:  Inserta en tabla usuarios
5. Asigna rol inicial:  Si se especifica, crea registro en usuariorol
6. Bitácora:  Registra ADMIN.USUARIO_CREADO (ID 50)

asignar_rol():

1. Verifica duplicados:  Consulta si el usuario ya tiene el rol activo
2. Si existe:  Lanza HTTPException(409, "El usuario ya tiene asignado el rol 'X'")
3. Si no existe:  Crea registro en usuariorol con asignadoporId = admin actual
4. Bitácora:  Registra ADMIN.ROL_ASIGNADO (ID 52)

cambiar_contrasena():

1. Valida fortaleza:  Mínimo 8 chars, 1 mayúscula, 1 minúscula, 1 número, 1 especial
2. Hashea nueva contraseña:  Usa bcrypt.hashpw()
3. Actualiza campo:  contrasenahash en tabla usuarios
4. Bitácora:  Registra AUTH.PASSWORD_CAMBIADO (ID 5)

4.3 Schemas de Usuarios (src/api/schemas/admin/usuarios.py)

Schema	Uso	Campos clave
UsuarioCreate	POST /usuarios	correoInstitucional, nombreUsuario, apellido1Usuario, apellido2Usuario, telefono, escuelaId, contrasena, rolIdInicial
UsuarioUpdate	PATCH /usuarios/{id}	nombreUsuario, apellido1Usuario, apellido2Usuario, telefono, escuelaId
UsuarioResponse	Respuesta	Todos los campos + roles
AsignacionRolCreate	POST /usuarios/{id}/roles	rolId, fechaExpiracion
RolAsignadoResponse	Respuesta de rol	usuarioRolId, rolId, nombreRol, asignadoEn, fechaExpiracion, activo
CambioContrasena	PUT /usuarios/{id}/contrasena	nuevaContrasena (con validador de fortaleza)
PreferenciasAccesibilidadCreate	PUT /usuarios/{id}/accesibilidad	modoAltoContraste, tamanioFuenteId, filtroDaltonismoId, reducirAnimaciones, optimizarLectorPantalla

5. Módulo 5: Administración - Bitácora de Auditoría

5.1 Endpoints REST Implementados

Método	Ruta	Función	Descripción
GET	/api/admin/bitacora	listar_logs()	Lista paginada de logs
GET	/api/admin/bitacora/{id}	obtener_log()	Obtiene un log por ID
GET	/api/admin/eventos-log	eventos_log()	Catálogo de tipos de evento
GET	/api/admin/severidades	severidades()	Catálogo de severidades
GET	/api/admin/objetos	objetos()	Catálogo de objetos auditables
GET	/api/admin/sources	sources()	Catálogo de fuentes (origen)

5.2 Parámetros de Query del Endpoint BITÁCORA

GET /api/admin/bitacora?pagina=1&tamanoPagina=10&usuarioId=1&evento=AUTH.LOGIN_EXITOSO&fechaInicio=2026-10-01&fechaFin=2026-10-31



Parámetro	Tipo	Descripción
pagina	int	Número de página
tamanoPagina	int	Registros por página
usuarioId	int	Filtrar por usuario
evento	str	Filtrar por nombre de evento
fechaInicio	date	Filtrar desde fecha
fechaFin	date	Filtrar hasta fecha

5.3 Estructura de un Log

Cada log en la respuesta incluye:

{
  "logId": 4,
  "tipoEventoId": 1,
  "severidadId": 1,
  "descripcion": "Inicio de sesión exitoso: sistema@tec.ac.cr",
  "sourceId": 2,
  "userAgent": "PostmanRuntime/2.11.2",
  "computadora": "127.0.0.1",
  "usuarioId": 1,
  "referenciaId1": 1,
  "referenciaId2": null,
  "descripcionReferencia1": null,
  "descripcionReferencia2": null,
  "objetoId1": 1,
  "objetoId2": null,
  "datosAnteriores": null,
  "datosNuevos": null,
  "checkSum": "2873708ed453a6a6421705ad6826873253114eb9327cb41b52656230a4677eff",
  "creadoEn": "2026-10-15T20:14:49.087087",
  "activo": true
}



5.4 Servicio de Auditoría (src/services/admin/auditoria_service.py)

Función principal: registrar_evento()

def registrar_evento(
    sesion: Session,
    *,
    evento: str,           # Nombre del evento (ej: "AUTH.LOGIN_EXITOSO")
    severidad: str,        # "INFO", "AVISO", "WARNING", "ERROR"
    source: str,           # "API_Backend", "Frontend", etc.
    descripcion: str,
    usuario_id: Optional[int] = None,
    objeto1: Optional[str] = None,
    referencia_id_1: Optional[int] = None,
    datos_anteriores: Optional[dict] = None,
    datos_nuevos: Optional[dict] = None,
    user_agent: Optional[str] = None,
    computadora: Optional[str] = None,
) -> Optional[Logs]:



Algoritmo del CheckSum

El campo checkSum se calcula con SHA-256 de los datos:

def _calcular_checksum(datos: dict) -> str:
    datos_ordenados = json.dumps(datos, sort_keys=True, default=str)
    return hashlib.sha256(datos_ordenados.encode('utf-8')).hexdigest()



Esto garantiza  integridad forense : si alguien modifica un log directamente en la BD, el checksum ya no coincidirá con el cálculo.

Función helper: registrar_log_request()

Wrapper que extrae automáticamente user_agent y computadora del objeto Request de FastAPI:

def registrar_log_request(
    sesion, request, *,
    evento, severidad, source, descripcion,
    usuario_id=None, objeto1=None, referencia_id_1=None,
    datos_anteriores=None, datos_nuevos=None,
):
    return registrar_evento(
        sesion,
        evento=evento,
        severidad=severidad,
        source=source,
        descripcion=descripcion,
        usuario_id=usuario_id,
        objeto1=objeto1,
        referencia_id_1=referencia_id_1,
        datos_anteriores=datos_anteriores,
        datos_nuevos=datos_nuevos,
        user_agent=request.headers.get("user-agent"),
        computadora=request.client.host if request.client else None,
    )



6. Modelos ORM Implementados

6.1 Archivos de Modelos (src/models/)

Archivo	Tablas/Clases que contiene
usuarios.py	Usuario
escuelas.py	Escuela, Campus
roles.py	RolesSistema, UsuarioRol, Permisos, RolPermisos
convocatorias.py	Convocatorias, EtapasConvocatoria, EstadosPropuesta
propuestas.py	Propuesta
propuesta_contenido.py	PropuestaContenido, PropuestaDeclaraciones
propuesta_equipo.py	IntegrantesEquipoPropuesta, ColaboradoresExternos, RolesEquipo
propuesta_documentos.py	PropuestaDocumentos, TiposDocumento
propuesta_plan.py	ObjetivosEspecificos, Actividades, Riesgos, MedidasMitigacion, ParticipantesActividad, TiposResponsabilidad
presupuesto.py	PresupuestoPropuesta, RubrosPropuesta, FinanciamientoExterno, TiposFinanciamiento, EntidadesEmisoras
aspectos_eticos.py	AspectosEticos, EntesRegulatorios, EstadosAval
bibliografia.py	Autores, FuentesBibliograficas, AutorFuente, PropuestaReferencia
productos_academicos.py	ProductosAcademicos, TiposProductosAcademicos
evaluaciones.py	Evaluaciones, CriteriosEvaluacion, DetalleEvaluacion, TiposEvaluacion, TiposRecomendacion, EstadosEvaluacion
dictamenes.py	Dictamenes, TiposDictamen
acuerdos.py	AcuerdosConsejo, TiposAcuerdo, AcuerdoConsejoPresupuesto
subsanaciones.py	Subsanaciones, EstadosSubsanacion
notificaciones.py	Notificaciones, TiposNotificacion, CanalesComunicacion
logs.py	Logs, TiposEvento, Severidades, Objetos, Sources
catalogos.py	LineasInvestigacion, TiposHora, NivelesTrl, Modalidades, TiposInnovacion, ModulosSistema, TamaniosFuente, FiltrosDaltonismo, ConfiguracionesSistema, AsignacionesGestora, PreferenciasAccesibilidad, HistorialEstadosPropuesta

Total: 60+ clases ORM mapeando 60+ tablas de PostgreSQL

6.2 Modelo Usuario (ejemplo detallado)

class Usuario(Base):
    __tablename__ = "usuarios"
    
    usuarioid = Column(Integer, primary_key=True, index=True)
    correoinstitucional = Column(String(100), unique=True, nullable=False, index=True)
    nombreusuario = Column(String(50), nullable=False)
    apellido1usuario = Column(String(50), nullable=False)
    apellido2usuario = Column(String(50), nullable=True)
    telefono = Column(String(15), nullable=True)
    escuelaid = Column(Integer, ForeignKey("escuelas.escuelaid"), nullable=True)
    contrasenahash = Column(String(255), nullable=True)
    ultimoacceso = Column(DateTime, nullable=True)
    fechacreacion = Column(DateTime, default=lambda: datetime.now(timezone.utc), nullable=False)
    activo = Column(Boolean, default=True)
    usuarioauditoriaid = Column(Integer, ForeignKey("usuarios.usuarioid"), nullable=True)
    ultimaauditoria = Column(DateTime, nullable=True)
    
    # Relación con foreign_keys explícito (evita ambigüedad)
    escuela = relationship("Escuela", back_populates="usuarios", foreign_keys=[escuelaid])



6.3 Convención de Nomenclatura

Elemento	Convención	Ejemplo
Tabla (tablename)	minúsculas, sin guiones	"usuarios", "estadospropuesta"
Columna (atributo Python)	CamelCase (mapea a minúsculas en BD)	usuarioid, correoinstitucional
Clase Python	PascalCase	Usuario, Escuela
Relationship (atributo Python)	snake_case	escuela, usuarios, contenido

7. Utilidades Implementadas (src/utils/)

7.1 seguridad.py

Función	Descripción
verificar_contrasena(plain, hash)	Compara contraseña con hash bcrypt
generar_hash_contrasena(contrasena)	Genera hash bcrypt
crear_token_acceso(datos, expiracion)	Crea JWT firmado
decodificar_token(token)	Decodifica y valida JWT
registrar_log_request(sesion, request, ...)	Wrapper de auditoría con datos del request

7.2 dependencias.py

Función	Descripción
obtener_sesion_bd()	Generador de sesión SQLAlchemy para FastAPI
obtener_usuario_actual(credenciales)	Valida JWT y retorna el usuario
obtener_usuario_activo(usuario)	Wrapper que verifica activo=true
requerir_rol(roles_requeridos)	Factory de dependencia para RBAC

Ejemplo de uso de requerir_rol:

# Solo SuperAdministrador o Administrador
@router.get("/admin/usuarios", dependencies=[Depends(requerir_rol(["SuperAdministrador", "Administrador"]))])
def listar_usuarios(...):
    ...

# Solo Gestora VIE
@router.get("/vie/expedientes", dependencies=[Depends(requerir_rol(["PersonaGestoraVIE"]))])
def listar_expedientes(...):
    ...



7.3 auxiliares.py

Función	Descripción
generar_codigo_propuesta(anio, consecutivo)	Genera código FVIE-2027-001
generar_checksum(datos)	Hash SHA-256 para auditoría
formatear_fecha_iso(fecha)	Convierte datetime a ISO 8601
calcular_productos_academicos_minimos(horas)	Regla 2.4.1 del TEC
validar_correo_institucional(correo)	Verifica dominio @tec.ac.cr
formatear_monto_monetario(monto)	Formatea como ₡5,000,000.00

8. Configuración del Sistema

8.1 config.py

class Settings:
    DATABASE_URL: str = "postgresql+psycopg://sgpi_user:sgpi_password@localhost:5432/sgpi_db"
    SECRET_KEY: str = "clave_secreta_prototipo_academico_2026_no_usar_en_produccion"
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    FRONTEND_URL: str = "http://localhost:5173"

settings = Settings()



8.2 database.py

engine = create_engine(
    settings.DATABASE_URL,
    pool_pre_ping=True,   # Verifica conexión antes de usar
    pool_size=10,         # Pool de conexiones
    max_overflow=20       # Conexiones adicionales si es necesario
)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def obtener_sesion_bd():
    sesion = SessionLocal()
    try:
        yield sesion
    finally:
        sesion.close()



8.3 main.py

app = FastAPI(
    title="SGPI - Fondos VIE API",
    description="Sistema de Gestión de Propuestas de Investigación - TEC",
    version="1.0.0"
)

# CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=[settings.FRONTEND_URL, "http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Routers registrados
app.include_router(auth.router)
app.include_router(usuarios.router, prefix="/api/admin")
app.include_router(catalogos.router, prefix="/api/admin")
app.include_router(auditoria.router, prefix="/api/admin")



9. Tabla de Trazabilidad: Endpoints → Archivos

Esta tabla permite buscar cualquier endpoint y saber exactamente en qué archivo está implementado:

Endpoint	Archivo Router	Archivo Servicio	Archivo Schema
POST /api/auth/login	routers/auth.py	services/auth_service.py	schemas/auth.py
GET /api/auth/perfil	routers/auth.py	(inline en router)	schemas/auth.py
POST /api/auth/recuperacion	routers/auth.py	services/auth_service.py	schemas/auth.py
GET /api/admin/usuarios	routers/admin/usuarios.py	services/admin/usuario_service.py	schemas/admin/usuarios.py
POST /api/admin/usuarios	routers/admin/usuarios.py	services/admin/usuario_service.py	schemas/admin/usuarios.py
POST /api/admin/usuarios/{id}/roles	routers/admin/usuarios.py	services/admin/usuario_service.py	schemas/admin/usuarios.py
GET /api/admin/escuelas	routers/admin/catalogos.py	services/admin/catalogo_service.py	schemas/admin/catalogos.py
POST /api/admin/escuelas	routers/admin/catalogos.py	services/admin/catalogo_service.py	schemas/admin/catalogos.py
GET /api/admin/bitacora	routers/admin/auditoria.py	services/admin/auditoria_service.py	schemas/admin/auditoria.py
GET /api/admin/eventos-log	routers/admin/auditoria.py	services/admin/auditoria_service.py	schemas/admin/auditoria.py

10. Resumen de lo Programado

10.1 Cifras Finales

Métrica	Valor
Archivos Python creados	35+
Modelos ORM	60+
Endpoints REST	160+ (7 auth + 11 usuarios + 145 catálogos + 6 auditoría)
Schemas Pydantic	90+ (7 auth + 87 catálogos + 7 usuarios + 6 auditoría)
Funciones de servicio	40+
Eventos de bitácora	70
Catálogos dinámicos	29
Líneas de código aprox.	3000+

10.2 Funcionalidades Implementadas

1. Autenticación completa:
  * Login con JWT
  * Logout con bitácora
  * Recuperación de contraseña con token en BD
  * Validación de fortaleza de contraseña
  * Validación de dominio @tec.ac.cr
2. Gestión de Usuarios:
  * CRUD completo de usuarios
  * Asignación/remoción de roles
  * Validación de roles duplicados (409 Conflict)
  * Cambio de contraseña por admin
  * Soft-delete (activo/inactivo)
  * Preferencias de accesibilidad
3. Catálogos Dinámicos:
  * 29 catálogos con CRUD automático
  * Paginación con metadatos
  * Búsqueda por texto
  * Filtro de activos/inactivos
  * JOIN automático para escuelas (nombre del campus)
  * Validaciones específicas para convocatorias y etapas
4. Bitácora de Auditoría:
  * 70 tipos de eventos predefinidos
  * CheckSum SHA-256 para integridad forense
  * Filtros por usuario, evento y rango de fechas
  * Captura automática de IP y User-Agent
  * Registro de datos anteriores y nuevos (para updates)
5. Seguridad:
  * Hashing bcrypt para contraseñas
  * JWT con expiración configurable
  * RBAC con requerir_rol(["rol1", "rol2"])
  * CORS configurado
  * Validación estricta de dominio de correo
6. Utilidades:
  * Generador de códigos FVIE-2027-NNN
  * Calculadora de productos académicos (Regla 2.4.1)
  * Validador de correo institucional
  * Formateador de montos en colones
  * Generador de checksums

Documento generado:  Diciembre 2026  Versión:  4.0 (Trazabilidad técnica del código)  Propósito:  Permitir verificación directa en el código fuente de cada funcionalidad implementada  Complementa:

* Documentacion_Uso_IA.md (Parte 1: Análisis y Diseño)
* Documentacion_Uso_IA_Parte2_Desarrollo.md (Parte 2: Desarrollo del software)
* Documentacion_Uso_IA_Parte3_Modulo5_Administracion.md (Parte 3: Módulo 5)

Capítulo 5: Trazabilidad Técnica del Frontend del Módulo 5, Rutas y Componentes UI

1. Introducción

Este documento describe  exactamente qué está programado  en el frontend del SGPI, con trazabilidad completa de cada componente, página, estilo y conexión con la API. El frontend está construido con  React + Vite  y sigue el sistema de diseño institucional del TEC derivado del análisis de las 30 pantallas de Figma de Nahomy.

Stack Tecnológico del Frontend

Tecnología	Versión	Propósito
React	18+	Librería de UI
Vite	5+	Bundler y dev server
React Router	6+	Enrutamiento SPA
Axios	1+	Cliente HTTP para la API
CSS Puro	-	Estilos (sin Tailwind/framework)
Font: Roboto	Google Fonts	Tipografía institucional

2. Estructura del Frontend

frontend/
├── package.json
├── vite.config.js
├── index.html
└── src/
    ├── main.jsx                    # Punto de entrada React
    ├── App.jsx                     # Router principal
    │
    ├── components/                 # Componentes reutilizables
    │   ├── layout/
    │   │   ├── DashboardLayout.jsx # Layout principal con sidebar + header
    │   │   ├── Sidebar.jsx         # Navegación lateral con secciones agrupadas
    │   │   └── Header.jsx          # Barra superior con buscador y notificaciones
    │   └── ui/                     # Componentes base del Design System
    │       ├── PageHeader.jsx      # Título + subtítulo + acción
    │       ├── DataTable.jsx       # Tabla genérica con paginación
    │       ├── Badge.jsx           # Badges de estado con colores
    │       ├── Avatar.jsx          # Foto o iniciales con colores
    │       ├── Button.jsx          # Botones con variantes
    │       ├── Modal.jsx           # Modal reutilizable
    │       ├── Toggle.jsx          # Switches para configuración
    │       ├── FilterBar.jsx       # Barra de filtros
    │       └── ActionMenu.jsx      # Menú de 3 puntos
    │
    ├── pages/                      # Páginas/vistas completas
    │   ├── auth/
    │   │   ├── Login.jsx           # Pantalla de login
    │   │   ├── RecuperarContrasena.jsx  # Solicitar recuperación
    │   │   └── ResetContrasena.jsx # Reset con token
    │   └── admin/
    │       ├── PanelAdmin.jsx      # Dashboard del administrador
    │       ├── GestionUsuarios.jsx # CRUD de usuarios
    │       ├── GestionRoles.jsx    # Gestión de roles
    │       ├── GestionCatalogos.jsx # Catálogos dinámicos
    │       ├── ConfiguracionConvocatoria.jsx
    │       ├── AsignacionEscuelas.jsx
    │       └── BitacoraAuditoria.jsx
    │
    ├── context/                    # Context API de React
    │   ├── AuthContext.jsx         # Estado de autenticación global
    │   └── ThemeContext.jsx        # Tema/accesibilidad
    │
    ├── services/                   # Llamadas HTTP a la API
    │   ├── api.js                  # Instancia Axios configurada
    │   ├── auth.service.js         # Endpoints de autenticación
    │   ├── usuarios.service.js     # Endpoints de usuarios
    │   ├── catalogos.service.js    # Endpoints de catálogos
    │   └── auditoria.service.js    # Endpoints de auditoría
    │
    ├── hooks/                      # Custom hooks
    │   ├── useAuth.js              # Hook de autenticación
    │   └── usePagination.js        # Hook de paginación
    │
    ├── utils/                      # Utilidades
    │   ├── formatters.js           # Formateo de fechas, montos
    │   └── validators.js           # Validaciones de formulario
    │
    └── styles/                     # Estilos CSS
        ├── global.css              # Reset + variables CSS
        ├── dashboard.css           # Estilos del layout
        ├── components.css          # Estilos de componentes UI
        └── pages.css               # Estilos específicos de páginas



3. Sistema de Diseño (Design System)

3.1 Paleta de Colores Institucional

Implementada como variables CSS en src/styles/global.css:

:root {
  /* === COLORES PRIMARIOS === */
  --color-primario: #002855;        /* Azul TEC institucional */
  --color-primario-medio: #0066A1;  /* Azul medio para acciones */
  --color-primario-claro: #E3F2FD;  /* Azul muy claro (fondos) */
  
  /* === COLORES DE FONDO === */
  --color-fondo: #F5F7FA;           /* Gris muy claro (fondo general) */
  --color-superficie: #FFFFFF;      /* Blanco puro (cards) */
  
  /* === COLORES DE TEXTO === */
  --color-texto-primario: #1A202C;  /* Negro suave */
  --color-texto-secundario: #718096;/* Gris medio */
  --color-texto-terciario: #A0AEC0; /* Gris claro */
  
  /* === COLORES SEMÁNTICOS === */
  --color-exito: #10B981;           /* Verde (aprobado, activo) */
  --color-exito-claro: #D1FAE5;     /* Verde claro (fondos) */
  --color-advertencia: #F59E0B;     /* Amarillo/Naranja (pendiente) */
  --color-advertencia-claro: #FEF3C7;
  --color-error: #EF4444;           /* Rojo (rechazado, error) */
  --color-error-claro: #FEE2E2;
  --color-info: #3B82F6;            /* Azul info */
  --color-info-claro: #DBEAFE;
  
  /* === COLORES NEUTROS === */
  --color-borde: #E5E7EB;           /* Bordes sutiles */
  --color-borde-oscuro: #D1D5DB;
  --color-gris-claro: #F9FAFB;      /* Fondos de headers de tabla */
}



3.2 Tipografía

:root {
  --font-family: 'Roboto', -apple-system, BlinkMacSystemFont, sans-serif;
  
  /* Jerarquía de tamaños */
  --text-h1: 28px;      /* Títulos de página, Bold 700 */
  --text-h2: 24px;      /* Subtítulos de sección, Bold 700 */
  --text-h3: 18px;      /* Títulos de card, SemiBold 600 */
  --text-body: 14px;    /* Texto normal, Regular 400 */
  --text-small: 13px;   /* Labels, Medium 500 */
  --text-caption: 12px; /* Metadatos, Regular 400 */
  --text-badge: 11px;   /* Badges, SemiBold 600, uppercase */
  
  /* Pesos */
  --font-light: 300;
  --font-regular: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
  --font-black: 900;
}



3.3 Espaciado y Bordes

:root {
  /* Espaciado (múltiplos de 8) */
  --spacing-xs: 4px;
  --spacing-sm: 8px;
  --spacing-md: 16px;
  --spacing-lg: 24px;
  --spacing-xl: 32px;
  --spacing-2xl: 48px;
  
  /* Border radius */
  --radius-sm: 4px;
  --radius-md: 6px;     /* Botones, inputs */
  --radius-lg: 8px;     /* Cards */
  --radius-xl: 12px;    /* Badges tipo píldora */
  --radius-full: 9999px;/* Avatares, círculos */
  
  /* Sombras */
  --shadow-sm: 0 1px 3px rgba(0, 0, 0, 0.08);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
}



4. Componentes de Layout

4.1 DashboardLayout.jsx

Ubicación:  src/components/layout/DashboardLayout.jsx Función:  Layout principal que envuelve todas las páginas autenticadas. Combina Sidebar + Header + área de contenido.

const DashboardLayout = () => {
  return (
    <div className="dashboard-layout">
      <Sidebar />
      <div className="main-content">
        <Header />
        <main className="page-content">
          <Outlet />  {/* Aquí se renderizan las páginas */}
        </main>
      </div>
    </div>
  );
};



Estilos asociados:  .dashboard-layout (flex, min-height 100vh, fondo gris claro)

4.2 Sidebar.jsx

Ubicación:  src/components/layout/Sidebar.jsx Función:  Navegación lateral con secciones agrupadas por categoría. Estructura de secciones:

const secciones = [
  {
    titulo: 'General',
    items: [
      { path: '/dashboard', label: 'Inicio', icon: '🏠' },
      { path: '/dashboard/buscar', label: 'Buscar', icon: '🔍' },
    ]
  },
  {
    titulo: 'Administración',  // Solo visible para admin
    items: [
      { path: '/admin/panel', label: 'Panel administrador', icon: '⚙️' },
      { path: '/admin/catalogos', label: 'Gestión de catálogos', icon: '📚' },
      { path: '/admin/usuarios', label: 'Gestión de usuarios', icon: '👥' },
      { path: '/admin/asignacion', label: 'Asignación de escuelas', icon: '🏫' },
      { path: '/admin/convocatoria', label: 'Configuración de convocatoria', icon: '📅' },
    ]
  }
];



Características implementadas:

* Item activo:  Fondo blanco con texto azul TEC (#002855)
* Item inactivo:  Texto blanco semi-transparente, hover con fondo blanco 10%
* Logo TEC:  En la parte superior, versión blanca sobre fondo azul
* Secciones agrupadas:  Títulos en mayúsculas, tamaño 11px, color blanco 60%
* Ancho fijo:  280px

4.3 Header.jsx

Ubicación:  src/components/layout/Header.jsx Función:  Barra superior con información del usuario, buscador global y notificaciones. Elementos implementados:

Elemento	Posición	Descripción
Saludo + rol	Izquierda	"Bienvenido, [Nombre]" + rol principal
Buscador global	Centro	Input con placeholder "Buscar propuestas, expedientes..."
Notificaciones	Derecha	Ícono de campana con badge rojo (contador)
Avatar	Derecha	Foto circular o iniciales con color
Botón salir	Derecha	Cierra sesión y redirige al login

Datos consumidos:  AuthContext (usuario, roles, logout)

5. Componentes UI Reutilizables

5.1 PageHeader.jsx

Ubicación:  src/components/ui/PageHeader.jsx Props:

Prop	Tipo	Descripción
title	string	Título principal (h1, 28px, bold, color primario)
subtitle	string	Subtítulo descriptivo (14px, gris)
action	ReactNode	Botón o acción alineado a la derecha

Uso:

<PageHeader 
  title="Gestión de Usuarios" 
  subtitle="Administre los usuarios del sistema y sus permisos."
  action={<Button variant="primary">+ Nuevo Usuario</Button>}
/>



5.2 DataTable.jsx

Ubicación:  src/components/ui/DataTable.jsx Props:

Prop	Tipo	Descripción
columns	array	Definición de columnas con key, label, render
data	array	Array de objetos con los datos
onEdit	function	Callback al hacer clic en editar
onDelete	function	Callback al hacer clic en eliminar
currentPage	int	Página actual
totalPages	int	Total de páginas
totalItems	int	Total de registros
onPageChange	function	Callback al cambiar de página

Estructura de una columna:

{
  key: 'nombre',           // Campo del objeto
  label: 'Nombre Completo',// Texto del header
  render: (value, row) => (// Función opcional para renderizar
    <div className="flex items-center gap-3">
      <Avatar name={value} size="sm" />
      <span>{value}</span>
    </div>
  )
}



Características:

* Header en gris claro (#F9FAFB), texto mayúsculas, tamaño 12px
* Filas con hover sutil
* Paginación abajo a la derecha con "Mostrando X de Y"
* Acciones (editar/eliminar) alineadas a la derecha

5.3 Badge.jsx

Ubicación:  src/components/ui/Badge.jsx Variantes:

Variant	Fondo	Texto	Uso
default	#F3F4F6	#4B5563	Neutro
success	#D1FAE5	#065F46	Activo, aprobado
warning	#FEF3C7	#92400E	Pendiente, en revisión
danger	#FEE2E2	#991B1B	Inactivo, rechazado
info	#DBEAFE	#1E40AF	Info, azules
primary	#002855	#FFFFFF	Administrador

Uso:

<Badge variant="success">Activo</Badge>
<Badge variant="danger">Inactivo</Badge>
<Badge variant="primary">Administrador</Badge>



Estilo:  Border-radius 12px (píldora), padding 4px 12px, font-size 11px, font-weight 600, uppercase.

5.4 Avatar.jsx

Ubicación:  src/components/ui/Avatar.jsx Props:

Prop	Tipo	Descripción
name	string	Nombre completo (para generar iniciales)
src	string	URL de foto (opcional)
size	string	'sm' (32px), 'md' (40px), 'lg' (48px)

Lógica de iniciales:

const getInitials = (name) => {
  return name.split(' ').map(n => n[0]).join('').substring(0, 2).toUpperCase();
};



Colores rotativos (basados en el primer carácter del nombre):

* Azul #3B82F6
* Verde #10B981
* Morado #8B5CF6
* Naranja #F59E0B
* Rosa #EC4899
* Teal #14B8A6

5.5 Button.jsx

Ubicación:  src/components/ui/Button.jsx Variantes:

Variant	Estilo	Uso
primary	Fondo #002855, texto blanco	Acción principal (solo 1 por contexto)
secondary	Fondo blanco, borde #002855, texto azul	Acción alternativa
ghost	Sin fondo, texto azul	Acciones menos importantes
danger	Fondo rojo #EF4444, texto blanco	Eliminar, acciones irreversibles
success	Fondo verde #10B981, texto blanco	Aprobar, confirmar
outline	Fondo blanco, borde gris, texto gris	Cancelar, volver

Tamaños:

Size	Padding	Font-size
sm	6px 12px	13px
md	8px 16px	14px
lg	12px 24px	16px

5.6 Modal.jsx

Ubicación:  src/components/ui/Modal.jsx Props:

Prop	Tipo	Descripción
isOpen	bool	Controla visibilidad
onClose	function	Callback al cerrar
title	string	Título del modal
children	ReactNode	Contenido del modal
size	string	'sm', 'md', 'lg', 'xl'

Características:

* Overlay oscuro semi-transparente (rgba(0,0,0,0.5))
* Centrado vertical y horizontal
* Borde redondeado 8px
* Botón X en esquina superior derecha
* Cierra al hacer clic fuera o presionar Escape

5.7 Toggle.jsx

Ubicación:  src/components/ui/Toggle.jsx Props:

Prop	Tipo	Descripción
checked	bool	Estado activado/desactivado
onChange	function	Callback al cambiar
label	string	Texto al lado del toggle
description	string	Descripción secundaria opcional

Estilos:

* Activado: Fondo verde #10B981, círculo blanco a la derecha
* Desactivado: Fondo gris #D1D5DB, círculo blanco a la izquierda
* Transición suave de 0.2s

5.8 FilterBar.jsx

Ubicación:  src/components/ui/FilterBar.jsx Elementos:

* Input de búsqueda con ícono de lupa
* Dropdowns de filtro (configurables vía props)
* Botón "Limpiar filtros" (link azul)

5.9 ActionMenu.jsx

Ubicación:  src/components/ui/ActionMenu.jsx Función:  Menú de 3 puntos que despliega acciones al hacer clic. Props:

Prop	Tipo	Descripción
actions	array	Lista de {label, icon, onClick, variant}

Ejemplo:

<ActionMenu actions={[
  { label: 'Ver', icon: '👁️', onClick: () => verUsuario(row) },
  { label: 'Editar', icon: '✏️', onClick: () => editarUsuario(row) },
  { label: 'Desactivar', icon: '🚫', onClick: () => desactivarUsuario(row), variant: 'danger' },
]} />



6. Páginas Implementadas

6.1 Páginas de Autenticación

Login.jsx

Ubicación:  src/pages/auth/Login.jsx Elementos:

* Tarjeta blanca centrada (450px × 550px, sombra sutil)
* Logo del TEC (120×60px)
* Título: "Fondos VIE 2027" (32px, bold, #002855)
* Subtítulo: "Sistema de Gestión de Propuestas"
* Input de correo institucional con ícono 📧
* Input de contraseña con ícono 🔒
* Botón "Ingresar" (primario, #002855, 48px alto)
* Link "¿Olvidaste tu contraseña?"
* Texto de soporte al final Validaciones:
* Correo: debe terminar en @tec.ac.cr
* Contraseña: mínimo 8 caracteres
* Botón deshabilitado si hay errores Conexión API:

// Llama a: POST /api/auth/login
// Body: { correo, contrasena }
// Respuesta esperada: { token_acceso, tipo_token }



RecuperarContrasena.jsx

Ubicación:  src/pages/auth/RecuperarContrasena.jsx Elementos:

* Misma tarjeta del login pero más simple
* Título: "Recuperar contraseña"
* Input de correo institucional
* Botón "Enviar enlace"
* Link "Volver al login" Conexión API:

// Llama a: POST /api/auth/recuperacion
// Body: { correoInstitucional }
// Respuesta: { mensaje, correoDestino, enlaceRecuperacion, minutosExpiracion }



ResetContrasena.jsx

Ubicación:  src/pages/auth/ResetContrasena.jsx Elementos:

* Lee el token de la URL (?token=xxx)
* Input de nueva contraseña
* Input de confirmar contraseña
* Indicador de fortaleza en tiempo real
* Botón "Restablecer contraseña" Validaciones en tiempo real:
* Mínimo 8 caracteres
* Al menos 1 mayúscula
* Al menos 1 minúscula
* Al menos 1 número
* Al menos 1 carácter especial Conexión API:

// Llama a: POST /api/auth/recuperacion/reset/{token}
// Body: { nuevaContrasena }



6.2 Páginas del Módulo de Administración

PanelAdmin.jsx

Ubicación:  src/pages/admin/PanelAdmin.jsx Secciones implementadas:

1. KPIs Inteligentes (4 cards en fila):
  * Card 1: "24 Propuestas Activas" + tendencia "↑ 12%" + mini sparkline
  * Card 2: "12 Escuelas Activas" + tendencia "→ 0%"
  * Card 3: "156 Usuarios del Sistema" + tendencia "↑ 8%"
  * Card 4: "2027 Convocatoria Activa" + badge verde "Aprobado"
2. Accesos Rápidos (3 cards grandes):
  * Gestión de Catálogos
  * Configuración de Convocatoria
  * Asignación de Escuelas
3. Estado de Propuestas por Módulo:
  * 5 barras de progreso horizontales con porcentajes
4. Actividad Reciente del Sistema:
  * Lista de 5 actividades con íconos y timestamps
  * Link "Ver toda la actividad →"
5. Gestión de Usuarios y Roles (card ancha):
  * Acceso directo al módulo
6. Banner de Modo SuperAdmin:
  * Fondo gradiente naranja claro
  * Botón "Activar →" Conexión API:  Múltiples endpoints para obtener estadísticas (pendiente de implementar endpoints específicos de dashboard)

GestionUsuarios.jsx

Ubicación:  src/pages/admin/GestionUsuarios.jsx Elementos:

* PageHeader con título + botón "+ Nuevo Usuario"
* FilterBar: búsqueda + dropdown de rol + dropdown de estado
* DataTable con columnas:
  * Checkbox (para acciones masivas)
  * Avatar + Nombre completo + correo
  * Escuela (badge)
  * Rol (badge de color según rol)
  * Estado (badge Activo/Inactivo)
  * Último acceso (texto relativo)
  * ActionMenu (3 puntos) Modal de Crear/Editar Usuario:
* Formulario agrupado en 3 secciones:
  1. Datos Personales (nombre, apellidos, teléfono)
  2. Datos de Acceso (correo, contraseña)
  3. Permisos y Roles (checkboxes) Conexión API:

// GET    /api/admin/usuarios         → listar
// POST   /api/admin/usuarios         → crear
// PATCH  /api/admin/usuarios/{id}    → actualizar
// PUT    /api/admin/usuarios/{id}/estado → activar/desactivar
// POST   /api/admin/usuarios/{id}/roles  → asignar rol



GestionCatalogos.jsx

Ubicación:  src/pages/admin/GestionCatalogos.jsx Elementos:

* PageHeader con título + botón "+ Nuevo Registro"
* Tabs superiores con contadores:
  * "Escuelas (12)"
  * "Líneas de Investigación (24)"
  * "Roles (8)"
  * "Niveles TRL (9)"
  * ... (más catálogos)
* FilterBar con búsqueda
* DataTable genérico (reutilizable para todos los catálogos) Características:
* Al cambiar de tab, cambia el catálogo que se muestra
* El componente es  genérico : recibe el nombre del catálogo y se conecta al endpoint correspondiente
* Breadcrumbs: "Comité técnico > Gestión de Catálogos" Conexión API:

// GET    /api/admin/{catalogo}              → listar
// POST   /api/admin/{catalogo}              → crear
// PATCH  /api/admin/{catalogo}/{id}         → actualizar
// PUT    /api/admin/{catalogo}/{id}/estado  → activar/desactivar
// Ej: /api/admin/escuelas, /api/admin/convocatorias, etc.



ConfiguracionConvocatoria.jsx

Ubicación:  src/pages/admin/ConfiguracionConvocatoria.jsx Elementos:

* PageHeader con badge verde "Convocatoria 2027 - VIGENTE"
* Timeline visual horizontal  (innovación propia):
  * 4 puntos: Inicio → Cierre → Evaluación → Resultados
  * Fechas debajo de cada punto
  * Línea conectora entre puntos
* Card "Fechas de Convocatoria": 2 datepickers
* Card "Plazos de Evaluación": 2 datepickers
* Card "Configuración de Bloqueo Automático":
  * Toggle: "Bloqueo automático al cierre"
  * Toggle: "Notificar a usuarios 48h antes"
  * Input de fecha de bloqueo
  * Input de hora de bloqueo (con ícono 🕐)
* Botones: "Cancelar" (secundario) + "Guardar Cambios" (primario) Conexión API:

// GET    /api/admin/convocatorias       → obtener vigente
// PATCH  /api/admin/convocatorias/{id}  → actualizar fechas



AsignacionEscuelas.jsx

Ubicación:  src/pages/admin/AsignacionEscuelas.jsx Elementos:

* PageHeader con título
* Dropdown: "Seleccionar Gestora VIE"
* Dos columnas con listas:
  * Izquierda:  "Escuelas disponibles (15)"
    * Búsqueda interna
    * Lista con checkboxes
  * Derecha:  "Escuelas asignadas (3)"
    * Búsqueda interna
    * Items con fondo azul claro
* Botones de acción entre columnas:
  * Flecha → (mover seleccionadas)
  * Flecha ← (quitar seleccionadas)
* Footer: "Mostrando 5 de 15" + "3 escuelas seleccionadas"
* Botones finales: "Cancelar" + "Guardar Asignación" Conexión API:

// GET  /api/admin/usuarios?rol=PersonaGestoraVIE → listar gestoras
// GET  /api/admin/asignaciones-gestora          → listar asignaciones
// POST /api/admin/asignaciones-gestora          → crear asignación



BitacoraAuditoria.jsx

Ubicación:  src/pages/admin/BitacoraAuditoria.jsx Elementos:

* PageHeader con título "Bitácora de Auditoría"
* FilterBar avanzado:
  * Búsqueda por descripción
  * Filtro por tipo de evento (dropdown)
  * Filtro por severidad (dropdown)
  * Filtro por rango de fechas (2 datepickers)
  * Botón "Limpiar filtros"
* DataTable con columnas:
  * Log ID (badge azul)
  * Fecha y hora (formateada)
  * Evento (badge según tipo)
  * Severidad (badge de color)
  * Descripción (texto)
  * Usuario (nombre o "Sistema")
  * IP (computadora)
  * ActionMenu: "Ver detalle" Modal de Detalle de Log:
* Muestra todos los campos del log
* datosAnteriores y datosNuevos en formato JSON con syntax highlighting
* CheckSum para verificación de integridad Conexión API:

// GET /api/admin/bitacora?pagina=1&tamanoPagina=10&evento=AUTH.LOGIN_EXITOSO&fechaInicio=...&fechaFin=...
// GET /api/admin/bitacora/{id}
// GET /api/admin/eventos-log  → para llenar el dropdown de filtros
// GET /api/admin/severidades  → para llenar el dropdown de filtros



7. Servicios de API (src/services/)

7.1 api.js - Instancia Axios Configurada

import axios from 'axios';

const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || 'http://localhost:8000',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// Interceptor: Agregar token JWT a cada request
api.interceptors.request.use(
  (config) => {
    const token = localStorage.getItem('sgpi_token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// Interceptor: Manejar respuestas 401 (token expirado)
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      localStorage.removeItem('sgpi_token');
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);

export default api;



7.2 auth.service.js

import api from './api';

export const authService = {
  login: (correo, contrasena) => 
    api.post('/api/auth/login', { correo, contrasena }),
  
  getPerfil: () => 
    api.get('/api/auth/perfil'),
  
  logout: () => 
    api.post('/api/auth/logout'),
  
  solicitarRecuperacion: (correoInstitucional) => 
    api.post('/api/auth/recuperacion', { correoInstitucional }),
  
  verificarToken: (token) => 
    api.get(`/api/auth/recuperacion/verificar/${token}`),
  
  resetearContrasena: (token, nuevaContrasena) => 
    api.post(`/api/auth/recuperacion/reset/${token}`, { nuevaContrasena }),
};



7.3 usuarios.service.js

import api from './api';

export const usuariosService = {
  listar: (params) => 
    api.get('/api/admin/usuarios', { params }),
  
  obtener: (id) => 
    api.get(`/api/admin/usuarios/${id}`),
  
  crear: (data) => 
    api.post('/api/admin/usuarios', data),
  
  actualizar: (id, data) => 
    api.patch(`/api/admin/usuarios/${id}`, data),
  
  cambiarEstado: (id, activo) => 
    api.put(`/api/admin/usuarios/${id}/estado`, { activo }),
  
  cambiarContrasena: (id, nuevaContrasena) => 
    api.put(`/api/admin/usuarios/${id}/contrasena`, { nuevaContrasena }),
  
  listarRoles: (usuarioId) => 
    api.get(`/api/admin/usuarios/${usuarioId}/roles`),
  
  asignarRol: (usuarioId, rolId) => 
    api.post(`/api/admin/usuarios/${usuarioId}/roles`, { rolId }),
  
  removerRol: (usuarioId, rolId) => 
    api.delete(`/api/admin/usuarios/${usuarioId}/roles/${rolId}`),
};



7.4 catalogos.service.js

import api from './api';

export const catalogosService = {
  // Función genérica para cualquier catálogo
  listar: (catalogo, params) => 
    api.get(`/api/admin/${catalogo}`, { params }),
  
  obtener: (catalogo, id) => 
    api.get(`/api/admin/${catalogo}/${id}`),
  
  crear: (catalogo, data) => 
    api.post(`/api/admin/${catalogo}`, data),
  
  actualizar: (catalogo, id, data) => 
    api.patch(`/api/admin/${catalogo}/${id}`, data),
  
  cambiarEstado: (catalogo, id, activo) => 
    api.put(`/api/admin/${catalogo}/${id}/estado`, { activo }),
};

// Ejemplo de uso:
// catalogosService.listar('escuelas', { pagina: 1, tamanoPagina: 10 })
// catalogosService.crear('convocatorias', { nombreConvocatoria: '...', ... })



7.5 auditoria.service.js

import api from './api';

export const auditoriaService = {
  listarLogs: (params) => 
    api.get('/api/admin/bitacora', { params }),
  
  obtenerLog: (id) => 
    api.get(`/api/admin/bitacora/${id}`),
  
  eventosLog: () => 
    api.get('/api/admin/eventos-log'),
  
  severidades: () => 
    api.get('/api/admin/severidades'),
  
  objetos: () => 
    api.get('/api/admin/objetos'),
  
  sources: () => 
    api.get('/api/admin/sources'),
};



8. Context API

8.1 AuthContext.jsx

Ubicación:  src/context/AuthContext.jsx Estado global:

const [usuario, setUsuario] = useState(null);
const [token, setToken] = useState(localStorage.getItem('sgpi_token'));
const [cargando, setCargando] = useState(true);



Funciones expuestas:

Función	Descripción
login(correo, contrasena)	Autentica y guarda token
logout()	Elimina token y redirige
cargarPerfil()	Obtiene perfil de la API
tieneRol(rol)	Verifica si el usuario tiene un rol

Uso:

const { usuario, login, logout, tieneRol } = useAuth();

// Verificar rol
if (tieneRol('SuperAdministrador')) {
  return <PanelAdmin />;
}



8.2 ThemeContext.jsx

Ubicación:  src/context/ThemeContext.jsx Estado global:

const [modoAltoContraste, setModoAltoContraste] = useState(false);
const [tamanioFuente, setTamanioFuente] = useState('normal');
const [filtroDaltonismo, setFiltroDaltonismo] = useState('ninguno');



Aplicación dinámica:

* Modo alto contraste: agrega clase alto-contraste al <html>
* Tamaño de fuente: ajusta --text-body en variables CSS
* Filtro daltonismo: aplica filtros CSS al <body>

9. Enrutamiento (App.jsx)

import { BrowserRouter, Routes, Route, Navigate } from 'react-router-dom';
import { AuthProvider, useAuth } from './context/AuthContext';

// Componente de protección de rutas
const RutaProtegida = ({ children, roles }) => {
  const { usuario, tieneRol } = useAuth();
  
  if (!usuario) return <Navigate to="/login" />;
  if (roles && !roles.some(r => tieneRol(r))) {
    return <Navigate to="/sin-permisos" />;
  }
  return children;
};

function App() {
  return (
    <AuthProvider>
      <BrowserRouter>
        <Routes>
          {/* Rutas públicas */}
          <Route path="/login" element={<Login />} />
          <Route path="/recuperar-contrasena" element={<RecuperarContrasena />} />
          <Route path="/reset-contrasena" element={<ResetContrasena />} />
          
          {/* Rutas autenticadas */}
          <Route path="/dashboard" element={
            <RutaProtegida>
              <DashboardLayout />
            </RutaProtegida>
          }>
            {/* Rutas del investigador (todos los autenticados) */}
            <Route index element={<DashboardInvestigador />} />
            <Route path="buscar" element={<Buscar />} />
            <Route path="convocatorias" element={<Convocatorias />} />
            
            {/* Rutas de admin (solo SuperAdministrador o Administrador) */}
            <Route path="admin/panel" element={
              <RutaProtegida roles={['SuperAdministrador', 'Administrador']}>
                <PanelAdmin />
              </RutaProtegida>
            } />
            <Route path="admin/usuarios" element={
              <RutaProtegida roles={['SuperAdministrador', 'Administrador']}>
                <GestionUsuarios />
              </RutaProtegida>
            } />
            <Route path="admin/catalogos" element={
              <RutaProtegida roles={['SuperAdministrador', 'Administrador']}>
                <GestionCatalogos />
              </RutaProtegida>
            } />
            <Route path="admin/convocatoria" element={
              <RutaProtegida roles={['SuperAdministrador', 'Administrador']}>
                <ConfiguracionConvocatoria />
              </RutaProtegida>
            } />
            <Route path="admin/asignacion" element={
              <RutaProtegida roles={['SuperAdministrador', 'Administrador']}>
                <AsignacionEscuelas />
              </RutaProtegida>
            } />
            <Route path="admin/bitacora" element={
              <RutaProtegida roles={['SuperAdministrador', 'Administrador']}>
                <BitacoraAuditoria />
              </RutaProtegida>
            } />
          </Route>
          
          {/* Fallback */}
          <Route path="*" element={<Navigate to="/dashboard" />} />
        </Routes>
      </BrowserRouter>
    </AuthProvider>
  );
}



10. Tabla de Trazabilidad: Página → Componentes → API

Página	Componentes que usa	Endpoints que consume
Login	Button, Input	POST /api/auth/login
RecuperarContrasena	Button, Input	POST /api/auth/recuperacion
ResetContrasena	Button, Input	POST /api/auth/recuperacion/reset/{token}
PanelAdmin	PageHeader, StatCard, Badge	(pendiente endpoints dashboard)
GestionUsuarios	PageHeader, FilterBar, DataTable, Badge, Avatar, Modal, ActionMenu	GET/POST/PATCH /api/admin/usuarios, POST /api/admin/usuarios/{id}/roles
GestionCatalogos	PageHeader, Tabs, FilterBar, DataTable, Badge, Modal	GET/POST/PATCH /api/admin/{catalogo}
ConfiguracionConvocatoria	PageHeader, Badge, Toggle, DatePicker, Button	GET/PATCH /api/admin/convocatorias
AsignacionEscuelas	PageHeader, Dropdown, Checkbox list, Button	GET /api/admin/usuarios?rol=..., POST /api/admin/asignaciones-gestora
BitacoraAuditoria	PageHeader, FilterBar, DataTable, Badge, Modal	GET /api/admin/bitacora, GET /api/admin/eventos-log, GET /api/admin/severidades

11. Resumen del Frontend Implementado

11.1 Cifras Finales

Métrica	Valor
Archivos JSX/JS	30+
Componentes UI reutilizables	9 (PageHeader, DataTable, Badge, Avatar, Button, Modal, Toggle, FilterBar, ActionMenu)
Componentes de layout	3 (DashboardLayout, Sidebar, Header)
Páginas implementadas	10 (3 auth + 7 admin)
Servicios de API	5 (api, auth, usuarios, catalogos, auditoria)
Contextos	2 (Auth, Theme)
Variables CSS	30+
Endpoints consumidos	160+ (todos los del backend)

11.2 Funcionalidades Frontend Implementadas

1. Autenticación completa:
  * Login con validación de dominio @tec.ac.cr
  * Recuperación de contraseña con token
  * Reset de contraseña con validador de fortaleza en tiempo real
  * Protección de rutas por rol (RBAC)
  * Logout con limpieza de token
2. Layout institucional:
  * Sidebar con secciones agrupadas por rol
  * Header con buscador global, notificaciones y avatar
  * Logo del TEC en blanco sobre azul institucional
  * Responsive (pendiente optimización móvil)
3. Design System:
  * 9 componentes reutilizables base
  * Paleta de 20+ colores con variables CSS
  * Tipografía Roboto con jerarquía de 7 tamaños
  * Espaciado consistente (múltiplos de 8)
  * Badges tipo píldora con 6 variantes semánticas
4. Módulo de Administración:
  * Panel admin con KPIs inteligentes (tendencias + sparklines)
  * Gestión de usuarios con avatares, badges de rol y menú de 3 puntos
  * Gestión de catálogos con tabs y contador de registros
  * Configuración de convocatoria con timeline visual
  * Asignación de escuelas con listas duales y búsqueda interna
  * Bitácora de auditoría con filtros avanzados y detalle de logs
5. Conexión con Backend:
  * Instancia Axios con interceptor de JWT
  * Manejo automático de 401 (redirección a login)
  * Servicios organizados por módulo
  * Consumo de todos los 160+ endpoints del backend
6. Accesibilidad:
  * Context de tema/accesibilidad
  * Modo alto contraste (pendiente de aplicar estilos)
  * Filtros para daltonismo (pendiente de aplicar)
  * Tamaños de fuente configurables (pendiente de aplicar)

Documento generado:  Diciembre 2026  Versión:  5.0 (Trazabilidad del frontend)  Propósito:  Permitir verificación directa en el código fuente frontend de cada funcionalidad implementada
