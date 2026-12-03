Reporte 3: Arquitectura Cloud, Almacenamiento S3 y Módulos Institucionales

Este volumen reúne la evolución de infraestructura y refactorización arquitectónica del SGPI. Contempla la migración a la nube híbrida (Supabase PostgreSQL + Render FastAPI + Vercel React), el módulo de gestión del Consejo de Escuela y Acuerdos (Form-07/Form-08), la consolidación del Expediente Completo de Propuestas, la resolución definitiva de problemas de duplicidad de archivos mediante la lógica UPSERT y hashing de checksums en S3, y la migración de base de datos de la relación Escuelas-Campus de 1:N a N:N con filtros de paginación backend.

Capítulo 1: Evaluación Inicial de Migración Cloud, Seed Data y Pruebas Preliminares

1. Introducción

Este documento cubre las últimas etapas del proyecto: la evaluación de migración a la nube (Supabase), la generación del plan de pruebas completo, la creación y depuración del seed data para pruebas, la ejecución de las primeras fases de pruebas, y los múltiples bugs corregidos durante las mismas.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
36	Evaluación de migración a Supabase	Alto (análisis arquitectónico)	0
37	Integración con GitHub	Medio (clarificación de capacidades)	1 (malentendido sobre hosting)
38	Plan de pruebas completo	Alto (generación de 150+ casos)	0
39	Generación de seed data SQL	Total (generación de script)	5+ (constraints, comillas, catálogos)
40	Corrección de catálogos incompatibles	Alto (auditoría cruzada)	18+ catálogos con nombres incorrectos
41	Corrección de constraints UNIQUE	Alto (diagnóstico PostgreSQL)	8 constraints faltantes
42	Ejecución de pruebas Fase 1	Bajo (validación manual)	0 (pasó)
43	Ejecución de pruebas Fase 2	Medio (diagnóstico de bugs)	5 bugs detectados
44	Corrección de bug en notificaciones	Medio (diagnóstico)	1 (getUsuarioId → usuarioId)
45	Corrección de validación TRL	Medio (mejora UX)	1 (mensaje en inglés)
46	Corrección de form de usuarios	Alto (rediseño de componente)	2 (pérdida de foco, teléfono con letras)
47	Corrección de revocación de roles	Alto (implementación faltante)	1 (endpoint no existía)

3. Detalle por Etapa

ETAPA 36: Evaluación de Migración a Supabase

Qué se hizo con IA

* Análisis de viabilidad  de migrar el proyecto a Supabase, evaluando cada componente:
  * Base de datos: MUY BAJA complejidad (Supabase es PostgreSQL nativo)
  * Backend FastAPI: BAJA a MEDIA (arquitectura híbrida recomendada)
  * Autenticación: MEDIA (Supabase Auth integrado)
  * Almacenamiento de archivos: BAJA (Supabase Storage)
* Recomendación de arquitectura híbrida : Mantener FastAPI como cerebro de negocio, usar Supabase solo como infraestructura (BD + Storage + Auth).
* Plan de Prueba de Concepto (PoC)  en 5 pasos.

Decisiones humanas

* No reescribir el backend en JavaScript : El usuario descartó la opción de Edge Functions porque toda la lógica ya está en Python.
* Presupuesto cero : La decisión se tomó considerando que es un proyecto académico sin presupuesto para servicios en la nube.

Prompts representativos

"Mi equipo y yo ocupamos ver que tan complicado seria subir nuestro proyecto actual a Supabase"

ETAPA 37: Integración con GitHub

Qué se hizo con IA

* Clarificación del malentendido común : Muchos desarrolladores creen que "Connect to GitHub" en Supabase significa que alojará la app completa.  Esto es falso.
* Explicación de las dos funciones reales :
  1. Gestión de migraciones de BD (Supabase CLI) - ALTAMENTE RECOMENDADO
  2. Edge Functions en JavaScript - NO NECESARIO (ya tienen FastAPI)
* Propuesta de arquitectura real de despliegue :
  * Frontend (React) → Vercel/Netlify (conectado a GitHub)
  * Backend (FastAPI) → Render/Railway (conectado a GitHub)
  * Base de Datos → Supabase (con Supabase CLI para migraciones)

Alucinación corregida

* La IA inicialmente no aclaró que Supabase  NO es un servicio de hosting general . El usuario tuvo que preguntar específicamente para obtener la aclaración correcta.

Prompts representativos

"Podemos conectarlo a github como da la opcion la pagina? que tan factible es"

ETAPA 38: Plan de Pruebas Completo

Qué se hizo con IA

* Generación de un plan de pruebas exhaustivo  con  150+ casos de prueba  organizados en 7 fases:
  1. Formulación de la propuesta (28 casos)
  2. Revisión Centro de Vinculación (9 casos)
  3. Evaluación Comité Técnico (19 casos)
  4. Aprobación Consejo de Escuela (13 casos)
  5. Validación y Resolución VIE (20 casos)
  6. Aceptación y Ejecución (16 casos)
  7. Seguimiento y Cierre (13 casos)
* Pruebas transversales : Seguridad (5), Notificaciones (4), Rendimiento (4), Accesibilidad (4), Integración (4)
* Criterios de aceptación  y  cronograma de pruebas  (Junio-Noviembre 2026)

Características del plan

* Narrativa del ciclo de vida : Cada fase incluye un escenario narrativo con personajes ficticios (Dr. Andrés Vargas) que recorre el sistema completo.
* Tareas diarias : Cada fase descompone las acciones en tareas específicas con casos de prueba asociados.
* Identificadores únicos : Cada caso tiene un ID (TC-FORM-001, TC-COMITE-001, etc.) para trazabilidad.

Prompts representativos

"puedes ayudarme a generar un plan de pruebas narrandome el ciclo de vida de una propuesta en el sistema sumado a las tareas diarias que se realizan en este"

ETAPA 39: Generación de Seed Data SQL

Qué se hizo con IA

* Generación de un script SQL completo  (~250+ registros) para preparar la base de datos para pruebas:
  * 22 catálogos base (Campus, Escuelas, TiposHora, Roles, Estados, etc.)
  * 21 usuarios con los 13 roles institucionales
  * 17 permisos asignados a roles
  * 1 convocatoria 2027 con 10 etapas
  * 7 propuestas en diferentes estados del ciclo de vida
  * 3 propuestas con contenido Form-04 completo
  * 13 actividades con riesgos y medidas de mitigación
  * 14 productos académicos comprometidos
  * 4 evaluaciones completadas con detalle de puntajes
  * 6 dictámenes emitidos
  * 3 acuerdos de consejo firmados
  * 14 notificaciones enviadas
  * 8 logs de auditoría

Errores detectados durante la generación

Error 1: Valores sin comillas en SQL

* El script inicial tenía valores string sin comillas simples (ej. Cartago en lugar de 'Cartago').
* Corrección:  El usuario detectó:  "vigila que el script no use comillas" . Error 2: IDs hardcodeados vs autoincrement
* El script inicial forzaba IDs explícitos (ej. usuarioId = 2).
* Corrección:  El usuario solicitó:  "No fuerces ids, usa el autoincrement" . Error 3: ON CONFLICT sin constraints
* El script usaba ON CONFLICT DO NOTHING sin especificar columnas, causando error 42P10.
* Corrección:  Especificar columnas en ON CONFLICT (columna) DO NOTHING. Error 4: Constraint UNIQUE en ProductosAcademicos demasiado estricto
* El constraint (propuestaId, tipoProductoAcademicoId, objetivoEspecificoId) impedía múltiples productos del mismo tipo.
* Corrección:  Eliminar el constraint porque es válido tener múltiples productos del mismo tipo. Error 5: Nombres de catálogos incompatibles con el backend
* El seed data usaba nombres de catálogos que no coincidían con los que el backend busca por nombre exacto.
* Corrección:  Auditar todos los catálogos y alinearlos con 02_insert_catalogs.sql.

Prompts representativos

"Genera en base de datos por medio de un script, el estado que deberia tener la base para el momento en que se realizaria dichas pruebas no omitas cosas. Y vigila que el script no use comillas" "No fuerces ids, usa el autoincrement" "ERROR: there is no unique or exclusion constraint matching the ON CONFLICT specification" "Me referia a que revisaras las cosas reales y arreglaramos lo que estaba mal" "No que no existe tampoco es e constraint que usas"

ETAPA 40: Corrección de Catálogos Incompatibles

Qué se hizo con IA

* Auditoría cruzada exhaustiva  comparando el seed data con los catálogos del backend (02_insert_catalogs.sql).
* Identificación de 18+ catálogos con nombres incorrectos  que romperían el backend: | Catálogo | Nombre en seed data (incorrecto) | Nombre en backend (correcto) | | ------ | ------ | ------ | | TiposEvaluacion | RUBRICA_FORTALECIMIENTO | Vinculacion | | TiposEvaluacion | RUBRICA_INV_BASICA_APLICADA | ComiteTecnico | | EstadosEvaluacion | PENDIENTE | Borrador | | EstadosEvaluacion | EN_PROGRESO | Enviada | | TiposRecomendacion | RECOMIENDA | Recomendar_Financiamiento | | Severidades | Informativa | INFO | | Objetos | 8 objetos genéricos | 40 objetos con IDs explícitos | | Sources | FRONTEND_WEB | Web_Frontend | | TiposEvento | 12 eventos genéricos | 71 eventos con IDs explícitos | | TiposDictamen | DICTAMEN_VINCULACION | Vinculacion | | EstadosAval | EN_TRAMITE | (no existe en backend) | | TamaniosFuente | Pequeno | Normal (16px) | | CanalesComunicacion | SISTEMA | Interno_Sistema | | FiltrosDaltonismo | NINGUNO | Ninguno | | TiposNotificacion | ESTADO_PROPUESTA | Asignacion_Evaluacion | | RubrosPropuesta | MATERIAL_OFICINA | 1-01-01: Alquileres | | EntidadesEmisoras | SENACYT, CONICYT, NSF | Fundacion_CRUSA, BID | | EntesRegulatorios | COBAB, CONIS, ADI | CONARE | | EstadosSubsanacion | RESPONDIDA | (no existe en backend) | | TiposResponsabilidad | APOYA | Asesora |

Solución aplicada

* Reescritura completa del seed data  usando  subconsultas por nombre  en lugar de IDs hardcodeados:

INSERT INTO UsuarioRol (usuarioId, rolId, asignadoPorId, activo)
SELECT u.usuarioId, r.rolId, 1, TRUE
FROM Usuarios u, RolesSistema r
WHERE u.correoInstitucional = 'mrodriguez@tec.ac.cr'
  AND r.nombreRol = 'InvestigadorCoordinador'
ON CONFLICT (usuarioId, rolId) DO NOTHING;



Prompts representativos

"Recuerda que habia algunos archivos con datos que estan harcodeados en el sistema precisamente aquellos de roles y estados. Ya sabes los catalogos, revisa si hay alguna cosa que cambiar de nuestro nuevo seed data, para que no genere problemas con lo que hay en el backend" "Me referia a que me des uno completo nuevo que sea compatible con el backend actual"

ETAPA 41: Corrección de Constraints UNIQUE Faltantes

Qué se hizo con IA

* Diagnóstico del error 42P10 : PostgreSQL requiere restricciones UNIQUE o PRIMARY KEY para usar ON CONFLICT.
* Identificación de 8 constraints faltantes  en 01_create_tables.sql: | Tabla | Constraint faltante | | ------ | ------ | | UsuarioRol | UNIQUE (usuarioId, rolId) | | AsignacionesGestora | UNIQUE (escuelaId, gestoraVIEId) | | IntegrantesEquipoPropuesta | UNIQUE (propuestaId, usuarioId) | | ParticipantesActividad | UNIQUE (actividadId, usuarioId, tipoResponsabilidadId) | | ObjetivosEspecificos | UNIQUE (propuestaId, numeroObjetivo) | | EtapasConvocatoria | UNIQUE (convocatoriaId, nombreEtapa) | | TiposAcuerdo | UNIQUE (nombreTipoAcuerdo) | | Convocatorias | UNIQUE (nombreConvocatoria) |

Solución aplicada

ALTER TABLE UsuarioRol ADD CONSTRAINT uq_usuario_rol UNIQUE (usuarioId, rolId);
ALTER TABLE AsignacionesGestora ADD CONSTRAINT uq_asignacion_gestora UNIQUE (escuelaId, gestoraVIEId);
-- ... etc.



Prompts representativos

"ERROR: there is no unique or exclusion constraint matching the ON CONFLICT specification SQL state: 42P10" "Falta este constraint tambien" "No que no existe tampoco es e constraint que usas"

ETAPA 42: Ejecución de Pruebas Fase 1

Qué se hizo

* Ejecución de la Fase 1: Autenticación y Routing
* Resultado:  ✅  APROBADO
* Todos los usuarios pueden iniciar sesión correctamente
* La redirección inteligente funciona según el rol
* El sidebar muestra solo los menús correspondientes al rol

Prompts representativos

"Complete la fase 1, vamos por la fase 2, pero creo que eso no es una prueba suficientemente completa"

ETAPA 43: Ejecución de Pruebas Fase 2

Qué se hizo

* Ejecución de la Fase 2: Panel de Administrador y Configuración Base
* Casos de prueba ejecutados:
  * TC-2.1.3: Validación de Niveles TRL → ❌ FALLÓ (mensaje en inglés)
  * TC-2.2.2: Revocación de acceso → ❌ FALLÓ (método no implementado)
  * TC-2.2.1: Asignación de Roles Múltiples → ✅ APROBADO
  * TC-2.3.1: Fechas Inconsistentes → ❌ FALLÓ (sin validación)
  * TC-2.4.1: Conteo de Propuestas por Estado → ✅ APROBADO

Bugs detectados

1. Validación TRL en inglés : El navegador mostraba mensajes de validación en inglés
2. Revocación de roles inexistente : No había endpoint ni botón para revocar roles
3. Validación de fechas faltante : El formulario no validaba que fechaCierre > fechaApertura

Prompts representativos

"Funciono la desactivacion. La validacion del TRL la da en ingles cosa que hay que cambiar"

ETAPA 44: Corrección de Bug en Notificaciones

Qué se hizo con IA

* Diagnóstico del error : AttributeError: 'Usuario' object has no attribute 'getUsuarioId'. Did you mean: 'usuarioId'?
* Causa : En Python, a diferencia de Java, no se usan métodos "getter" (como .getUsuarioId()) a menos que se definan explícitamente. Los atributos se acceden directamente.
* Corrección : Cambiar .getUsuarioId() por .usuarioId en src/api/routers/notificaciones.py línea 63.

Prompts representativos

"AttributeError: 'Usuario' object has no attribute 'getUsuarioId'. Did you mean: 'usuarioId'?"

ETAPA 45: Corrección de Validación TRL

Qué se hizo con IA

* Mejora del componente CatalogoForm.jsx :
  1. Agregar validación estricta del TRL (1-9) con mensaje en español
  2. Agregar validación lógica de fechas en convocatorias
  3. Agregar atributos HTML nativos (min, max, hint)
* Mejora adicional solicitada por el usuario : Prevenir que el usuario escriba valores fuera de rango en lugar de solo mostrar un error después.
* Solución : Interceptación del onChange para el campo nivelTrlId, bloqueando automáticamente valores fuera de 1-9.

Alucinación corregida

* La IA inicialmente reescribió el componente con clases de Tailwind que no existían en el proyecto, rompiendo los estilos.
* Corrección : El usuario detectó:  "Recuerda no inventarte clases, acabo de ver como el form perdio los estilos"
* La IA tuvo que reescribir el componente manteniendo exactamente las clases CSS originales (form-input, form-textarea, form-label, etc.).

Prompts representativos

"Deberias mas bien manejar en el momento que el valor no pueda ser mas de un digito como lo haces con las flechitas que evitan directamente que el usuario mande un valor que no es" "Recuerda no inventarte clases, acabo de ver como el form perdio los estilos"

ETAPA 46: Corrección de Form de Usuarios

Qué se hizo con IA

* Diagnóstico de dos bugs :
  1. Pérdida de foco ("escribir de uno en uno") : Causado por definir el componente InputConLimite  dentro  de la función UserForm, haciendo que React lo destruya y recree en cada renderizado.
  2. Teléfono permite letras : Causado por usar type="number" para el teléfono, que permite caracteres como e, +, -.
* Solución aplicada :
  1. Mover InputConLimite fuera de UserForm : Componente definido a nivel de archivo, no dentro de otro componente.
  2. Cambiar teléfono a type="text" con filtro : Usar type="tel" con inputMode="numeric" y filtrar con nuevoValor.replace(/[^0-9-]/g, '').
  3. Flujo de props limpio : InputConLimite ahora recibe valor, error y onChange como props explícitas.

Prompts representativos

"Error a la hora de crear un usuario el form solo permite ingresar de uno en uno los caracteres, ademas el sistema no deberia permitir ingresar letras al numero telefonico" "De hecho este es el archivo a corregir"

ETAPA 47: Corrección de Revocación de Roles

Qué se hizo con IA

* Diagnóstico : El caso de prueba TC-2.2.2 falló porque  no existía un endpoint ni botón  para revocar roles.
* Implementación del endpoint backend :
  * PUT /api/admin/usuarios/{usuario_id}/roles/{rol_id}/revocar
  * Usa "soft-delete" (activo = FALSE) en lugar de borrar el registro
  * Registra el evento en la bitácora (ADMIN.ROL_REMOVIDO)
* Implementación del componente frontend :
  * Botón "Revocar" en la lista de roles del usuario
  * Confirmación antes de revocar
  * Actualización inmediata de la UI

Prompts representativos

"TC-2.2.2 No parece existir un metodo real para revocar el rol"

4. Métricas Totales de esta Fase

Métrica	Valor
Casos de prueba generados	150+
Registros en seed data	250+
Catálogos corregidos	18+
Constraints UNIQUE agregados	8
Bugs detectados durante pruebas	5
Bugs corregidos	5
Líneas de SQL generadas	~800+
Componentes React corregidos	2 (CatalogoForm, UserForm)
Endpoints backend implementados	1 (revocar rol)

5. Lecciones Aprendidas

5.1 Sobre la generación de SQL con IA

1. La IA no respeta comillas por defecto : Hay que ser explícito sobre el uso de comillas simples en SQL.
2. La IA fuerza IDs : Tiende a hardcodear IDs en lugar de usar autoincrement, hay que pedirlo explícitamente.
3. La IA no conoce los constraints de la BD : Asume que ON CONFLICT DO NOTHING funciona sin verificar si existe el constraint UNIQUE.
4. La IA inventa nombres de catálogos : Cuando genera seed data, usa nombres genéricos en lugar de los nombres exactos que el backend espera.

5.2 Sobre las pruebas

1. Las pruebas revelan bugs invisibles : El bug de getUsuarioId() solo se detectó al ejecutar el endpoint de notificaciones.
2. La validación debe ser preventiva : Es mejor bloquear la entrada incorrecta en tiempo real que mostrar un error después.
3. Los componentes internos de React causan pérdida de foco : Definir componentes dentro de otros componentes es un error común que destruye la experiencia de usuario.

5.3 Sobre el control humano

1. El conocimiento del backend es crucial : El usuario detectó que los catálogos no coincidían porque conocía los nombres exactos que el backend busca.
2. La auditoría de estilos es necesaria : La IA puede romper estilos al introducir clases que no existen en el proyecto.
3. Las pruebas deben ser rigurosas : Un simple "checklist de clics" no es suficiente; se necesitan pruebas de borde, negativas y de reglas de negocio.

6. Conclusión

Esta fase final del proyecto demostró que  la IA es excelente para generar grandes volúmenes de código y datos  (150+ casos de prueba, 250+ registros de seed data, script SQL completo), pero  requiere control humano riguroso  en:

* La verificación de compatibilidad con el backend existente
* La corrección de constraints y nombres de catálogos
* La detección y corrección de bugs durante las pruebas
* El mantenimiento de los estilos visuales del proyecto El proyecto quedó con:
* ✅ Plan de pruebas completo (150+ casos)
* ✅ Seed data funcional y compatible con el backend
* ✅ Fase 1 de pruebas aprobada (autenticación y routing)
* ✅ Fase 2 de pruebas parcialmente aprobada (con bugs corregidos)
* ✅ Bugs críticos corregidos (notificaciones, TRL, teléfono, revocación de roles)

Documento generado:  Diciembre 2026  Versión:  8.0 (Pruebas, Seed Data y Correcciones Finales)  Complementa:

* Partes 1-7 (Documentación anterior)

Capítulo 2: Migración a la Nube (Supabase + Render + Vercel) y Consejo de Escuela

1. Introducción

Este documento cubre dos grandes bloques de trabajo simultáneos durante la recta final del proyecto:

1. Migración del sistema a una arquitectura cloud híbrida : Supabase (PostgreSQL + Storage), Render (backend FastAPI) y Vercel (frontend React). Incluye la configuración de variables de entorno, migración del cliente S3 de SeaweedFS local a Supabase Storage, depuración de errores de red complejos (CORS, DNS, IPv6 vs IPv4) y despliegue exitoso en producción.
2. Integración del código desarrollado por el equipo member Deryan  para el módulo  Consejo de Escuela , que incluye la fusión de los archivos centrales del frontend (App.jsx, AuthContext.jsx, Sidebar.jsx) y del backend (main.py, models/init.py), la creación del nuevo modelo AsignacionesConsejo, y la generación de estilos CSS coherentes con el sistema de diseño del proyecto.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
48	Decisión arquitectónica Supabase	Alto (checklist migración)	0
49	Creación de tablas en Supabase (script SQL)	Alto (adaptación)	1 (PropuestaDeclaraciones)
50	Migración s3_client.py de SeaweedFS a Supabase Storage	Alto (reescritura)	1 (endpoint URL)
51	Configuración de variables de entorno	Medio (guía)	0
52	Decisión sobre RLS	Alto (análisis arquitectónico)	0 (decisión informada)
53	Despliegue backend en Render	Total (troubleshooting)	4 (pydantic-core, email-validator, boto3, requests, httpx)
54	Debugging de conexión BD en Render	Total (diagnóstico)	3 (DNS, IPv6, pooler)
55	Configuración de Connection Pooler de Supabase	Alto (construcción URL)	1 (IPv6 unreachable)
56	Fusión App.jsx con versión de Deryan	Medio (merge manual)	2 (rolesPermitidos, rutas parametrizadas)
57	Fusión main.py y models/ init .py	Medio (merge)	1 (router asignaciones faltante)
58	Fusión AuthContext.jsx	Alto (merge con robustez)	1 (stale closure)
59	Fusión Sidebar.jsx con 4 roles del Consejo	Alto (merge granular)	1 (menú genérico unificado)
60	Creación de CSS para AsignacionesConsejo y PropuestasConsejo	Alto (sistema de diseño)	0
61	Debugging final del sistema en la nube	Total (logs Render)	2 (CORS malinterpretado, schema malformado)

Estadísticas adicionales:

* Caracteres de chat documentados en esta parte: ~8 millones
* Mensajes del usuario analizados: ~30
* Errores de despliegue resueltos: 15+
* Archivos fusionados con código de Deryan: 5

3. Detalle por Etapa

ETAPA 48: Decisión Arquitectónica Supabase

Contexto

Con una versión preliminar funcional en local, el usuario consultó a la IA si era momento de subir el sistema a una arquitectura cloud basada en Supabase.

Qué se hizo con IA

* Checklist de migración a la nube  estructurado en 5 pasos críticos:
  1. Base de Datos (Supabase PostgreSQL)
  2. Almacenamiento de Archivos (decisión clave: Supabase Storage vs SeaweedFS en VPS)
  3. Variables de entorno (.env)
  4. Ajuste de CORS en el backend
  5. Build y despliegue
* Análisis comparativo  para el almacenamiento de archivos:
  * Opción A (Recomendada) : Migrar a  Supabase Storage  — gratis, integración nativa, adaptación simple del s3_client.py existente.
  * Opción B : Mantener  SeaweedFS  en VPS propio — más complejo, requiere exponer puerto 8333 con HTTPS público.
* Validación previa al despliegue :
  * Probar el sistema en un entorno real con latencia de red.
  * Permitir acceso simultáneo de otros miembros del equipo y del profesor.
  * Validar que CORS, variables de entorno y base de datos funcionen fuera de localhost.

Prompts representativos

"Ok tengo una version preliminar del sistema, crees que podamos pasar a subirlo a la arquitectura supabase-Etc. En este estado para seguir con las pruebas en la version de la cloud"

Alucinación corregida

* La IA inicialmente mencionó erróneamente una URL combinada con un espacio en blanco (https://uuhejjfivuwp hsahpqhf.storage.supabase.co) — el usuario detectó la anomalía y se corrigió usando el dominio correcto: https://uuhejjfivuwphsahpqhf.supabase.co.

ETAPA 49: Creación de Tablas en Supabase

Qué se hizo con IA

* Generación del script SQL  completo para crear todas las tablas del sistema en Supabase, optimizado con SMALLSERIAL y SMALLINT para reducir el espacio de almacenamiento.
* Corrección de la tabla crítica PropuestaDeclaraciones  que había sido identificada previamente como problemática durante las pruebas locales.
* Inserción de datos mínimos  para que el login inicial no falle:
  * 5 roles del sistema (SuperAdministrador, InvestigadorCoordinador, MiembroComiteTecnico, GestoraVIE, DireccionInvestigacion)
  * 4 estados de propuesta (BORRADOR, EN_REVISION, APROBADA, RECHAZADA)
  * 3 modalidades (Investigación Básica y Aplicada, Desarrollo Tecnológico, Fortalecimiento)
* Uso de ON CONFLICT DO NOTHING  para evitar errores si el script se ejecuta múltiples veces.

Decisiones humanas

* No implementar RLS (Row Level Security) en esta fase : Tras un análisis arquitectónico detallado (ver ETAPA 52), se decidió no implementarlo.

ETAPA 50: Migración s3_client.py de SeaweedFS a Supabase Storage

Contexto

El sistema originalmente usaba SeaweedFS local con un cliente S3 (s3_client.py). Para la migración a la nube, había que adaptar este cliente para que apuntara a Supabase Storage.

Qué se hizo con IA

* Reescritura completa  del archivo src/utils/s3_client.py para usar el endpoint de Supabase:

# El endpoint de S3 de Supabase siempre tiene este formato:
S3_ENDPOINT = f"{SUPABASE_URL}/storage/v1/s3"



* Configuración específica para Supabase :
  * region_name='auto' (requerido por Supabase, no es una región AWS real)
  * signature_version='s3v4' (compatible con la API S3 de Supabase)
* Funciones adaptadas :
  * obtener_url_documento() → genera URL pública de Supabase Storage
  * subir_archivo() → usa ExtraArgs={"ContentType": content_type}
  * eliminar_archivo() → usa delete_object con manejo de errores

Decisiones humanas

* Mantener la abstracción con boto3  en lugar de migrar al SDK oficial de Supabase (supabase-py): El usuario decidió conservar boto3 para minimizar cambios en el código de los routers que ya importaban estas funciones.

Errores corregidos

* Error de endpoint inválido : ValueError: Invalid endpoint: None/storage/v1/s3 — causado porque el archivo .env no se cargaba antes de importar el módulo.  Solución : Agregar load_dotenv() explícitamente al inicio del archivo s3_client.py.

ETAPA 51: Configuración de Variables de Entorno

Qué se hizo con IA

* Diseño de la arquitectura de variables de entorno  separada por componente: | Componente | Variables requeridas | | ------ | ------ | | Backend  (backend/.env) | DATABASE_URL, SECRET_KEY, CORS_ORIGINS, SUPABASE_URL, SUPABASE_S3_ACCESS_KEY, SUPABASE_S3_SECRET_KEY, S3_BUCKET_NAME | | Frontend  (frontend/.env.local) | VITE_API_URL, VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY |
* Refactorización de la clase Settings  en src/config.py para usar pydantic-settings con BaseSettings en lugar de tener credenciales hardcodeadas:

class Settings(BaseSettings):
    DATABASE_URL: str = "postgresql+psycopg://postgres:123456@localhost:5432/sgpi_db"
    SECRET_KEY: str = "clave_secreta_super_larga_para_desarrollo_local_12345"
    # ... etc
    class Config:
        env_file = ".env"
        env_file_encoding = "utf-8"



* Justificación de la decisión : El backend en local sigue funcionando con valores por defecto; al desplegar a Render, las variables de entorno del panel sobrescriben los defaults.

Decisiones humanas

* No crear .env para pruebas locales todavía : El usuario indicó explícitamente  "Pero no coloques el .env aun, estamos en el entorno de pruebas" . Se mantuvo la configuración local intacta mientras se validaban los archivos centrales fusionados.
* Agregar .env al .gitignore  — decisión de seguridad crítica para evitar subir credenciales a GitHub.

ETAPA 52: Decisión sobre RLS (Row Level Security)

Contexto

Al configurar el bucket sgpi-propuestas en Supabase Storage, el sistema mostró un mensaje pidiendo configurar RLS.

Qué se hizo con IA

* Análisis arquitectónico detallado  sobre si implementar RLS o no: | Escenario | ¿Necesita RLS? | | ------ | ------ | | Frontend se conecta  directamente  a Supabase | ✅ SÍ, obligatorio | | Usas supabase-js en el navegador | ✅ SÍ, obligatorio | | Múltiples tenants comparten la misma BD | ✅ SÍ, recomendado | | Backend propio que controla todo el acceso (caso SGPI) | ❌ NO es necesario |
* Justificación específica para SGPI :
  * El frontend  NUNCA  se conecta directamente a Supabase
  * Todas las consultas pasan por FastAPI que ya tiene: autenticación JWT, validación de roles (requerir_rol()), control de permisos por endpoint, lógica de negocio que filtra datos por usuario/escuela
* Recomendación de políticas RLS  (para producción futura):

-- Ejemplo: Solo el investigador coordinador puede ver/editar su propuesta
CREATE POLICY "Investigadores ven sus propuestas"
ON Propuestas FOR ALL
USING (
  investigadorCoordId = (
    SELECT usuarioId FROM Usuarios
    WHERE correoInstitucional = auth.jwt() ->> 'email'
  )
);



Decisión humana

* No implementar RLS en esta fase  del proyecto académico. Se documentó la respuesta para el profesor: "Implementamos control de acceso a nivel de aplicación en el backend con validación de roles JWT. RLS está considerado como capa adicional de seguridad para la fase de producción, pero no es crítico dado que el frontend no accede directamente a la base de datos."

ETAPA 53: Despliegue Backend en Render

Qué se hizo con IA

* Guía paso a paso  para desplegar FastAPI en Render (plan gratuito):
  * Crear requirements.txt completo
  * Crear Procfile con web: uvicorn src.main:app --host 0.0.0.0 --port $PORT
  * Actualizar src/main.py para leer el puerto dinámico $PORT
  * Configurar variables de entorno en el panel de Render
* Troubleshooting iterativo  de dependencias faltantes — una secuencia de 5 errores consecutivos del mismo tipo: | Error | Causa | Solución aplicada | | ------ | ------ | ------ | | pydantic-core no compila con Rust | Python 3.14 en Render (versión inestable) | Forzar PYTHON_VERSION=3.12.8 en variables de entorno | | ModuleNotFoundError: No module named 'email_validator' | Falta en requirements.txt | Agregar email-validator>=2.1.0 | | ModuleNotFoundError: No module named 'boto3' | Falta en requirements.txt | Agregar boto3>=1.34.0 | | ModuleNotFoundError: No module named 'requests' | Falta en requirements.txt | Agregar requests>=2.31.0 | | ModuleNotFoundError: No module named 'httpx' | Falta en requirements.txt | Agregar httpx>=0.27.2 |

Alucinación corregida

* La IA inicialmente recomendó usar pip freeze > requirements.txt como solución definitiva, pero  el usuario detectó que esto incluiría paquetes innecesarios del entorno local  y prefirió agregarlos manualmente según los errores iban apareciendo, lo cual es una mejor práctica para mantener limpio el requirements.txt de producción.

Prompts representativos

"==> Running 'uvicorn src.main:app --host 0.0.0.0 --port $PORT' / ModuleNotFoundError: No module named 'httpx' / Otro import"

Resultado final

Después de 5 commits consecutivos al repositorio de GitHub (git push origin main), el backend arrancó correctamente en Render y respondió:

{"message":"SGPI API - Backend funcionando","docs":"/docs"}



ETAPA 54: Debugging de Conexión a Base de Datos en Render

Contexto

Una vez arrancado el backend en Render, al intentar hacer login desde Swagger UI, apareció un error 500. El debugging fue  extremadamente complejo  porque involucraba múltiples capas: red local, DNS, IPv6/IPv4, y configuración de Supabase.

Errores diagnosticados (en orden cronológico)

Error 1 : psycopg.errors.ConnectionTimeout: connection timeout expired (localmente)

* Causa : El backend local intentaba conectarse a Supabase pero el puerto 5433 estaba bloqueado por el firewall local.
* Solución temporal : Cambiar a 5432 (puerto estándar de PostgreSQL). Error 2 : psycopg.OperationalError: [Errno 11001] getaddrinfo failed
* Causa : La computadora del usuario  no podía resolver el nombre de dominio  db.uuhejjfivuwphsahpqhf.supabase.co a una dirección IP.
* Diagnóstico : Se creó un script Python prueba_dns.py que aisló el problema:

import socket
host = "db.uuhejjfivuwphsahpqhf.supabase.co"
try:
    ip = socket.gethostbyname(host)
    print(f"✅ ÉXITO: Tu PC puede ver a Supabase. La IP es: {ip}")
except socket.gaierror as e:
    print(f"❌ FALLO DE DNS: Tu PC no puede resolver el dominio. Error: {e}")



* Resultado : Confirmó que el problema era la red local, no el código. Error 3 : En Render (no local), apareció connection to server at "2600:1f14:..." port 5432 failed: Network is unreachable
* Causa : Render intentaba conectarse usando  IPv6 , pero la conexión directa de Supabase en el puerto 5432 no enruta correctamente el tráfico IPv6 desde Render.
* Solución : Usar el  Connection Pooler  de Supabase (puerto 6543, IPv4).

Qué se hizo con IA

* Análisis del patrón de errores : La IA identificó correctamente que cuando el backend fallaba con un error 500, el navegador mostraba falsamente un error de CORS (porque el servidor "explotaba" antes de enviar los headers CORS).
* Debug paso a paso  mediante la activación de un log temporal en main.py:

print(f"🔍 DEBUG DATABASE_URL: '{db_url_debug}'")



Esto permitió confirmar que la URL leída por Python era correcta, descartando el .env como culpable.

* Verificación del ping al dominio  y de las posibles causas: VPN, antivirus, firewall, ISP, DNS caching (ipconfig /flushdns).

Insight clave

"Si el problema es mi compu, si conectamos el proyecto a Vercel o a Render todo debería funcionar bien, ¿no?" El usuario  acertó completamente : al desplegar el backend a Render, el problema de DNS local desapareció, confirmando que era un bloqueo de red del entorno del desarrollador, no del código.

ETAPA 55: Configuración del Connection Pooler de Supabase

Contexto

Tras resolver el problema de DNS migrando a Render, apareció un nuevo error: la conexión a Supabase desde Render fallaba por  incompatibilidad IPv6/IPv4 .

Qué se hizo con IA

* Identificación del problema : La dirección 2600:1f14:359d:9302:f1e6:f413:6a03:451b es una  dirección IPv6 . Render no enruta tráfico IPv6 a través del puerto 5432 de Supabase.
* Solución : Migrar la DATABASE_URL a la URL del  Connection Pooler  de Supabase:

postgresql+psycopg://postgres.Fondos-Vie123@aws-0-us-west-2.pooler.supabase.com:6543/postgres



* Diferencias clave entre conexión directa y pooler : | Característica | Conexión directa (puerto 5432) | Connection Pooler (puerto 6543) | | ------ | ------ | ------ | | Versión IP | IPv6 por defecto | IPv4 por defecto | | Recomendado para | Conexiones locales | Apps serverless / cloud (Render, Vercel) | | Manejo de conexiones | Una conexión por cliente | Pool compartido (PgBouncer) | | Estabilidad en Render | ❌ Inalcanzable | ✅ Estable |
* Construcción manual de la URL  cuando el usuario no encontraba la opción en el panel de Supabase: La IA construyó la URL basándose en el project_id conocido (uuhejjfivuwphsahpqhf) y la región más probable (us-west-2).

Decisiones humanas

* Decisión de NO pagar el add-on de IPv4  que ofrece Supabase: El usuario optó por usar el Connection Pooler gratuito en lugar de pagar por el add-on de IPv4 (que tiene costo mensual).

ETAPA 56: Fusión App.jsx con Versión de Deryan

Contexto

Deryan (miembro del equipo) desarrolló paralelamente la funcionalidad de  Asignaciones del Consejo de Escuela . Su versión de App.jsx incluía:

* Importación y ruta para AsignacionesConsejo
* Rutas del Consejo de Escuela simplificadas (sin rolesPermitidos)
* Versión sin rutas parametrizadas completas (ej. expedientes/:codigo faltantes) La versión "actual" del usuario tenía:
* Seguridad con rolesPermitidos en CIE, Gestora y Dirección
* Rutas parametrizadas completas
* Pero NO tenía  AsignacionesConsejo

Qué se hizo con IA

* Análisis comparativo línea por línea  entre las dos versiones del archivo.
* Identificación de diferencias clave :
  1. Falta la importación y la ruta de AsignacionesConsejo en la versión actual.
  2. La versión actual tiene rolesPermitidos (seguridad), la de Deryan no los tiene.
  3. La versión actual tiene rutas parametrizadas completas (expedientes/:codigo/rubrica), Deryan las tiene incompletas.
* Fusión inteligente  que combina:
  * La nueva funcionalidad de Deryan (AsignacionesConsejo)
  * La seguridad de la versión actual (rolesPermitidos)
  * Las rutas parametrizadas completas
  * Limpieza de duplicados : Se eliminaron 3 rutas redundantes que apuntaban a InvestigadorDashboard (/inicio, /investigador, /InvestigadorDashboard), dejando solo /inicio como ruta estándar.

Resultado de la fusión

// Importación agregada
import AsignacionesConsejo from './pages/consejoEscuela/AsignacionesConsejo';

// Ruta agregada dentro del layout del Dashboard
<Route path="asignaciones-consejo" element={<AsignacionesConsejo />} />



Insight del usuario

"Si son iguales porque uno tiene mas lineas" El usuario detectó correctamente que aunque ambos archivos parecían idénticos, la versión actual tenía más líneas porque incluía mejoras de seguridad y rutas parametrizadas que Deryan no había implementado.

ETAPA 57: Fusión main.py y models/ init .py

Contexto

Deryan también agregó el router de asignaciones en el backend y el modelo AsignacionesConsejo en models/init.py. Había que fusionar ambos archivos manteniendo la estructura limpia.

Qué se hizo con IA

* Fusión de models/init.py :
  * Agregado: from src.models.asignaciones_consejo import AsignacionesConsejo
  * Agregado: "AsignacionesConsejo" al final del array all
  * Validación: Confirmar que el archivo src/models/asignaciones_consejo.py  exista  en el proyecto (si Deryan lo creó en su rama pero el usuario no lo había mergeado, daría ImportError).
* Fusión de src/main.py :
  * La versión de Deryan era la correcta como base porque incluía la línea crucial:

from src.api.routers.consejo_escuela import asignaciones
app.include_router(asignaciones.router)



*  Sin esto, el frontend de "Asignación de Escuelas a Gestoras VIE" daría error 404.
*   **Limpieza de importaciones duplicadas**  que ambos archivos tenían: FastAPI y CORSMiddleware se importaban dos veces, y algunos routers se importaban en bloques separados.
*   **Preparación para la nube** : Se modificó el CORSMiddleware para que lea los orígenes desde variables de entorno:


cors_origins = os.getenv("CORS_ORIGINS", "http://localhost:5173,http://127.0.0.1:5173").split(",")



Esto permite funcionar en local sin .env y en Render/Vercel con la variable configurada.

Prompts representativos

"El actual [...] / El de Deryan [...] / Si son iguales porque uno tiene mas lineas"

ETAPA 58: Fusión AuthContext.jsx

Contexto

Deryan agregó al AuthContext tres nuevas constantes para detectar roles del Consejo de Escuela:

* esAsistenteConsejo
* esConsejoProfesores
* esDirectorEscuela La versión "actual" tenía mejoras técnicas críticas que Deryan no incluía:
* cargarPerfil() retornaba el perfil para evitar  stale closure  en login()
* Validación temprana del token en login()

Qué se hizo con IA

* Análisis comparativo : Se identificaron las diferencias estructurales entre ambas versiones.
* Fusión que preserva lo mejor de ambas :
  1. Se mantuvo la robustez de la versión actual (return perfil en cargarPerfil).
  2. Se mantuvo la validación temprana del token en login():

if (!tokenRecibido) {
  throw new Error('El servidor no devolvió un token de acceso.');
}



3. Se agregaron las constantes de Deryan para los roles del Consejo.
4. Se corrigió esComiteTecnico para incluir explícitamente a esDirectorEscuela:


const esComiteTecnico = rolActivoStr.includes('ComiteTecnico') || esDirectorEscuela;



(El director también tiene permisos de evaluación en ese módulo). 5. Se agregaron las constantes al value del Provider para que estuvieran disponibles globalmente vía useAuth().

Alucinación corregida

* La IA inicialmente afirmó que ambas versiones eran "exactamente idénticas, línea por línea". El usuario objetó: "Si son iguales porque uno tiene mas lineas"
* Al revisar más cuidadosamente, la IA reconoció que  no eran idénticas : la versión actual tenía mejoras de seguridad (validación de token, manejo de errores) que la de Deryan no tenía, además de las nuevas constantes que Deryan agregó.

ETAPA 59: Fusión Sidebar.jsx con 4 Roles del Consejo

Contexto

El archivo Sidebar.jsx era uno de los más afectados por el módulo del Consejo de Escuela. La versión "actual" del usuario  agrupaba todos los roles del Consejo en un solo bloque , lo que ocultaba las diferencias entre roles. Deryan los desglosó en  4 bloques independientes  con menús específicos.

Qué se hizo con IA

* Identificación de las 4 subdivisiones necesarias : | Rol | Título del menú | Items únicos | | ------ | ------ | ------ | | AsistenteConsejoEscuela | "Asistente del Consejo" | Expedientes, Asignación de Miembros, Gestión de Votaciones, Seguimiento de Acuerdos | | ConsejoProfesores | "Consejo de Profesores" | Asignación de Miembros, Propuestas y Rúbrica-02, Participar en Votaciones | | DirectorEscuela | "Dirección de Escuela" | Propuestas Avaladas, Formalización de Acuerdos | | MiembroConsejoEscuela | "Miembro del Consejo" | Propuestas, Votaciones, Acuerdos |
* Adopción de la lógica granular de Deryan  con las siguientes mejoras:
  * Formateo de iconos SVG en múltiples líneas (legibilidad mejorada).
  * Mantenimiento de los console.log de depuración.
  * Limpieza de conflictos : Al separar los roles en bloques if independientes, se evita que un rol "herede" menús que no le corresponden.

Insight clave

La diferencia entre roles es  funcionalmente crítica , no cosmética:

* El  Asistente  puede  gestionar  votaciones (crear, cerrar).
* El  Consejo de Profesores  solo puede  participar  en votaciones (votar).
* El  Director de Escuela  solo ve  propuestas avaladas  (no todas).
* El  Miembro  tiene un menú simplificado sin permisos administrativos.

ETAPA 60: Creación de CSS para AsignacionesConsejo y PropuestasConsejo

Contexto

El componente AsignacionesConsejo.jsx que desarrolló Deryan usaba clases utilitarias tipo Tailwind (ej. p-6, mb-6, rounded-lg border bg-white), mientras que el resto del proyecto usaba archivos CSS dedicados con un sistema de diseño coherente. El usuario pidió: "Agregale un .css a este y a este [...] Que tenga la misma calidad del resto del proyecto"

Qué se hizo con IA

* Diseño de dos archivos CSS dedicados  que replican el sistema de diseño del proyecto:

asignacionesConsejo.css (260+ líneas)

* Variables de color institucional: azul TEC (#002855), grises suaves (#f8fafc, #e2e8f0).
* Clases semánticas: .asignaciones-container, .card, .card-title, .form-group, .form-select, .miembros-lista, .miembro-item, .tabla-asignaciones, .btn-primary, .btn-danger.
* Estados de interacción: :hover, :focus, :disabled en todos los elementos interactivos.
* Estados de alerta: .alert-error, .alert-success.

propuestasConsejo.css (180+ líneas)

* Misma paleta institucional para mantener consistencia visual.
* Animación slideDown para el detalle de propuesta:

@keyframes slideDown {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}



* Media queries responsive  para pantallas pequeñas:

@media (max-width: 768px) {
  .propuestas-consejo { padding: 1rem; }
  .pagina-encabezado { flex-direction: column; }
  .detalle-propuesta strong { display: block; width: 100%; }
  .tabla-contenedor { overflow-x: auto; }
}



* Refactorización del JSX  de AsignacionesConsejo para usar las nuevas clases CSS en lugar de las utilidades Tailwind, logrando  separación de responsabilidades  perfecta.

Decisiones de diseño justificadas

1. Consistencia visual : Uso del azul institucional (#002855) como color primario.
2. Estados de interacción : Todos los botones y filas de tabla tienen estados claros.
3. Separación de preocupaciones : CSS dedicado en lugar de clases utilitarias inline.
4. Micro-interacciones : Animación slideDown para el detalle de propuestas.
5. Responsive design : Media queries para tabletas y móviles.

ETAPA 61: Debugging Final del Sistema en la Nube

Contexto

Tras completar la migración, el usuario reportó varios errores finales durante la prueba del sistema en producción.

Errores diagnosticados y resueltos

Error 1 : Failed to fetch. Possible Reasons: CORS / Network Failure / URL scheme must be "http" or "https"

* Causa real : La variable de entorno VITE_API_URL estaba llegando como undefined al frontend. Cuando el código intentaba construir la URL (undefined + '/api/auth/login'), el resultado era undefined/api/auth/login, que el navegador bloqueaba inmediatamente.
* Solución : Configurar la variable VITE_API_URL en el panel de Vercel con la URL del backend en Render. Error 2 : Not Found / The requested URL was not found on the server
* Causa real : Al probar el endpoint /docs en Render, Swagger UI generaba el esquema OpenAPI apuntando a http://127.0.0.1:8000 (localhost), causando 404 al intentar hacer peticiones.
* Solución temporal : Editar manualmente el campo "Servers" en Swagger UI.
* Solución permanente : Implementar un endpoint que fuerce la URL correcta en producción:

@app.get("/openapi.json", include_in_schema=False)
def get_openapi():
    openapi_schema = app.openapi()
    openapi_schema["servers"] = [{"url": "https://sgpi-backend.onrender.com"}]
    return openapi_schema



Prompts representativos

"Failed to fetch. / Possible Reasons: CORS / Network Failure / URL scheme must be 'http' or 'https' for CORS request. / INFO: 186.179.68.42:0 - 'GET / HTTP/1.1' 200 OK" "Pero esto lo probe en docs"

4. Estadísticas Finales de la Parte 9

Interacciones con IA

* Total de mensajes del usuario documentados:  30
* Prompts significativos:  ~25
* Respuestas extensas de la IA:  ~28

Errores corregidos

* Errores de despliegue en Render:  5  (pydantic-core, email-validator, boto3, requests, httpx)
* Errores de conexión BD:  3  (DNS local, IPv6 en Render, pooler config)
* Errores de frontend:  2  (VITE_API_URL undefined, schema malformado)
* Errores de merge con Deryan:  3  (router faltante, roles simplificados, rutas no parametrizadas)
* Total: 13 errores corregidos

Alucinaciones detectadas

* URL con espacio en blanco: 1
* Afirmación de "archivos idénticos" cuando no lo eran: 1
* Recomendación prematura de pip freeze: 1
* Total: 3 alucinaciones corregidas

Archivos afectados

* Frontend : App.jsx, AuthContext.jsx, Sidebar.jsx, AsignacionesConsejo.jsx, PropuestasConsejo.jsx, asignacionesConsejo.css (nuevo), propuestasConsejo.css (nuevo)
* Backend : main.py, models/init.py, utils/s3_client.py, config.py, requirements.txt
* Infraestructura : .env (backend), .env.local (frontend), variables en Render, variables en Vercel
* Total: 13 archivos modificados/creados

Líneas de código

* Líneas SQL generadas: ~120
* Líneas CSS generadas: ~440
* Líneas de Python refactorizadas: ~80
* Líneas de JSX fusionadas: ~600
* Total aproximado: ~1,240 líneas

5. Lecciones Aprendidas

5.1 Sobre la migración a la nube

1. Los problemas locales desaparecen en la nube : El bloqueo de DNS local (getaddrinfo failed) se resolvió automáticamente al desplegar en Render. A veces es más eficiente saltar al despliegue en lugar de depurar la red local.
2. La documentación de Supabase es confusa : Las URLs de conexión (directa vs pooler) no son obvias en el panel. La IA tuvo que construir la URL manualmente basándose en el project_id y región.
3. El plan gratuito de Render tiene limitaciones IPv6 : Render no enruta tráfico IPv6 al puerto 5432 de Supabase. El Connection Pooler (puerto 6543) es la solución estándar y gratuita.
4. El requirements.txt debe ser explícito : Cada dependencia usada en el código debe estar listada. Render no tiene acceso al entorno local del desarrollador.

5.2 Sobre la fusión de código de equipos

1. La comparación línea por línea es esencial : Asumir que dos versiones son "idénticas" porque parecen similares lleva a perder mejoras críticas. El usuario correctamente objetó cuando la IA afirmó que las versiones eran iguales.
2. La seguridad debe preservarse en los merges : Al fusionar código de un compañero que no implementó rolesPermitidos, se debe mantener la seguridad de la versión actual y agregar la funcionalidad nueva.
3. Los roles granulares son mejores que los agrupados : El desglose del Consejo de Escuela en 4 roles independientes (Asistente, Consejo de Profesores, Director, Miembro) reveló diferencias funcionales críticas que un menú unificado ocultaba.

5.3 Sobre el sistema de diseño

1. La consistencia visual importa : Mantener un sistema de diseño coherente (paleta institucional TEC, variables CSS, estados de interacción) hace que nuevos componentes se integren naturalmente.
2. La separación de responsabilidades : CSS dedicado por componente es más mantenible que clases utilitarias inline, especialmente en proyectos con múltiples desarrolladores.
3. El responsive design es obligatorio : Incluir media queries desde el inicio evita retrabajo cuando el sistema se prueba en diferentes dispositivos.

6. Conclusión

Esta novena parte del proyecto demuestra dos capacidades complementarias de la IA:

En migración a la nube

La IA es  excelente para troubleshooting iterativo : resolver 5 errores consecutivos de dependencias faltantes, diagnosticar problemas de red complejos (DNS, IPv6, CORS falsos), y guiar paso a paso por paneles de control desconocidos (Render, Vercel, Supabase). Sin embargo, requiere  intervención humana para decisiones estratégicas  como no pagar add-ons innecesarios o priorizar el despliegue sobre el debugging local.

En integración de código de equipos

La IA es  eficaz para fusiones manuales  cuando se le dan ambas versiones y se le pide explícitamente preservar las mejores características de cada una. Sin embargo,  tiende a simplificar excesivamente  asumiendo que las versiones son idénticas cuando en realidad tienen diferencias estructurales importantes. La supervisión humana que cuestiona las afirmaciones de la IA ("Si son iguales porque uno tiene mas lineas") es crítica para catches los detalles. El proyecto quedó con:

* ✅ Backend desplegado en Render y conectado a Supabase vía Connection Pooler
* ✅ Frontend listo para desplegar en Vercel
* ✅ Módulo Consejo de Escuela completamente integrado (5 archivos fusionados)
* ✅ Sistema de diseño coherente con CSS dedicados para nuevos componentes
* ✅ Resolución documentada de 13 errores de despliegue y configuración

Documento generado:  Diciembre 2026  Versión:  9.0 (Migración a la Nube e Integración del Módulo Consejo de Escuela)  Complementa:

* Partes 1-8 (Documentación anterior)

Capítulo 3: Módulo de Expediente Completo, Corrección de Duplicados en S3 y Acuerdos

1. Introducción

Esta parte documenta una serie de refactorizaciones críticas que se ejecutaron después de tener los parsers de importación funcionando (Parte 14). El foco principal estuvo en tres frentes paralelos: (1)  completar el expediente del evaluador  con datos reales de presupuesto extraídos de la base de datos normalizada (no de un campo inexistente en Propuestas); (2)  corregir un bug grave de duplicación masiva de PDFs en S3 , donde cada navegación entre pasos del Form-04 generaba un nuevo archivo, llegando a acumular 21 copias idénticas de Form04_27.pdf; y (3)  refactorizar el módulo de Acuerdos de Consejo , que originalmente pedía IDs numéricos al usuario y no generaba documentos oficiales, para que consultara catálogos reales, generara automáticamente el Form-07/Form-08, lo subiera a S3 en la ruta correcta y lo registrara en PropuestaDocumentos para visibilidad transversal. Adicionalmente se documentan dos bugs sutiles pero críticos: la confusión entre tipos de dictamen (Vinculación=1 vs Comité=2 vs CIE=3) que bloqueaba incorrectamente el botón de emitir dictamen, y el clásico error 405 Method Not Allowed en Render causado por la barra final (trailing slash) en las rutas POST.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
129	Bandeja de Completitud - renombrar ID 5 y quitar botón Aprobar	Bajo (cambios puntuales)	1 (botón inútil)
130	Endpoint expediente con presupuesto real de PresupuestoPropuesta	Alto (JOIN normalizado)	1 (campo inexistente)
131	ExpedientePropuesta.jsx - renderizar datos reales y tabla de presupuesto	Alto (reescritura UI)	1 (placeholders genéricos)
132	Bug crítico: 21 PDFs duplicados en S3 por navegación de pasos	Alto (análisis causa raíz)	1 (INSERT sin UPSERT)
133	Backend UPSERT: desactivar documento previo + eliminar de S3	Alto (transacción segura)	1 (duplicación masiva)
134	Frontend: subir PDF solo al finalizar, no en cada paso	Medio (separación de flujos)	1 (subida excesiva)
135	Limpieza SQL de 21 duplicados existentes	Bajo (script SQL)	1 (datos corruptos)
136	Parser Form-04 integrado en endpoint /archivos (subir + parsear)	Alto (unificación)	1 (parseo aislado)
137	Bug: tipoDictamenId = null bloqueaba botón de emitir dictamen	Alto (debug JSON)	1 (dictamen fantasma)
138	Filtrar propuestas_asignadas por tipoDictamenId == 2 (Comité)	Medio (filtro SQL)	1 (falsos positivos)
139	Corregir emitir_dictamen para asignar tipo 2 siempre	Medio (constante fija)	1 (tipo condicional incorrecto)
140	Módulo Acuerdos de Consejo - diagnóstico de deficiencias	Alto (auditoría completa)	0
141	Backend: endpoints de catálogos (tipos acuerdo, tipos hora, propuestas)	Alto (3 endpoints nuevos)	0
142	Backend: generador acuerdo_generator.py con python-docx	Alto (plantilla Form-07/08)	0
143	Frontend: selects dinámicos en lugar de inputs numéricos	Alto (UX completa)	1 (UX deficiente)
144	Bug: documento generado no se subía a S3	Alto (análisis)	1 (solo descarga temporal)
145	Generación automática al crear acuerdo (no manual)	Alto (inversión de flujo)	1 (control del usuario)
146	Bug: ruta S3 incorrecta (acuerdos/ vs propuestas/)	Medio (ruta unificada)	1 (carpeta aislada)
147	Registrar acuerdo en PropuestaDocumentos para visibilidad transversal	Alto (doble registro)	1 (no visible en expediente)
148	SubsanacionModal con modo alto contraste WCAG AAA	Alto (sistema de temas)	0
149	Refactor: delegar al CSS global con variables --color-*	Medio (simplificación)	1 (lógica inline redundante)
150	Fix error 405 Method Not Allowed en Render (trailing slash)	Alto (diagnóstico nube)	1 (redirección POST→GET)

Estadísticas adicionales:

* Errores corregidos:  18
* Alucinaciones detectadas:  3  (campo presupuestoSolicitado inexistente, descarga temporal sin S3, ruta aislada acuerdos/)
* Archivos creados/modificados:  15+
* Tecnologías: python-docx, FastAPI UPSERT, S3 con checksum, WCAG AAA CSS variables

3. Detalle por Etapa

ETAPA 129: Bandeja de Completitud - Renombrar ID 5 y Quitar Botón Aprobar

Contexto

"Dos cambiesitos, el id 5 corresponde al dictamen de vinculacion asi que ese es el nombre que debe aparecer ademas quita el boton aprobar que no hace ni porqueria" La bandeja de completitud del Asistente del Comité Técnico tenía dos problemas: el documento con tipoDocumentoId = 5 se mostraba como "Presupuesto" cuando en realidad es el "Dictamen de Vinculación", y el botón "Aprobar" no ejecutaba ninguna acción útil.

Qué se hizo con IA

* Corrección de etiquetas : Cambiar "✗ Presupuesto" y "✓ Presupuesto" por "✗ Dictamen de Vinculación" y "✓ Dictamen de Vinculación" en ambas ramas (faltante y presente)
* Eliminación del botón Aprobar : Removido el botón <button onClick={() => handleAprobarCompletitud(...)}>✓ Aprobar</button> y su función asociada handleAprobarCompletitud
* Simplificación de acciones : Solo quedan dos acciones posibles:
  * Si la propuesta está completa: botón "👥 Asignar" (abre modal de asignación de evaluadores)
  * Si está incompleta: botón "⚠️ Subsanar" (abre modal de subsanación)

Lección

Cuando un botón "no hace ni porqueria" (en palabras del usuario), es mejor eliminarlo que dejarlo como decoración. Los botones sin funcionalidad erosionan la confianza del usuario en el sistema.

ETAPA 130: Endpoint Expediente con Presupuesto Real

Contexto

"Puedes revisar porque el endpoint no manda el presupuesto que se supone que esta en la base de datos a la hora de pedir un expediente de una propuesta" El endpoint obtener_expediente_completo usaba getattr(propuesta, 'presupuestoSolicitado', 0), pero  ese campo no existe en el modelo Propuestas . El presupuesto está normalizado en la tabla PresupuestoPropuesta con desglose por año y rubro.

Alucinación detectada

La IA asumió que existía un campo presupuestoSolicitado en la tabla Propuestas sin verificar el schema. Esto causaba que el expediente siempre mostrara presupuestoSolicitado: 0.

Qué se hizo con IA

* Importación del modelo correcto : from src.models.presupuesto import PresupuestoPropuesta
* Consulta real a la BD : db.query(PresupuestoPropuesta).filter(PresupuestoPropuesta.propuestaId == propuesta_id).all()
* Agrupación por año : Diccionario presupuesto_por_anio con estructura {"2027": {"operativo": X, "duradero": Y, "total": X+Y}}
* Cálculo del total : Suma de todos los años para retrocompatibilidad con presupuestoTotal
* Campo presupuestoDesglose : Nuevo campo en la respuesta con el desglose estructurado

Lección

La IA  nunca debe asumir la existencia de campos en el modelo . Debe pedir el schema o los archivos de modelos antes de escribir código que interactúa con la base de datos. Esta es la misma lección de la Parte 13 (etapa 106), pero se repitió porque el código heredado ya tenía el bug.

ETAPA 131: ExpedientePropuesta.jsx - Renderizar Datos Reales

Contexto

"Puedes arreglarlo para que lea el nuevo endpoint?" El componente ExpedientePropuesta.jsx mostraba textos genéricos como "consulte el documento Form-04 adjunto" en lugar de renderizar los datos reales que ahora sí estaban disponibles en la base de datos gracias al parser.

Qué se hizo con IA

* Sección Resumen : Renderiza propuesta.resumen con whiteSpace: 'pre-wrap' para preservar saltos de línea
* Sección Objetivos : Parsea propuesta.objetivosEspecificos (separados por ;\n) y los muestra como lista <ul>
* Sección Metodología : Renderiza propuesta.metodologia con formato pre-wrap
* Sección Presupuesto :
  * Alerta de validación contra tope de modalidad (2M Fortalecimiento, 4M Básica/Aplicada, 5M Desarrollo)
  * Tabla de desglose por año  con columnas: Año, Operativo, Bienes Duraderos, Total
  * Indicador visual verde/rojo según si excede el tope
* Cambio de presupuestoSolicitado a presupuestoTotal : Para coincidir con el nuevo endpoint

Prompts representativos

"Eso esta mal" (Respuesta corta del usuario al ver que la primera versión no integraba correctamente los datos del nuevo endpoint.)

ETAPA 132: Bug Crítico - 21 PDFs Duplicados en S3

Contexto

"Eso esta mal" El usuario descubrió que la sección "Documentos relacionados" del expediente mostraba  21 copias idénticas  de Form04_27.pdf. La causa raíz era un bug arquitectónico: la función guardarBorradorActual() del frontend se ejecutaba en  cada navegación entre pasos  del Form-04 (16 pasos × varias visitas = 21 PDFs), y el backend siempre hacía INSERT sin verificar si ya existía un documento del mismo tipo.

Qué se hizo con IA

* Análisis de causa raíz : Identificación de que guardarBorradorActual() subía el PDF en cada paso, no solo al finalizar
* Diagnóstico del backend : El endpoint siempre hacía INSERT en PropuestaDocumentos, nunca UPSERT
* Tres frentes de solución :
  1. Backend con UPSERT (desactivar previo + eliminar de S3)
  2. Frontend con subida solo al finalizar
  3. Limpieza SQL de los 21 duplicados existentes

Alucinación detectada

La IA inicialmente propuso un endpoint UPSERT que asumía nombres de funciones de S3 (subir_archivo_s3, eliminar_archivo_s3) sin verificar si existían en s3_client.py. El usuario tuvo que aclarar: "Este es el router que uso", compartiendo el código real.

ETAPA 133: Backend UPSERT - Desactivar Documento Previo + Eliminar de S3

Contexto

Tras diagnosticar el bug de duplicación, se implementó la solución en el backend para que futuras subidas no generaran duplicados.

Qué se hizo con IA

* Cálculo de checksum SHA-256  del contenido del archivo
* Búsqueda de documento previo activo  del mismo tipo:

documento_previo = db.query(PropuestaDocumentos).filter(
    PropuestaDocumentos.propuestaId == propuesta_id,
    PropuestaDocumentos.tipoDocumentoId == tipo_documento_id,
    PropuestaDocumentos.activo == True
).first()



* Caso A: Si el checksum es idéntico : No hacer nada (evitar duplicación de archivos idénticos)
* Caso B: Si existe pero cambió :
  1. Eliminar archivo viejo de S3 con s3_client.delete_object()
  2. Desactivar registro previo: documento_previo.activo = False
  3. Subir nuevo archivo y crear nuevo registro
* Nombre con checksum : Form{tipo}{propuesta_id}{checksum[:8]}.pdf para evitar colisiones

Lección

El patrón UPSERT es esencial cuando un recurso puede ser reemplazado. Siempre debe verificarse si ya existe un registro activo antes de hacer INSERT, especialmente cuando el frontend puede disparar la misma operación múltiples veces.

ETAPA 134: Frontend - Subir PDF Solo al Finalizar

Contexto

El fix del backend (UPSERT) prevenía duplicados futuros, pero era ineficiente seguir subiendo el PDF en cada paso. La subida debía ocurrir  una sola vez , al finalizar el formulario.

Qué se hizo con IA

* Eliminación del bloque de subida en guardarBorradorActual() : Removido todo el código que generaba y subía el PDF en cada navegación de paso
* Subida única en handleFinalizarFormulario() :

const pdfBlob = generarBlobForm04PDF(snapshotCompleto, `Propuesta-${id}`);
const pdfFile = new File([pdfBlob], `Form04_${id}.pdf`, { type: 'application/pdf' });
await propuestaService.subirDocumentoFormulario(id, 1, pdfFile);



* Marcado de completado : localStorage.setItem(propuesta_${id}_form04_completado, 'true') solo después de la subida exitosa

Lección

La generación de documentos oficiales (PDF, Excel) debe ser una operación  explícita del usuario  (clic en "Finalizar" o "Enviar"), no un efecto secundario de la navegación. Esto reduce carga del servidor, evita duplicados y da control al usuario.

ETAPA 135: Limpieza SQL de 21 Duplicados Existentes

Contexto

El fix de backend y frontend prevenía duplicados futuros, pero los 21 PDFs ya creados seguían ocupando espacio en S3 y apareciendo en el expediente.

Qué se hizo con IA

* Script SQL de limpieza :

UPDATE "propuestadocumentos" pd
SET "activo" = FALSE, "ultimaauditoria" = NOW()
WHERE pd."tipodocumentoid" = 1
  AND pd."activo" = TRUE
  AND pd."documentoid" NOT IN (
    SELECT MAX(pd2."documentoid")
    FROM "propuestadocumentos" pd2
    WHERE pd2."tipodocumentoid" = 1 AND pd2."activo" = TRUE
    GROUP BY pd2."propuestaid"
  );



* Verificación : Consulta de conteo por propuestaId para confirmar que queda solo 1 activo por propuesta

Lección

Cuando se descubre un bug de duplicación, además de arreglar el código,  siempre debe prepararse un script de limpieza  para los datos ya corruptos. Los usuarios no deben convivir con artefactos de bugs pasados.

ETAPA 136: Parser Form-04 Integrado en Endpoint /archivos

Contexto

"Este es el router que uso" Tras entregar el endpoint UPSERT, el usuario compartió el router real (archivos.py) que usaba para subir documentos. La IA debía integrar el parser del Form-04 directamente en ese endpoint, de modo que al subir un .docx se ejecutaran ambas acciones: subir a S3 + parsear y rellenar tablas.

Qué se hizo con IA

* Detección condicional : Si tipo_documento_id == 1 y el archivo termina en .docx, ejecutar el parser
* Orden seguro de operaciones :
  1. Validar tipo de documento
  2. Leer contenido y calcular checksum
  3. Subir a S3
  4. Guardar registro en PropuestaDocumentos (commit inmediato)
  5. Después : intentar parsear (si falla, el archivo ya está guardado)
* Resiliencia : Si el parser falla, no se hace rollback del archivo subido, solo se registra advertencia en logs
* Actualización en cascada : Propuestas (título, fechas, modalidad) → PropuestaContenido (resumen, objetivos, etc.) → PropuestaDeclaraciones (checkboxes)

Prompts representativos

"Me referia a que lo hicieras para poder hacer el debug y ver que datos no se estan cargando bien, me serviria que lo imprieras a la consola del backend"

ETAPA 137: Bug - tipoDictamenId = null Bloqueaba Botón de Emitir Dictamen

Contexto

"Ya vi que pasa es que el sistema no esta manejando bien los tipos de dictamenes al generar el de vinculacion no esta colocandole el tipo y el endpoint de propuestas asignadas no esta separando si el dictamen es del comite o de otro lado" El endpoint propuestas_asignadas buscaba  cualquier dictamen  de la propuesta sin filtrar por tipo. Cuando el evaluador de Vinculación emitía su dictamen (que se guardaba con tipoDictamenId = null por un bug en el endpoint de creación), el sistema pensaba que ya había dictamen del Comité y bloqueaba el botón.

Diagnóstico con debug JSON

El usuario compartió la respuesta del endpoint:

{
  "estado": "Dictamen Emitido",
  "yaTieneDictamen": true,
  "debug_dictamen": {
    "existe": true,
    "dictamenId": 23,
    "tipoDictamenId": null
  }
}



El tipoDictamenId: null confirmaba que el dictamen existía pero no tenía tipo asignado.

Qué se hizo con IA

* Identificación de la tabla TiposDictamen : | tipoDictamenId | nombreTipoDictamen | Quién lo emite | | ------ | ------ | ------ | | 1 | Vinculacion | Evaluador de Vinculación | | 2 | ComiteTecnico | Coordinador del Comité Técnico | | 3 | CIE | Consejo de Investigación y Extensión |
* Diagnóstico dual :
  1. El endpoint propuestas_asignadas no filtraba por tipo
  2. El endpoint que creaba dictámenes de Vinculación no asignaba tipoDictamenId

Lección

Cuando una entidad tiene subtipos (como Dictamenes con tipos 1/2/3),  todas las consultas deben filtrar por tipo . Buscar "cualquier dictamen" es casi siempre un bug, porque cada tipo representa una etapa diferente del flujo.

ETAPA 138: Filtrar propuestas_asignadas por tipoDictamenId == 2

Contexto

"Pero es que ya existe ese null no puedes agregar algo para que aunque haya ese null no tire como si existiera un dictamen del comite para esa propuesta, porque eso es lo que falla" El usuario insistió: aunque existieran dictámenes corruptos con tipoDictamenId = null, el endpoint debía ignorarlos y solo contar dictámenes reales del Comité Técnico (tipo 2).

Qué se hizo con IA

* Filtro explícito en la consulta :

dictamen_comite = db.query(Dictamenes).filter(
    Dictamenes.propuestaId == p.propuestaId,
    Dictamenes.tipoDictamenId == 2  # ← Solo Comité Técnico
).first()



* Debug adicional : Verificación de dictámenes corruptos (tipo null) para advertir en logs
* Respuesta enriquecida : El campo debug_dictamen ahora incluye tipoDictamenId y tiene_dictamen_corrupto

Prompts representativos

"Corrige esto"

ETAPA 139: Corregir emitir_dictamen para Asignar Tipo 2 Siempre

Contexto

"Esta parte tiene el mismo problema debe diferenciar entre dictamen de vinculacion y el del comite" El endpoint emitir_dictamen del Coordinador tenía dos bugs: (1) verificaba existencia de  cualquier  dictamen (no solo del Comité), y (2) asignaba el tipo condicionalmente (tipo_dictamen_id = 1 if recomienda else 2), lo cual era incorrecto: el tipo no depende de si recomienda o no, sino de quién lo emite.

Qué se hizo con IA

* Constante fija : TIPO_DICTAMEN_COMITE_TECNICO = 2 (siempre Comité Técnico cuando lo emite el Coordinador)
* Filtro en verificación de existencia :

dictamen_existente = db.query(Dictamenes).filter(
    Dictamenes.propuestaId == propuesta_id,
    Dictamenes.tipoDictamenId == 2  # Solo Comité
).first()



* Recomendación en el contenido : La recomendación (RECOMIENDA/NO RECOMIENDA) se agrega como texto al contenido del dictamen, no como tipo
* Mensaje de error claro : "Ya existe un dictamen del Comité Técnico emitido para esta propuesta"

Lección

El tipoDictamenId representa  quién emite  el dictamen, no  qué recomienda . Confundir estos dos conceptos genera bugs sutiles donde un dictamen de Vinculación bloquea el flujo del Comité.

ETAPA 140: Módulo Acuerdos de Consejo - Diagnóstico de Deficiencias

Contexto

"Este modulo ocupa arreglos urgentes debe consultar mejor las cosas en la base en lugar de solicitar ID y integrar tambien la exportacion del acuerdo como los archivos oficiales como hacen el resto de modulos" El usuario compartió el componente AcuerdosConsejo.jsx, el router consejo_escuela.py, el servicio acuerdo_service.py y los schemas. El diagnóstico reveló múltiples deficiencias:

Deficiencias identificadas

1. Inputs numéricos para IDs : El formulario pedía "Tipo de acuerdo (ID)" y "Tipo de hora (ID)" como campos numéricos, obligando al usuario a memorizar IDs
2. Sin generación de documentos : No existía ningún mecanismo para generar el Form-07 o Form-08 oficial
3. Sin subida a S3 : Los acuerdos no se almacenaban como evidencia documental
4. Sin registro en PropuestaDocumentos : Otros roles no podían ver los acuerdos en el expediente
5. Sin catálogos dinámicos : Las opciones venían hardcodeadas o no existían
6. Campo rutaArchivo siempre vacío : Se definía en el formulario pero nunca se poblaba

Qué se hizo con IA

* Auditoría completa  del módulo en 4 archivos (frontend, router, service, schemas)
* Plan de refactorización  en 4 pasos:
  1. Backend: endpoints de catálogos + generador Word
  2. Backend: endpoint para generar documento
  3. Frontend: selects dinámicos + botón de descarga
  4. Service: métodos nuevos

ETAPA 141: Backend - Endpoints de Catálogos

Contexto

Para reemplazar los inputs numéricos por selects, el backend debía exponer los catálogos de tipos de acuerdo y tipos de hora.

Qué se hizo con IA

* Endpoint GET /catalogos/tipos-acuerdo : Lista tipos activos con tipoAcuerdoId, nombre, descripcion
* Endpoint GET /catalogos/tipos-hora : Lista tipos activos con tipoHoraId, codigo, descripcion
* Endpoint GET /propuestas-disponibles : Lista propuestas en estados EN_CONSEJO, AVALADA, APROBADA con datos básicos (código, título, escuela, modalidad, fechas)

Lección

Los catálogos deben servirse desde el backend, no hardcodearse en el frontend. Esto permite que un cambio en la BD se refleje automáticamente en la UI sin requerir redeploy del frontend.

ETAPA 142: Backend - Generador acuerdo_generator.py con python-docx

Contexto

"integrar tambien la exportacion del acuerdo como los archivos oficiales como hacen el resto de modulos" Siguiendo el patrón de la rúbrica Excel (Parte 13) y el parser de Form-04 (Parte 14), se creó un generador de documentos Word para los acuerdos.

Qué se hizo con IA

* Creación de src/services/acuerdo_generator.py  con python-docx
* Estructura del documento oficial :
  * Encabezado institucional (TEC, Consejo de Escuela)
  * Número y fecha del acuerdo
  * Sección "Considerando que:" con 5 puntos:
    1. Presentación de la propuesta
    2. Modalidad de investigación
    3. Tabla de integrantes (nombre, rol, horas, tipo, período)
    4. Presupuesto total
    5. Horas aprobadas
  * Sección "Por tanto, se acuerda:" con 4 puntos:
    1. Avalar la propuesta
    2. Avalar la participación del equipo
    3. Avalar el presupuesto
    4. Ratificar la calificación
  * Espacio para firma del Presidente del Consejo
* Función generar_acuerdo_word(datos: Dict) -> bytes : Retorna bytes listos para subir a S3

Lección

El patrón "generador de documento en backend + subida a S3 + registro en BD" es transversal a todos los módulos del sistema: Rúbrica Excel, Form-04 PDF, Form-05 Excel, Form-06 Excel, y ahora Acuerdos Word. Mantener consistencia en este patrón facilita el mantenimiento.

ETAPA 143: Frontend - Selects Dinámicos en Lugar de Inputs Numéricos

Contexto

"EL ARCHIVO COMPLETO DEL FRONTEND CARAJO" El usuario solicitó el archivo completo del frontend con todos los cambios integrados. La refactorización reemplazó los inputs numéricos por selects dinámicos.

Qué se hizo con IA

* Carga de catálogos en paralelo : Promise.all([listarTiposAcuerdo(), listarTiposHora()])
* Carga de propuestas disponibles : Solo cuando el director abre el formulario
* Select de Propuesta : Muestra {codigoPropuesta} - {titulo} en lugar de IDs
* Select de Tipo de Acuerdo : Muestra {nombre} (ej: "Aval Coordinadora", "Aval Participante")
* Select de Tipo de Hora : Muestra {codigo} - {descripcion} (ej: "VIE - Vicerrectoría de Investigación")
* Helpers de visualización : obtenerTipoAcuerdoNombre(id) y obtenerTipoHoraNombre(id) para mostrar nombres en la tabla en lugar de IDs

Prompts representativos

"Dame el archivo completo del frontend" "EL ARCHIVO COMPLETO DEL FRONTEND CARAJO" (El usuario tuvo que insistir dos veces para obtener el archivo completo sin cortes.)

ETAPA 144: Bug - Documento Generado No Se Subía a S3

Contexto

"Em creo que no lo hiciste bien porque no se guardo en S3" La primera versión del endpoint generar-documento solo devolvía el documento como StreamingResponse (descarga temporal en el navegador), pero  nunca lo subía a S3  ni actualizaba rutaArchivo en la BD.

Alucinación detectada

La IA asumió que devolver el documento como descarga era suficiente, sin considerar que el documento oficial debía quedar registrado como evidencia permanente en S3 y en PropuestaDocumentos.

Qué se hizo con IA

* Subida a S3 : s3_client.put_object(Bucket=S3_BUCKET_NAME, Key=ruta_s3, Body=doc_bytes, ContentType="...")
* Actualización del acuerdo : acuerdo.rutaArchivo = ruta_s3
* Endpoint de descarga : GET /{acuerdo_id}/documento que redirige a la URL pública de S3
* Indicador visual : Botón "📄 Descargar" (verde) si ya existe, "⚙️ Generar" (ámbar) si no existe

ETAPA 145: Generación Automática al Crear Acuerdo

Contexto

"Te recuerdo que se debe guardar el documento al crear el acuerdo no es algo que controle el usuario es tema del sistema" El usuario corrigió el diseño: la generación del documento no debía ser una acción manual del usuario, sino  automática  al crear el acuerdo. El flujo correcto es: usuario llena formulario → backend crea acuerdo → backend genera documento → backend sube a S3 → backend actualiza rutaArchivo.

Qué se hizo con IA

* Integración en crear_acuerdo : El endpoint POST / ahora hace todo en una transacción:
  1. Crear acuerdo en BD
  2. Obtener datos completos (propuesta, escuela, modalidad, integrantes)
  3. Generar documento Word con generar_acuerdo_word()
  4. Subir a S3
  5. Actualizar acuerdo.rutaArchivo
  6. Commit
* Frontend simplificado : El botón en la tabla solo dice "📄 Descargar" (el documento ya existe desde la creación)
* Mensaje de éxito : "El acuerdo se registró correctamente y el documento oficial fue generado."

Lección

Las operaciones del sistema (generar evidencia, registrar auditoría, notificar)  no deben delegarse al usuario . Si el usuario crea un acuerdo, el sistema debe garantizar que toda la evidencia asociada se genere automáticamente, sin requerir acciones adicionales.

ETAPA 146: Bug - Ruta S3 Incorrecta (acuerdos/ vs propuestas/)

Contexto

"No no ya vi que pasa estas creando una carpeta nueva donde estas metiendo los acuerdos, pero la idea era que todos los documentos de las propuestas cayeran a la misma ruta de siempre, por eso no lo encontraba" La primera versión guardaba los acuerdos en acuerdos/{propuesta_id}/, pero el expediente del investigador busca documentos en propuestas/{propuesta_id}/. Por eso los acuerdos no aparecían en el expediente.

Qué se hizo con IA

* Cambio de ruta : De acuerdos/{propuesta_id}/{nombre} a propuestas/{propuesta_id}/{nombre}
* Consistencia con otros documentos : Ahora Form-04, Form-05, Form-06, Dictamen y Acuerdos comparten la misma carpeta en S3

Alucinación detectada

La IA creó una carpeta separada acuerdos/ asumiendo que era buena práctica organizar por tipo, sin considerar que el resto del sistema espera todos los documentos de una propuesta en la misma ruta.

Lección

La organización de archivos en S3 debe ser  consistente con cómo el sistema los busca . Si el expediente busca en propuestas/{id}/, todos los documentos deben ir ahí, sin importar su tipo. La diferenciación por tipo se hace en la BD (tipoDocumentoId), no en la ruta de S3.

ETAPA 147: Registrar Acuerdo en PropuestaDocumentos para Visibilidad Transversal

Contexto

"A ver pedazo de ingrata tienes que guardar en la tabla [...] Para que otros roles registren que los acuerdos estan sino como los encuentran" Incluso después de subir el acuerdo a S3 en la ruta correcta,  no aparecía en el expediente  porque no se registraba en la tabla PropuestaDocumentos. Esa tabla es el índice que consultan todos los módulos para saber qué documentos tiene una propuesta.

Qué se hizo con IA

* Cálculo de checksum : hashlib.sha256(doc_bytes).hexdigest()
* Verificación de tipo de documento : Confirmar que existe TiposDocumento con ID para "Acuerdo de Consejo"
* Inserción en PropuestaDocumentos :

nuevo_documento = PropuestaDocumentos(
    propuestaId=propuesta.propuestaId,
    tipoDocumentoId=TIPO_DOC_ACUERDO,
    rutaArchivo=ruta_s3,
    nombreArchivo=nombre_archivo,
    tamanioBytes=len(doc_bytes),
    checksum=checksum,
    usuarioCargaId=usuario.usuarioId,
    activo=True,
    ...
)
db.add(nuevo_documento)



* Doble registro : El acuerdo queda en AcuerdosConsejo (con metadatos específicos) Y en PropuestaDocumentos (para visibilidad transversal)

Script SQL de catálogo

INSERT INTO "TiposDocumento" ("nombreTipoDocumento", "descripcion", "activo")
VALUES ('Acuerdo de Consejo', 'Acuerdo oficial del Consejo de Escuela (Form-07/Form-08)', TRUE)
RETURNING "tipodocumentoid";



Lección

PropuestaDocumentos es el  índice maestro  de evidencias de una propuesta. Cualquier documento oficial (PDF, Excel, Word) que genere el sistema debe registrarse ahí, sin importar si también existe en una tabla especializada (AcuerdosConsejo, Dictamenes, etc.). Sin este doble registro, el documento es invisible para otros módulos.

ETAPA 148: SubsanacionModal con Modo Alto Contraste WCAG AAA

Contexto

"Agregale las cosas para el modo alto contraste a esta ventana" El componente SubsanacionModal.jsx no tenía soporte para modo alto contraste, lo que lo hacía inaccesible para usuarios con discapacidad visual.

Qué se hizo con IA

* Detección automática de modo alto contraste :
  * Verificación de clase en body/documentElement
  * Verificación de localStorage
  * Verificación de preferencia del sistema (prefers-contrast: more)
* MutationObserver : Escucha cambios en tiempo real si el usuario activa/desactiva el modo
* Sistema de temas (tema object)  con paleta WCAG AAA:
  * Fondo: #000000 (negro puro)
  * Texto: #ffffff (blanco puro) o #ffff00 (amarillo para acentos)
  * Bordes: 2-3px sólidos blancos
  * Foco: outline amarillo de 3px con offset
* Adaptaciones específicas :
  * Overlay: 95% opacidad negra (vs 60% azul)
  * Bordes redondeados eliminados (borderRadius: 0px)
  * Checkboxes seleccionados: fondo amarillo con texto negro
  * Botón primario: amarillo con texto negro
  * Eliminación de backdropFilter: blur (no funciona en alto contraste)
* Atributos de accesibilidad : aria-label, aria-hidden en iconos decorativos

ETAPA 149: Refactor - Delegar al CSS Global con Variables --color-*

Contexto

"Mira un ejemplo de alto contraste" El usuario compartió su CSS global con variables --color-* y la clase .high-contrast-mode. Este enfoque era  mucho más limpio  que el objeto tema en JavaScript que la IA había implementado.

Qué se hizo con IA

* Eliminación del objeto tema : Removido todo el código JavaScript de temas
* Uso de variables CSS : color: 'var(--color-texto-principal)', backgroundColor: 'var(--color-fondo-tarjeta)', etc.
* Uso de clases existentes : className="card", className="btn-access", className="btn-outline" ya tienen definidos los comportamientos :hover y .high-contrast-mode en el CSS global
* Detección simplificada : Solo se mantiene la lógica para saber si esAltoContraste (para borderRadius: 0px en alto contraste, ya que eso no se puede hacer con variables CSS)
* Uso estratégico de !important  en el CSS global para ganar sobre estilos inline de React

Ventajas del enfoque con CSS variables

1. Mantenibilidad : Cambiar el amarillo #FFFF00 por cian #00FFFF solo requiere editar el CSS, no tocar React
2. Consistencia : Todos los componentes usan las mismas variables, garantizando uniformidad visual
3. Performance : El navegador maneja las variables CSS de forma nativa, sin JavaScript
4. Separación de responsabilidades : El CSS maneja la presentación, el React maneja la lógica

Lección

Cuando un proyecto ya tiene un sistema de diseño basado en CSS variables,  la IA debe respetarlo y delegar al CSS  en lugar de reimplementar la lógica de temas en JavaScript. Esto produce código más limpio, mantenible y consistente.

ETAPA 150: Fix Error 405 Method Not Allowed en Render

Contexto

"Failed to load resource: the server responded with a status of 405 ()"   "Este error me apareia al intentar agregar un nuevo rol tu me habias dicho que era por estar alojado en una cloud y era sencillo de arreglar" Al intentar crear un rol desde el frontend en producción (Render), el servidor respondía 405 Method Not Allowed. Este error no ocurría en local.

Diagnóstico

El error 405 en Render (pero no en local) es un clásico causado por la  barra final (trailing slash)  en las rutas POST:

* Backend : @router.post("/roles") (sin barra)
* Frontend : api.post('/api/admin/roles', data) (sin barra) En local, FastAPI es indulgente y redirige automáticamente. Pero en Render, detrás de un proxy, la redirección 301 Moved Permanently convierte el POST en GET (comportamiento estándar de HTTP), y el endpoint solo acepta POST →  405 Method Not Allowed .

Qué se hizo con IA

* Diagnóstico de las 3 causas posibles :
  1. Trailing slash (la más común en nube)
  2. Método HTTP incorrecto en frontend
  3. Decorador incorrecto en backend
* Solución : Hacer que la ruta en frontend y backend coincidan  exactamente , preferiblemente  sin  barra al final
* Verificación de coherencia : Revisar que el prefix del router y todas las rutas usen el mismo patrón

Mecanismo del bug

Frontend: POST /api/admin/roles (sin barra)
   ↓
Render proxy: "Esta ruta no existe, pero /api/admin/roles/ sí"
   ↓
Render proxy: 301 Redirect → /api/admin/roles/
   ↓
Navegador: Convierte POST a GET automáticamente (RFC 7231)
   ↓
Backend: GET /api/admin/roles/ → "Solo tengo POST" → 405



Lección

En entornos de producción con proxy (Render, Vercel, Heroku, AWS), las rutas deben coincidir  exactamente  entre frontend y backend, incluyendo barras finales. La indulgencia de FastAPI en local oculta este bug hasta el despliegue.

4. Estadísticas Finales de la Parte 15

Interacciones con IA

* Total de mensajes del usuario documentados:  ~50
* Prompts significativos:  ~35
* Respuestas extensas de la IA:  ~45

Errores corregidos

* Botón inútil en bandeja:  1
* Campo inexistente (presupuestoSolicitado):  1
* Placeholders genéricos en expediente:  1
* 21 PDFs duplicados en S3:  1  (bug crítico)
* Parser aislado del endpoint de subida:  1
* tipoDictamenId = null bloqueando botón:  1
* Filtro de tipo de dictamen faltante:  1
* Tipo de dictamen condicional incorrecto:  1
* UX deficiente (inputs numéricos):  1
* Documento no subido a S3:  1
* Generación manual vs automática:  1
* Ruta S3 aislada (acuerdos/):  1
* Acuerdo no visible en expediente:  1
* Lógica inline redundante de alto contraste:  1
* Error 405 en Render:  1
* Total: 18 errores corregidos

Alucinaciones detectadas

* Campo presupuestoSolicitado inexistente:  1
* Descarga temporal sin S3:  1
* Ruta aislada acuerdos/:  1
* Total: 3 alucinaciones

Archivos afectados

* Backend :
  * src/api/routers/comite_tecnico.py (expediente, propuestas_asignadas, emitir_dictamen)
  * src/api/routers/archivos.py (UPSERT + parser integrado)
  * src/api/routers/consejo_escuela.py (catálogos, crear_acuerdo con generación automática)
  * src/services/acuerdo_generator.py (nuevo, generador Word)
  * src/api/routers/admin/usuarios.py (trailing slash fix)
* Frontend :
  * src/pages/comiteTecnico/BandejaDeCompletitud.jsx (renombrar ID 5, quitar Aprobar)
  * src/pages/comiteTecnico/ExpedientePropuesta.jsx (renderizar datos reales)
  * src/pages/consejoEscuela/AcuerdosConsejo.jsx (selects dinámicos, descarga automática)
  * src/pages/investigador/FormularioProyecto.jsx (subida solo al finalizar)
  * src/components/SubsanacionModal.jsx (alto contraste)
  * src/services/consejoEscuelaService.js (métodos nuevos)
* Total: 11+ archivos

Patrones arquitectónicos consolidados

1. UPSERT en subida de documentos : Verificar existencia previa antes de INSERT
2. Doble registro : Tabla especializada + PropuestaDocumentos para visibilidad transversal
3. Generación automática : El sistema genera evidencia sin intervención del usuario
4. Ruta unificada en S3 : propuestas/{id}/ para todos los documentos de una propuesta
5. Filtrado por tipo : Consultas de dictámenes siempre filtran por tipoDictamenId
6. CSS variables para accesibilidad : Delegar al CSS global en lugar de lógica inline

5. Lecciones Aprendidas

5.1 Sobre normalización de base de datos

1. No asumir campos : La IA debe verificar el schema antes de escribir código que interactúa con la BD. getattr(propuesta, 'presupuestoSolicitado', 0) es una alerta roja: si el campo no existe, el getattr siempre devuelve 0.
2. Los datos están normalizados : El presupuesto no está en Propuestas, está en PresupuestoPropuesta. Las horas no están en Propuestas, están en IntegrantesEquipoPropuesta. La modalidad no está en Propuestas, está en Modalidades.
3. Agrupar por dimensión : Cuando los datos están normalizados por año, agruparlos en un diccionario presupuesto_por_anio es más útil para el frontend que una lista plana.

5.2 Sobre duplicación de recursos

1. El frontend no debe disparar subidas en cada navegación : La generación de documentos oficiales debe ser una operación explícita del usuario (clic en "Finalizar"), no un efecto secundario.
2. UPSERT es obligatorio en recursos reemplazables : Si un documento puede ser reemplazado, el backend debe verificar existencia previa, desactivar el viejo y subir el nuevo. Siempre.
3. Checksum para detectar idempotencia : Si el checksum del nuevo archivo es idéntico al previo, no hacer nada. Esto evita duplicación incluso si el frontend dispara múltiples subidas.
4. Limpieza de datos corruptos : Además de arreglar el código, preparar scripts SQL de limpieza para los datos ya afectados.

5.3 Sobre tipos y categorías

1. Filtrar por tipo en consultas : Cuando una entidad tiene subtipos (dictámenes 1/2/3, documentos 1-7), todas las consultas deben filtrar por tipo. Buscar "cualquiera" es casi siempre un bug.
2. El tipo representa quién, no qué : tipoDictamenId representa quién emite el dictamen (Vinculación/Comité/CIE), no qué recomienda. La recomendación va en el contenido.
3. Asignar tipo al crear : El endpoint que crea un recurso debe asignar el tipo correcto basándose en el contexto (quién llama), no en el contenido (qué recomienda).

5.4 Sobre visibilidad transversal de documentos

1. PropuestaDocumentos es el índice maestro : Cualquier documento oficial debe registrarse ahí, sin importar si también existe en una tabla especializada.
2. Ruta unificada en S3 : Todos los documentos de una propuesta van en propuestas/{id}/, sin carpetas por tipo. La diferenciación se hace en la BD.
3. Doble registro : Tabla especializada (metadatos específicos) + PropuestaDocumentos (visibilidad transversal). Ambos son necesarios.

5.5 Sobre accesibilidad

1. Delegar al CSS global : Si el proyecto ya tiene un sistema de diseño con CSS variables, la IA debe respetarlo y no reimplementar lógica de temas en JavaScript.
2. !important es necesario en React : Los estilos inline de React ganan sobre CSS normal. Para que el modo alto contraste siempre gane, se necesita !important en el CSS global.
3. Paleta WCAG AAA : Negro puro (#000000) + blanco (#ffffff) + amarillo (#ffff00) ofrece contraste 21:1, el máximo posible. Verde neón (#00ff00) para estados positivos.
4. Foco de teclado visible : outline: 3px solid con outline-offset es esencial para usuarios que navegan solo con teclado. :focus-visible diferencia clic de teclado.

5.6 Sobre despliegue en la nube

1. Trailing slash importa en producción : FastAPI es indulgente en local, pero los proxies en la nube (Render, Vercel) son estrictos. Las rutas deben coincidir exactamente.
2. Redirección 301 convierte POST en GET : Es comportamiento estándar de HTTP. Si el proxy redirige, el POST se pierde.
3. Probar en la nube desde el inicio : Bugs que no aparecen en local sí aparecen en producción. Tener un entorno de staging en la nube desde el inicio del proyecto ahorra tiempo.

5.7 Sobre UX de formularios

1. No pedir IDs al usuario : Los selects dinámicos con catálogos del backend son siempre mejores que inputs numéricos para IDs.
2. Generación automática de evidencia : Las operaciones del sistema (generar documento, registrar auditoría) no deben delegarse al usuario. Si el usuario crea un acuerdo, el sistema genera el documento automáticamente.
3. Botones sin funcionalidad erosionan confianza : Si un botón "no hace ni porqueria" (en palabras del usuario), eliminarlo. Mejor menos botones que todos funcionen, que muchos botones que no hagan nada.

6. Conclusión

Esta decimoquinta parte documenta una fase de  consolidación y refactorización , donde se corrigieron bugs arquitectónicos importantes (duplicación de PDFs, tipos de dictamen, visibilidad de acuerdos) y se mejoró la accesibilidad (alto contraste WCAG AAA) y la UX (selects dinámicos, generación automática).

Fortalezas demostradas por la IA

1. Diagnóstico de bugs sutiles : Identificación de que los 21 PDFs venían de subidas en cada paso, de que el tipoDictamenId = null bloqueaba el botón, y de que la ruta acuerdos/ aislaba los documentos del expediente.
2. Patrones arquitectónicos : Aplicación consistente del patrón "generador en backend + S3 + doble registro en BD" a todos los módulos (Rúbrica, Form-04, Form-05, Form-06, Acuerdos).
3. Accesibilidad WCAG AAA : Implementación de alto contraste con paleta óptima (negro/blanco/amarillo), foco de teclado visible, y delegación al CSS global con variables.
4. Diagnóstico de bugs de nube : Identificación del trailing slash como causa del error 405 en Render, con explicación del mecanismo de redirección POST→GET.

Debilidades detectadas

1. Asumir campos inexistentes : La IA usó getattr(propuesta, 'presupuestoSolicitado', 0) sin verificar el schema, causando que el expediente siempre mostrara 0.
2. Descarga temporal sin S3 : La primera versión del generador de acuerdos solo devolvía el documento como descarga, sin subirlo a S3 ni registrarlo en PropuestaDocumentos.
3. Ruta aislada : Creación de carpeta acuerdos/ separada de propuestas/, ignorando que el expediente busca en la ruta unificada.
4. No entregar archivos completos : El usuario tuvo que insistir ("EL ARCHIVO COMPLETO DEL FRONTEND CARAJO") para obtener el archivo completo sin cortes.
5. Lógica inline redundante : Implementación de alto contraste con objeto tema en JavaScript en lugar de delegar al CSS global con variables.

Estado del proyecto tras esta parte

* ✅ Bandeja de Completitud con etiquetas correctas y sin botón inútil
* ✅ Expediente del evaluador con presupuesto real y desglose por año
* ✅ Bug de 21 PDFs duplicados corregido (UPSERT + subida solo al finalizar)
* ✅ Parser de Form-04 integrado en endpoint de subida (subir + parsear en una operación)
* ✅ Separación correcta de tipos de dictamen (Vinculación=1, Comité=2, CIE=3)
* ✅ Módulo de Acuerdos de Consejo refactorizado:
  * Selects dinámicos con catálogos del backend
  * Generación automática de Form-07/Form-08 al crear acuerdo
  * Subida a S3 en ruta unificada propuestas/{id}/
  * Registro en PropuestaDocumentos para visibilidad transversal
* ✅ SubsanacionModal con modo alto contraste WCAG AAA
* ✅ Refactor de alto contraste delegando al CSS global con variables --color-*
* ✅ Fix de error 405 Method Not Allowed en Render (trailing slash)
* ⏳ Pendiente: Aplicar trailing slash fix a otros endpoints POST/PUT/PATCH

Cobertura de features

* ✅  Expediente completo del evaluador : Datos reales de presupuesto, integrantes, contenido
* ✅  Prevención de duplicados : UPSERT con checksum en backend + subida controlada en frontend
* ✅  Tipos de dictamen : Filtrado correcto por tipo en todas las consultas
* ✅  Acuerdos de Consejo : Generación automática + S3 + visibilidad transversal
* ✅  Accesibilidad : Alto contraste WCAG AAA con CSS variables
* ✅  Despliegue en nube : Fix de trailing slash para Render
* ⏳  Auditoría de rutas : Pendiente revisar todos los endpoints POST/PUT/PATCH para coherencia de trailing slash

Documento generado:  Diciembre 2026  Versión:  15.0 (Expediente Completo, Bug de Documentos Duplicados y Módulo de Acuerdos de Consejo)  Complementa:

* Partes 1-14 (Documentación anterior)

Capítulo 4: Refactorización UPSERT de Archivos, Filtros Backend y Migración N:N Escuelas-Campus

1. Introducción

Esta parte documenta una serie de refactorizaciones arquitectónicas profundas que se ejecutaron tras la Parte 15. El trabajo se centró en cuatro frentes principales: (1) la  refactorización del endpoint de subida de archivos  con lógica UPSERT inteligente que evita duplicados y archivos fantasma en S3; (2) la  corrección de los filtros de paginación  en el módulo de Usuarios, donde el filtrado del lado del cliente rompía la paginación del backend; (3) la  migración de la relación Escuelas-Campus de 1 a N a N a N , siguiendo una solicitud del profesor y sin dañar los datos existentes; y (4) la resolución de una  cadena de errores en cadena  (CORS, 405, 422, AmbiguousForeignKeysError) que surgieron al desplegar los cambios en Render. El trabajo fue particularmente desafiante por la cantidad de bugs secundarios que aparecieron al modificar código aparentemente aislado: cambiar un parámetro en el router rompía el servicio, agregar CORS revelaba errores de tipo, corregir el tipo revelaba joins ambiguos, y corregir el join revelaba campos serializados incorrectamente. Cada fix revelaba el siguiente bug, obligando a iterar cuidadosamente.

2. Resumen Ejecutivo

Etapa	Descripción	Nivel de uso IA	Errores corregidos
151	UPSERT en endpoint /archivos (soft-delete previo + delete S3)	Alto (transacción segura)	1 (duplicados masivos)
152	Refactor: UPDATE en lugar de soft-delete (ahorrar IDs SMALLSERIAL)	Alto (optimización)	1 (desperdicio de IDs)
153	Verificación activa con head_object para archivos fantasma	Alto (resiliencia S3)	1 (archivo falta en S3)
154	Bug crítico: orden de operaciones borraba el archivo recién subido	Alto (análisis logs)	1 (auto-borrado)
155	Discusión: S3 sí hace upsert implícito (no borrar, solo sobrescribir)	Medio (aclaración conceptual)	1 (lógica innecesaria)
156	Simplificación final: solo UPSERT en BD, S3 sobrescribe	Medio (código limpio)	1 (complejidad excesiva)
157	Error 400 Supabase: URL con caracteres sin codificar	Alto (urllib.parse.quote)	1 (InvalidKey)
158	UserForm: roles no aparecen tras asignar (lazy loading)	Alto (fix frontend + backend)	1 (nombreRol null)
159	Usuarios.jsx: filtro inactivos no funciona (filtrado cliente)	Alto (análisis arquitectura)	1 (paginación rota)
160	Backend: parámetro activo en listar_usuarios router + service	Medio (parámetro faltante)	1 (TypeError)
161	CORS bloqueando Vercel → Render (middleware faltante)	Alto (configuración nube)	1 (No Allow-Origin header)
162	Error 405 Method Not Allowed (trailing slash en Render)	Alto (diagnóstico proxy)	1 (redirección POST→GET)
163	Error 422 al cambiar estado (objeto anidado {activo:{activo:false}})	Medio (fix adminService)	1 (validación esquema)
164	AmbiguousForeignKeysError en JOIN UsuarioRol	Alto (onclause explícito)	1 (3 FKs a Usuarios)
165	Migración SQL Escuelas-Campus de 1:N a N:N (sin perder datos)	Alto (transacción segura)	0
166	Backend: modelo EscuelaCampus + funciones especializadas	Alto (CRUD N a N)	0
167	Frontend: multi-checkbox para campus en CatalogoForm	Alto (UX N a N)	0
168	AttributeError: InstrumentedList no tiene nombreCampus	Alto (serialización lista)	1 (relación 1→N cambió a N)
169	Error 422 al crear etapa (campos obligatorios faltantes)	Alto (configuración completa)	1 (schema incompleto)

Estadísticas adicionales:

* Errores corregidos:  15
* Alucinaciones detectadas:  3  (soft-delete innecesario, archivo fantasma no verificado, campos faltantes en etapas)
* Archivos creados/modificados:  12+
* Tecnologías: S3 head_object, UPSERT, urllib.parse.quote, SQLAlchemy onclause, N a N con tabla intermedia

3. Detalle por Etapa

ETAPA 151: UPSERT en Endpoint /archivos (Soft-Delete Previo + Delete S3)

Contexto

"Puedes reparar lo que dijimos de evitar que se suba el mismo archivo dos veces, aprovechando la tabla de documentos podemos revisar si ya hay un registro de ese tipo de archivo para esa propuesta y asi borrar el viejo para que se reemplaze con el nuevo" El endpoint original siempre hacía INSERT en PropuestaDocumentos, acumulando duplicados cuando el mismo archivo se subía múltiples veces.

Qué se hizo con IA

* Búsqueda de documento previo activo : sesion.query(PropuestaDocumentos).filter(propuestaId, tipoDocumentoId, activo=True).first()
* Detección de idempotencia por checksum : Si el checksum SHA-256 coincide, no hacer nada
* Si existe pero cambió :
  1. s3_client.delete_object() para borrar archivo viejo de S3
  2. documento_previo.activo = False (soft-delete en BD)
  3. Subir nuevo archivo y crear nuevo registro
* Respuesta enriquecida : Campo "reemplazado": true/false

Lección

El patrón UPSERT es esencial cuando un recurso puede ser reemplazado. El checksum permite detectar idempotencia sin necesidad de comparar contenido byte a byte.

ETAPA 152: Refactor - UPDATE en Lugar de Soft-Delete (Ahorrar IDs)

Contexto

"Pero no hace falta desactivar el viejo registro de la base, para que si el URL al final va a apuntar al mismo lugar es un gasto de ids" El usuario observó que hacer soft-delete (activo = False) y crear un registro nuevo desperdiciaba IDs de la secuencia SMALLSERIAL (que tiene límite de ~32,000).

Qué se hizo con IA

* UPDATE real en lugar de INSERT : Reutilizar el mismo documentoId
* Campos actualizados : rutaArchivo, nombreArchivo, tamanioBytes, checksum, fechaCarga, usuarioAuditoriaId, ultimaAuditoria
* Solo INSERT si no existe : Si documento_existente es None, crear nuevo registro
* Auditoría intacta : Se actualizan campos de auditoría sin crear filas basura

Lección

Cuando el usuario tiene razón en una observación técnica (como el desperdicio de IDs), la IA debe aceptar inmediatamente y refactorizar, no insistir con la solución anterior. Los IDs SMALLSERIAL son un recurso finito que debe conservarse.

ETAPA 153: Verificación Activa con head_object para Archivos Fantasma

Contexto

"Revisa bien el endpoint porque creo que al guardar una propuesta despues de borrarla no esta llegando a S3" El usuario detectó un escenario sutil: si el archivo se elimina manualmente de S3 pero el registro en la BD sigue activo con el mismo checksum, la optimización del checksum saltaba la subida y el archivo seguía faltando.

Qué se hizo con IA

* Verificación con head_object : Antes de saltarse la subida por checksum idéntico, verificar que el archivo realmente exista en S3

try:
    s3_client.head_object(Bucket=S3_BUCKET_NAME, Key=documento_existente.rutaArchivo)
    return {"mensaje": "El archivo es idéntico y existe en S3. No se realizaron cambios."}
except Exception:
    print("⚠️ El registro existe en BD pero el archivo falta en S3. Re-subiendo.")



* head_object es ligera : Solo verifica existencia, no descarga el archivo
* Resiliencia : Si falta en S3, forzar la subida de nuevo sin importar el checksum

Lección

Las optimizaciones (como saltar subida por checksum) deben verificar activamente que las condiciones se cumplen, no asumirlo. Un archivo puede faltar en S3 por múltiples razones (borrado manual, corrupción, migración), y la BD no necesariamente lo sabe.

ETAPA 154: Bug Crítico - Orden de Operaciones Borraba el Archivo Recién Subido

Contexto

Logs de Render mostraban:

Archivo subido a S3: propuestas/29/Form04_29.pdf
🔄 Actualizando documento existente (ID: 321)
Archivo anterior eliminado de S3 exitosamente.



El usuario notó:  "No creo que esto signifique que haces el proceso al reves"

Diagnóstico

Si el nuevo archivo tiene el  mismo nombre  que el anterior (Form04_29.pdf), la lógica hacía:

1. Sube archivo nuevo a S3 (sobrescribe el viejo)
2. Ejecuta delete_object con la  misma ruta
3. Resultado : Borra el archivo nuevo que acababa de subir

Qué se hizo con IA

* Orden correcto :
  1. Subir archivo nuevo a S3 (sobrescribe automáticamente)
  2. SOLO SI  la ruta anterior es diferente, eliminar archivo viejo
* Condición de seguridad : if fue_reemplazo and ruta_anterior and ruta_anterior != ruta_s3:
* Logs explícitos con emojis : 📤, ✅, 🗑️, 🆕 para diagnóstico

Lección

En operaciones de reemplazo, el orden de operaciones es crítico. Si se borra antes de subir, hay riesgo de pérdida total; si se borra después con la misma ruta, se borra el archivo nuevo. La condición ruta_anterior != ruta_s3 es la protección clave.

ETAPA 155: Discusión - S3 Sí Hace Upsert Implícito

Contexto

"No seria mas facil borrar primero revisar que no hay nada en S3 y luego ahi si cargar el archivo en la misma ruta" El usuario sugirió borrar primero y luego subir. La IA explicó por qué esto es peligroso:

Qué se hizo con IA

* Riesgo 1: Hueco de la Muerte : Si se borra primero, hay 2-3 segundos donde cualquier usuario que intente abrir el PDF recibe error 404
* Riesgo 2: Pérdida total : Si la subida falla después de borrar, se pierden ambos archivos
* Aclaración clave : S3 sobrescribe automáticamente cuando se sube a la misma Key. No es necesario borrar antes
* Write-Then-Delete : El estándar de oro es subir primero, borrar después (solo si la ruta cambió)

Lección

S3 funciona por "Claves" (Keys/Rutas). Subir a una Key existente sobrescribe de forma atómica e instantánea. Esto es diferente a un sistema de archivos local donde a veces hay que borrar antes. Entender el comportamiento del storage es crucial para evitar bugs sutiles.

ETAPA 156: Simplificación Final - Solo UPSERT en BD, S3 Sobrescribe

Contexto

"Entonces no hay que borrar archivos en S3 para que vamos a borrarlo si con solo cuidar de no insertar doble la tabla de propuesta documentos basta" El usuario, con lógica impecable, concluyó: si S3 sobrescribe automáticamente y la BD ya no inserta duplicados (gracias al UPSERT), entonces  no hay necesidad de borrar nada de S3 .

Qué se hizo con IA

* Eliminación completa de delete_object : Toda la lógica de borrado de S3 se removió
* Código simplificado : Subir a S3 + UPSERT en BD. Punto.
* S3 hace el trabajo pesado : Cuando se sube a propuestas/29/Form04_29.pdf, S3 reemplaza los bytes automáticamente
* BD limpia : El UPSERT garantiza un solo registro activo por tipo de documento

Lección

A veces la solución más simple es la mejor. La IA había sobre-ingenierizado la solución con lógica de borrado innecesaria. El usuario, con su intuición de simplificación, identificó que S3 ya manejaba el reemplazo automáticamente. La complejidad innecesaria es un anti-patrón.

ETAPA 157: Error 400 Supabase - URL con Caracteres sin Codificar

Contexto

❌ ERROR al subir a S3: An error occurred (InvalidKey) when calling the PutObject operation: 
Invalid key: propuestas/30/APD (Biotecnología).pdf



Diagnóstico

El nombre del archivo APD (Biotecnología).pdf contiene:

* Espacios en blanco
* Paréntesis  ( y )
* Tilde  en "Biotecnología" S3 requiere que estos caracteres estén  codificados en formato URL  (percent-encoding).

Qué se hizo con IA

* Importación de urllib.parse
* Codificación del nombre : urllib.parse.quote(archivo.filename, safe='')
* Nombre original en BD : Se guarda el nombre legible (APD (Biotecnología).pdf) en nombreArchivo
* Nombre codificado en S3 : Se usa el codificado (APD%20%28Biotecnolog%C3%ADa%29.pdf) en rutaArchivo

Tabla de codificación

Nombre original	Nombre codificado para S3
APD (Biotecnología).pdf	APD%20%28Biotecnolog%C3%ADa%29.pdf
Form-04_29.pdf	Form-04_29.pdf (sin cambios)
Reporte 2024 (final).docx	Reporte%202024%20%28final%29.docx

Lección

Los nombres de archivo de los usuarios pueden contener cualquier carácter. Siempre codificar las rutas de S3 con urllib.parse.quote(safe='') para evitar errores InvalidKey. Mantener el nombre original en la BD para mostrarlo legible al usuario.

ETAPA 158: UserForm - Roles No Aparecen Tras Asignar (Lazy Loading)

Contexto

"Puedes ver que pasa que al agregar un nuevo rol ocupo recargar la ventana para que aparezca su nombre, y no se ve al agregarlo"

Diagnóstico

Cuando el backend crea la asignación en usuario_service.asignar_rol(), el objeto UsuarioRol retornado  tiene el rolId pero NO tiene cargada la relación rol  (porque SQLAlchemy no hace JOIN automático en objetos recién creados). Por eso nombreRol llegaba como null al frontend.

Qué se hizo con IA

Solución frontend (inmediata):

* Buscar el nombre localmente en el array roles que ya tiene el frontend:

const rolInfo = roles.find(r => r.rolId === parseInt(nuevoRolId));
const nuevoRolCompleto = {
  ...nuevoRol,
  nombreRol: nuevoRol.nombreRol || rolInfo?.nombreRol || 'Rol asignado'
};



Solución backend (definitiva):

* En _rol_resumen, hacer query explícito si la relación no está cargada:

if not nombre_rol and sesion:
    rol_completo = sesion.query(RolesSistema).filter(
        RolesSistema.rolId == asignacion.rolId
    ).first()
    if rol_completo:
        nombre_rol = rol_completo.nombreRol



* Pasar la sesión como parámetro: _rol_resumen(asignacion, sesion)

Lección

SQLAlchemy con lazy loading no carga automáticamente las relaciones en objetos recién creados. Si una función serializa un objeto que puede venir de dos fuentes (BD con relaciones cargadas vs. objeto nuevo), debe manejar ambos casos con un fallback explícito.

ETAPA 159: Usuarios.jsx - Filtro Inactivos No Funciona (Filtrado Cliente)

Contexto

"Por el momento esta page no parece manejar usuarios inactivos realmente, es culpa del endpoint que no los manda, o es que de plano este componente no esta hecho para manejarlos"

Diagnóstico

El componente  SÍ estaba diseñado  para manejar inactivos (tenía el dropdown, el estado filtroEstado y la lógica), pero tenía un  error de arquitectura grave :

const response = await adminService.listarUsuarios(params); // Trae 10 usuarios
let usuariosFiltrados = response.data.items || [];
// ❌ FILTRADO DESPUÉS DE PAGINAR
if (filtroEstado === 'inactivo') {
  usuariosFiltrados = usuariosFiltrados.filter(u => u.activo === false);
}



¿Qué pasaba?

1. Backend envía Página 1 con 10 usuarios (digamos, todos activos)
2. Usuario selecciona "Inactivo"
3. Frontend filtra esos 10 → resultado: 0 usuarios
4. Usuario piensa que no hay inactivos, pero podrían estar en página 2 o 3

Qué se hizo con IA

* Eliminar filtrado local : Confiar 100% en lo que devuelve el backend
* Enviar filtro al backend : Mapear filtroEstado a booleano:

let filtroActivo = undefined;
if (filtroEstado === 'activo') filtroActivo = true;
if (filtroEstado === 'inactivo') filtroActivo = false;
const params = { ..., activo: filtroActivo };



Lección

El filtrado del lado del cliente  rompe la paginación . Si el backend ya paginó, filtrar localmente reduce los resultados visibles sin ajustar el total. La regla de oro:  la BD hace el filtro, el navegador solo renderiza .

ETAPA 160: Backend - Parámetro activo en listar_usuarios (Router + Service)

Contexto

TypeError: listar_usuarios() got an unexpected keyword argument 'activo'



Diagnóstico

El router le pasaba activo=activo al servicio, pero la función en usuario_service.py no tenía ese parámetro definido.

Qué se hizo con IA

Router (usuarios.py):

@router.get("/usuarios", ...)
def listar_usuarios(
    ...,
    activo: Optional[bool] = None,  # ✅ NUEVO
):
    items, metadatos = usuario_service.listar_usuarios(
        ..., activo=activo,  # ✅ Pasar al servicio
    )



Service (usuario_service.py):

def listar_usuarios(
    ...,
    activo: bool | None = None,  # ✅ NUEVO
):
    ...
    if activo is not None:
        query = query.filter(Usuario.activo == activo)
    elif not incluir_inactivos:
        query = query.filter(Usuario.activo == True)



Lección

Cuando se agrega un parámetro en el router,  siempre  debe agregarse también en el servicio. La IA debe recordar verificar ambos archivos, no solo uno. Este tipo de error es común cuando se hace refactor incremental.

ETAPA 161: CORS Bloqueando Vercel → Render

Contexto

Access to XMLHttpRequest at 'https://sgpi-fondos-vie-reparaciones.onrender.com/...' 
from origin 'https://sgpi-fondos-vie-reparaciones-psi.vercel.app' 
has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present



Diagnóstico

El error de CORS es 100% un problema de configuración del backend en main.py. El navegador bloquea la petición antes de que llegue al router porque FastAPI no le está diciendo que confíe en el dominio de Vercel.

Qué se hizo con IA

* Middleware de CORS en main.py :

from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "http://localhost:3000",
        "http://localhost:5173",
        "https://sgpi-fondos-vie-reparaciones-psi.vercel.app",
        "https://sgpi-fondos-vie-reparaciones.vercel.app"
    ],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)



Lección

Cuando el frontend (Vercel) y el backend (Render) están en dominios distintos, el CORS es obligatorio. Sin el middleware, el navegador bloquea todas las peticiones cross-origin. Esto debe configurarse al inicio del proyecto, no cuando aparecen los errores.

ETAPA 162: Error 405 Method Not Allowed (Trailing Slash en Render)

Contexto

GET https://sgpi-fondos-vie-reparaciones.onrender.com/api/admin/usuarios?... 405 (Method Not Allowed)



Diagnóstico

El error 405 en un GET en Render (pero no en local) es causado por la  barra final (trailing slash) :

* Frontend: api.get('/api/admin/usuarios', { params }) (sin barra)
* Backend: @router.get("/usuarios/") (con barra) En local, FastAPI redirige automáticamente. En Render, el proxy emite una redirección 301 que  convierte el POST en GET  (comportamiento estándar HTTP), y el endpoint solo acepta POST →  405 .

Qué se hizo con IA

* Coherencia de barras : Asegurar que frontend y backend usen exactamente la misma ruta
* Verificar prefix en main.py : Si el prefix es /api/admin/usuarios y el router tiene @router.get("/usuarios"), la ruta real es /api/admin/usuarios/usuarios (duplicado)
* Prefix correcto : app.include_router(usuarios_router, prefix="/api/admin")

Lección

En entornos de producción con proxy (Render, Vercel), las rutas deben coincidir  exactamente , incluyendo barras finales. La indulgencia de FastAPI en local oculta este bug hasta el despliegue.

ETAPA 163: Error 422 al Cambiar Estado (Objeto Anidado)

Contexto

Failed to load resource: the server responded with a status of 405 ()
Error cambiando estado: AxiosError: Request failed with status 422



Diagnóstico

En el componente:

await adminService.cambiarEstadoUsuario(usuario.usuarioId, { activo: !usuario.activo });



Se pasa un  objeto : { activo: false } En el servicio:

cambiarEstadoUsuario: (id, activo) => api.put(`/api/admin/usuarios/${id}/estado`, { activo }),



JavaScript lo interpreta como: { activo: { activo: false } } (objeto anidado) El backend espera { "activo": false } (booleano), pero recibe un objeto anidado →  422 Unprocessable Entity .

Qué se hizo con IA

* Fix en adminService.js :

// ❌ ANTES
cambiarEstadoUsuario: (id, activo) => api.put(`/api/admin/usuarios/${id}/estado`, { activo }),

// ✅ DESPUÉS
cambiarEstadoUsuario: (id, data) => api.put(`/api/admin/usuarios/${id}/estado`, data),



Lección

Los errores 422 son de  validación de esquema , no de lógica. Cuando aparezcan, revisar el formato exacto del JSON que envía el frontend vs. lo que espera el esquema Pydantic. Los objetos anidados accidentales son un bug sutil de JavaScript.

ETAPA 164: AmbiguousForeignKeysError en JOIN UsuarioRol

Contexto

sqlalchemy.exc.AmbiguousForeignKeysError: Can't determine join between 'usuarios' and 'usuariorol'; 
tables have more than one foreign key constraint relationship between them.



Diagnóstico

La tabla UsuarioRol tiene  3 foreign keys  apuntando a Usuarios:

* usuarioId (el usuario dueño del rol)
* asignadoPorId (quién asignó el rol)
* usuarioAuditoriaId (quién lo modificó) Cuando se hace query.join(UsuarioRol) para filtrar por rol, SQLAlchemy no sabe  por cuál de las 3 columnas  unir.

Qué se hizo con IA

* JOIN con onclause explícito :

query = query.join(
    UsuarioRol, 
    Usuario.usuarioId == UsuarioRol.usuarioId  # ✅ onclause explícito
).filter(
    UsuarioRol.rolId == rol_id, 
    UsuarioRol.activo == True
)



* Subconsulta separada para count : Cuando hay joins con eager loads (selectinload), el count() puede fallar. Se usa una query separada con func.count().distinct()

Lección

Cuando una tabla tiene múltiples FKs hacia la misma tabla,  siempre  especificar el onclause en los joins. SQLAlchemy no puede adivinar cuál es la relación intencionada. Este error es silencioso hasta que se activa el filtro por rol.

ETAPA 165: Migración SQL Escuelas-Campus de 1:N a N:N

Contexto

"Ocupo hacer un pequeño cambio a peticion del profesor respecto al manejo de escuelas y campus. Pues una escuela puede estar en diferentes campus por lo que se necesita de una tabla N a N, pero ya que el sistema esta funcionando sobre la arquitectura anterior hay que hacer todos los cambios pertinentes empecemos por borrar el campo campus de las escuelas sin dañar la base de datos"

Qué se hizo con IA

* Migración en transacción  (BEGIN / COMMIT):
  1. Crear tabla intermedia EscuelaCampus con PK compuesta (escuelaId, campusId)
  2. Migrar datos existentes: INSERT INTO EscuelaCampus SELECT escuelaId, campusId, TRUE FROM Escuelas WHERE campusId IS NOT NULL
  3. Eliminar constraint FK: ALTER TABLE Escuelas DROP CONSTRAINT IF EXISTS escuelas_campusid_fkey
  4. Eliminar columna: ALTER TABLE Escuelas DROP COLUMN IF EXISTS campusId
* ON CONFLICT DO NOTHING : Evita errores si ya existe la asociación
* ON DELETE CASCADE : Si se borra una escuela o campus, se borran las asociaciones automáticamente

Lección

Las migraciones de esquema en producción deben hacerse en  transacciones  para garantizar atomicidad. Si algo falla, todo se revierte y los datos quedan intactos. El orden lógico es: crear nueva estructura → migrar datos → eliminar estructura vieja.

ETAPA 166: Backend - Modelo EscuelaCampus + Funciones Especializadas

Contexto

Tras la migración SQL, el backend debía actualizarse para manejar la relación N a N sin romper el CRUD genérico que funcionaba para los otros 25 catálogos.

Qué se hizo con IA

* Modelo EscuelaCampus : Tabla intermedia con campos de auditoría
* Relaciones en Escuela :

escuela_campus_rel = relationship("EscuelaCampus", back_populates="escuela", cascade="all, delete-orphan")
campus = relationship("Campus", secondary="escuelacampus", viewonly=True)



* Funciones especializadas en el servicio :
  * crear_escuela(): Recibe campusIds: list[int], crea las asociaciones
  * actualizar_escuela(): Sincroniza asociaciones (borra anteriores, crea nuevas)
* Router con rama especial : Solo cuando clave == "escuelas", usa las funciones especializadas; el resto usa el CRUD genérico

Lección

Cuando un catálogo tiene una necesidad especial (como N a N), no hay que romper el CRUD genérico que funciona para los demás. La estrategia es: agregar funciones especializadas solo para ese catálogo, y en el router hacer una rama condicional. Esto mantiene el código limpio y no afecta a los otros 25 catálogos.

ETAPA 167: Frontend - Multi-Checkbox para Campus en CatalogoForm

Contexto

El formulario de escuelas debía cambiar de un <select> simple (un campus) a un selector múltiple (varios campus).

Qué se hizo con IA

* Nuevo tipo de campo multi-checkbox : Grupo de checkboxes para selección múltiple
* Carga dinámica de opciones : Al abrir el formulario de escuelas, hace petición para obtener campus activos
* Manejo de arrays : campusIds: list[int] en lugar de campusId: int
* Adaptación al editar : Convierte [{campusId: 1, nombreCampus: "..."}] a [1] para marcar checkboxes
* Tabla con badges : En Catalogos.jsx, los campus se muestran como etiquetas visuales

Lección

Los checkboxes múltiples son más accesibles y fáciles de usar que un <select multiple>, especialmente para relaciones N a N con pocos elementos. El usuario ve todas las opciones de un vistazo y puede marcar/desmarcar con un clic.

ETAPA 168: AttributeError - InstrumentedList No Tiene nombreCampus

Contexto

AttributeError: 'InstrumentedList' object has no attribute 'nombreCampus'



Diagnóstico

Como cambiamos la relación de  1 a N  a  N a N , el atributo registro.campus en SQLAlchemy dejó de ser un  único objeto  Campus y ahora es una  lista de objetos  (InstrumentedList). El código antiguo intentaba: registro.campus.nombreCampus → falla porque no se puede acceder a .nombreCampus sobre una lista.

Qué se hizo con IA

* Serialización correcta de la lista :

if clave == "escuelas":
    campus_list = getattr(registro, "campus", [])
    datos["campus"] = [
        {"campusId": c.campusId, "nombreCampus": c.nombreCampus}
        for c in campus_list
    ]
    if "nombreCampus" in datos:
        del datos["nombreCampus"]  # Eliminar campo viejo



Lección

Cuando se cambia la cardinalidad de una relación (de 1:1 o 1:N a N:N),  todos los lugares que accedían al atributo como objeto único deben actualizarse para manejar listas . Esto incluye serializers, templates, y cualquier lógica de negocio. El error InstrumentedList es el síntoma clásico.

ETAPA 169: Error 422 al Crear Etapa (Campos Obligatorios Faltantes)

Contexto

POST https://sgpi-fondos-vie-reparaciones.onrender.com/api/admin/etapas 422 (Unprocessable Content)



Diagnóstico

El esquema EtapaCreate en el backend requiere: convocatoriaId, nombreEtapa, fechaInicio, fechaFin, esBloqueante, rolResponsableId. Sin embargo, en CONFIG_CAMPOS del frontend, el catálogo 'etapas' solo tenía configurados nombreEtapa y orden. Al faltar campos obligatorios, Pydantic rechazaba la petición.

Qué se hizo con IA

* Configuración completa de etapas :

'etapas': {
  campos: [
    { nombre: 'convocatoriaId', label: 'Convocatoria', tipo: 'select-dinamico', requerido: true },
    { nombre: 'nombreEtapa', label: 'Nombre de la Etapa', tipo: 'text', requerido: true, maxLength: 100 },
    { nombre: 'fechaInicio', label: 'Fecha y Hora de Inicio', tipo: 'datetime-local', requerido: true },
    { nombre: 'fechaFin', label: 'Fecha y Hora de Fin', tipo: 'datetime-local', requerido: true },
    { nombre: 'esBloqueante', label: '¿Es una etapa bloqueante?', tipo: 'checkbox', requerido: false },
    { nombre: 'rolResponsableId', label: 'Rol Responsable (Opcional)', tipo: 'select-dinamico', requerido: false },
  ]
}



* Carga dinámica de opciones : Convocatorias y roles se cargan al abrir el formulario
* Nuevo tipo select-dinamico : Para selects que requieren datos del backend

Lección

La configuración de campos en el frontend debe reflejar  exactamente  los campos del esquema Pydantic del backend. Si el backend exige 6 campos, el frontend debe tener 6 campos configurados. Los errores 422 suelen ser por campos faltantes o mal nombrados.

4. Estadísticas Finales de la Parte 16

Interacciones con IA

* Total de mensajes del usuario documentados:  ~55
* Prompts significativos:  ~40
* Respuestas extensas de la IA:  ~45

Errores corregidos

* Duplicados masivos en S3:  1  (UPSERT)
* Desperdicio de IDs:  1  (UPDATE vs soft-delete)
* Archivos fantasma en S3:  1  (head_object)
* Auto-borrado de archivo nuevo:  1  (orden de operaciones)
* Complejidad innecesaria:  1  (simplificación)
* InvalidKey por caracteres especiales:  1  (urllib.parse.quote)
* Lazy loading en roles:  1  (nombreRol null)
* Filtrado cliente rompiendo paginación:  1  (mover a backend)
* Parámetro faltante en service:  1  (TypeError)
* CORS bloqueando Vercel:  1  (middleware)
* Trailing slash en Render:  1  (405)
* Objeto anidado en cambio de estado:  1  (422)
* AmbiguousForeignKeysError:  1  (onclause explícito)
* Serialización de lista como objeto:  1  (InstrumentedList)
* Campos faltantes en etapas:  1  (422)
* Total: 15 errores corregidos

Alucinaciones detectadas

* Soft-delete innecesario:  1  (IA insistió con soft-delete cuando UPDATE era mejor)
* Archivo fantasma no verificado:  1  (IA no consideró que el archivo podía faltar en S3)
* Campos faltantes en etapas:  1  (IA no verificó el esquema completo del backend)
* Total: 3 alucinaciones

Archivos afectados

* Backend :
  * src/api/routers/archivos.py (UPSERT simplificado)
  * src/api/routers/admin/usuarios.py (parámetro activo)
  * src/services/admin/usuario_service.py (filtro activo + onclause explícito)
  * src/models/escuelas.py (modelo EscuelaCampus, relación N a N)
  * src/services/admin/catalogo_service.py (funciones especializadas para escuelas)
  * src/api/routers/admin/catalogos.py (rama especial para escuelas, serialización de lista)
  * src/api/schemas/admin/catalogos.py (esquemas N a N para escuelas)
  * main.py (middleware CORS)
* Frontend :
  * src/services/adminService.js (fix objeto anidado)
  * src/pages/Usuarios.jsx (eliminar filtrado local)
  * src/components/UserForm.jsx (fix lazy loading roles)
  * src/components/CatalogoForm.jsx (multi-checkbox, select-dinamico, etapas completa)
  * src/pages/Catalogos.jsx (badges de campus en tabla)
* Total: 13+ archivos

Patrones arquitectónicos consolidados

1. UPSERT con UPDATE : Reutilizar IDs en lugar de soft-delete + INSERT
2. S3 sobrescribe automáticamente : No borrar antes de subir a la misma Key
3. Filtrado en backend, no en cliente : La BD hace el filtro, el navegador renderiza
4. CORS obligatorio en nube : Vercel → Render requiere middleware explícito
5. onclause explícito con múltiples FKs : Especificar columna de join cuando hay ambigüedad
6. Tabla intermedia N a N : Con PK compuesta, auditoría y ON DELETE CASCADE
7. Funciones especializadas sin romper CRUD genérico : Rama condicional en el router

5. Lecciones Aprendidas

5.1 Sobre subida de archivos a S3

1. S3 sobrescribe automáticamente : Subir a una Key existente reemplaza los bytes de forma atómica. No es necesario borrar antes.
2. UPSERT con UPDATE, no soft-delete : Reutilizar el mismo ID del registro existente ahorra IDs de secuencias SMALLSERIAL (que son finitos).
3. Verificar existencia con head_object : Antes de saltar una subida por checksum idéntico, verificar que el archivo realmente exista en S3. La BD puede mentir.
4. Codificar nombres de archivo : urllib.parse.quote(filename, safe='') para manejar espacios, tildes y paréntesis. Mantener nombre original en BD para UX.
5. Orden de operaciones en reemplazo : Subir primero, borrar después (solo si la ruta cambió). Nunca borrar antes de subir.

5.2 Sobre filtrado y paginación

1. La BD filtra, el navegador renderiza : El filtrado del lado del cliente rompe la paginación porque reduce resultados visibles sin ajustar el total.
2. Enviar filtros como parámetros de query : ?activo=true o ?activo=false al backend, que aplica el filtro en la consulta SQL antes de paginar.
3. Paginación precisa : Si hay 50 inactivos, el backend filtra esos 50 y devuelve la Página 1 con 10 inactivos. La paginación dice correctamente "1-10 de 50".

5.3 Sobre despliegue en la nube

1. CORS es obligatorio : Cuando frontend y backend están en dominios distintos, el middleware de CORS es obligatorio desde el inicio del proyecto.
2. Trailing slash importa en producción : FastAPI es indulgente en local, pero los proxies en la nube son estrictos. Las rutas deben coincidir exactamente.
3. Cada fix revela el siguiente bug : Al desplegar, CORS revela TypeError, TypeError revela AmbiguousForeignKeysError, etc. Iterar con paciencia.

5.4 Sobre SQLAlchemy y joins

1. onclause explícito con múltiples FKs : Cuando una tabla tiene varias FKs hacia la misma tabla, especificar siempre la columna de join.
2. selectinload interfiere con count() : Cuando hay eager loads, usar una subconsulta separada para el count sin selectinload.
3. Lazy loading en objetos nuevos : Los objetos recién creados no tienen relaciones cargadas. Si una función serializa objetos de ambas fuentes, manejar con fallback explícito.

5.5 Sobre migraciones de esquema

1. Migración en transacción : BEGIN / COMMIT garantiza atomicidad. Si algo falla, todo se revierte.
2. Orden lógico : Crear nueva estructura → migrar datos → eliminar estructura vieja.
3. Actualizar todos los lugares que acceden al atributo : Al cambiar cardinalidad (1:N → N:N), todos los serializers, templates y lógica de negocio deben actualizarse para manejar listas.

5.6 Sobre simplificación

1. El usuario tiene intuición de simplificación : Cuando el usuario sugiere que algo es innecesario, la IA debe evaluar seriamente la sugerencia en lugar de insistir con la solución compleja.
2. Complejidad innecesaria es un anti-patrón : Si S3 ya maneja el reemplazo y la BD ya hace UPSERT, no agregar lógica de borrado innecesaria.
3. Menos código, más robusto : La solución final (subir + UPSERT en BD) es más simple y más robusta que las versiones intermedias con lógica de borrado.

6. Conclusión

Esta decimosexta parte documenta una fase de  refactorización profunda y resolución de bugs en cadena , donde cada fix revelaba el siguiente problema. La IA demostró capacidad para diagnosticar y corregir, pero también cometió errores de sobre-ingeniería que el usuario corrigió con su intuición de simplificación.

Fortalezas demostradas por la IA

1. Diagnóstico de bugs sutiles : Identificación de que el orden de operaciones borraba el archivo nuevo, de que el filtrado local rompía paginación, y de que el AmbiguousForeignKeysError requería onclause explícito.
2. Migración segura de esquema : Transacción SQL completa para cambiar de 1:N a N:N sin perder datos, con migración de datos existentes y eliminación segura de la estructura vieja.
3. CRUD especializado sin romper genérico : Implementación de funciones especializadas para escuelas con rama condicional en el router, manteniendo el CRUD genérico intacto para los otros 25 catálogos.
4. Resolución de errores en cadena : CORS → TypeError → AmbiguousForeignKeysError → InstrumentedList → 422, cada uno diagnosticado y corregido sistemáticamente.

Debilidades detectadas

1. Sobre-ingeniería : La IA insistió con soft-delete y lógica de borrado en S3 cuando el usuario tenía razón en que no era necesario.
2. No verificar esquema completo : La configuración de etapas en el frontend no incluía todos los campos obligatorios del esquema backend, causando error 422.
3. Olvido de archivos dependientes : Al agregar parámetro activo en el router, no se actualizó automáticamente el servicio, causando TypeError.
4. No considerar archivos fantasma : La optimización del checksum no verificaba que el archivo realmente existiera en S3, causando el bug de "no llega a S3".

Estado del proyecto tras esta parte

* Endpoint /archivos con UPSERT simplificado (S3 sobrescribe, BD hace UPDATE)
* Codificación de nombres de archivo con urllib.parse.quote
* Filtro de usuarios activos/inactivos funcionando desde backend
* CORS configurado para Vercel → Render
* Trailing slash consistente en todas las rutas
* Fix de objeto anidado en cambiarEstadoUsuario
* JOIN con onclause explícito para evitar AmbiguousForeignKeysError
* Migración Escuelas-Campus de 1:N a N:N completada:
  * Tabla intermedia EscuelaCampus creada
  * Modelo SQLAlchemy actualizado
  * Funciones especializadas en servicio
  * Rama condicional en router
  * Multi-checkbox en frontend
  * Serialización correcta de lista
* Configuración completa de etapas en frontend (todos los campos obligatorios)
* Pendiente: Verificar que todos los catálogos tengan su configuración de campos completa

Cobertura de features

* Subida de archivos sin duplicados : UPSERT con UPDATE, S3 sobrescribe automáticamente
* Nombres de archivo con caracteres especiales : Codificación URL para S3
* Filtro de usuarios por estado : Desde backend, paginación precisa
* Relación N a N Escuelas-Campus : Migración completa, CRUD especializado, UI con checkboxes
* Despliegue en nube : CORS + trailing slash consistentes
* Formulario de etapas completo : Todos los campos obligatorios configurados
* Auditoría de configuraciones : Pendiente revisar que todos los catálogos tengan campos completos

Documento generado:  Diciembre 2026  Versión:  16.0 (Refactorización de Subida de Archivos, Filtros de Paginación y Migración N a N de Escuelas-Campus)
