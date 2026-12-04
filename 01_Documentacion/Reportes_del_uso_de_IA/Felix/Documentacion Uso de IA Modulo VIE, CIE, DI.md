# Documentación consolidada de desarrollo e integración del SGPI – Fondos VIE

> **Proyecto:** Sistema de Gestión de Propuestas de Investigación – Fondos VIE (SGPI)  
> **Curso:** Diseño de Software – Instituto Tecnológico de Costa Rica (TEC)  
> **Ámbito:** Gestora VIE, Miembros del Comité de Investigación y Extensión (CIE) y Dirección de Investigación (DI)  
> **Periodo documentado:** Octubre–noviembre de 2026

## 1. Introducción

Este documento busca reunir y organizar la información acerca el uso de la Inteligencia Artificial en el proyecto relacionado a la VIE.

La documentación abarca tanto el trabajo de interfaz como las actividades de backend, persistencia de datos, configuración del entorno, control de versiones y diagnóstico de errores. Se presenta como un registro técnico consolidado, con énfasis en las funcionalidades abordadas, las decisiones de implementación, los problemas identificados y el estado que quedó documentado.

Las herramientas de inteligencia artificial se utilizaron como apoyo en actividades de análisis, comprensión de código, diseño de alternativas, modificación de componentes, depuración, preparación de consultas y scripts, documentación y revisión técnica.

## 2. Alcance y objetivos

El trabajo documentado se concentró en tres áreas:

- **Gestora VIE:** recuperación y organización de pantallas, revisión de expedientes, validación, documentos, subsanaciones y reparación de servicios existentes.
- **Miembros CIE:** consulta de propuestas, revisión documental, evaluación mediante rúbrica, registro de resoluciones y persistencia de estados.
- **Dirección de Investigación:** consulta y revisión de dictámenes, documentos, información de evaluación y preparación de datos para pruebas.

El objetivo técnico fue avanzar en la integración de estas áreas sobre la estructura existente del SGPI, procurando mantener la separación de responsabilidades entre frontend, backend y base de datos.

## 3. Resumen ejecutivo

| Área | Trabajo consolidado | Estado documentado |
|---|---|---|
| Alcance y organización | Delimitación de módulos, pantallas y responsabilidades | Alcance centrado en VIE, CIE y DI |
| Gestora VIE | Recuperación de pantallas, navegación, revisión de expedientes, validación y subsanaciones | Se trabajaron reparaciones; persistieron verificaciones de permisos e integración |
| CIE | Pantallas, rúbrica, evaluación, resolución y servicios asociados | Se conectaron componentes y endpoints; recuperación posterior de evaluaciones requería validación |
| Dirección de Investigación | Revisión de dictámenes, documentos, datos de evaluación y servicios | Se prepararon ajustes; pruebas funcionales completas pendientes |
| Backend | Routers, servicios, modelos, schemas y autenticación | Se diagnosticaron y atendieron incompatibilidades |
| Base de datos | PostgreSQL, modelos SQLAlchemy, migraciones y datos de prueba | Se prepararon scripts y se detectaron diferencias de estructura |
| Entorno local | Python, dependencias, Docker, PostgreSQL y Uvicorn | Se documentó un entorno de ejecución local |
| Integración | Revisión de versiones, ramas y paquetes selectivos | Se priorizó integrar cambios por módulo y evitar sobrescrituras amplias |
| Interfaz | Jerarquía visual, navegación y consistencia entre pantallas | Se definieron criterios de presentación |

## 4. Desarrollo, integración y reparación por etapas

### 1. Análisis del alcance del proyecto y selección de módulos

#### Contexto

El proyecto SGPI-Fondos VIE incluía diferentes roles y funcionalidades. Para organizar el trabajo, se delimitó la atención a tres áreas:

- Gestora VIE.
- Miembros CIE.
- Dirección de Investigación.

#### Qué se hizo con IA

- Analizar el alcance funcional de los tres módulos.
- Organizar las pantallas y responsabilidades por rol.
- Identificar funcionalidades existentes y pendientes.
- Priorizar la integración del flujo entre Gestora VIE, CIE y Dirección de Investigación.
- Explicar el propósito de las funcionalidades y su relación con el proceso general.

#### Participación humana

El usuario definió cuáles módulos eran de su responsabilidad y cuáles debían quedar fuera del alcance inmediato. También estableció que la documentación y los cambios debían centrarse en VIE, CIE y DI.

#### Lección

Antes de modificar un sistema existente, es necesario delimitar qué módulos forman parte del trabajo y cuáles no. La IA puede ayudar a ordenar el alcance, pero las prioridades y decisiones de inclusión deben ser confirmadas por el equipo.

---

### 2. Gestora VIE - Recuperación y organización de pantallas

#### Contexto

Se trabajó en la recuperación, conexión y revisión de las pantallas del rol Gestora VIE. Las pantallas identificadas durante el proceso fueron:

- Inicio.
- Expedientes.
- Revisión VIE.
- Documentos.
- Validación Normativa.
- Subsanaciones.
- Configuración.
- Ayuda.

#### Qué se hizo con IA

Se utilizó IA para revisar y organizar las pantallas y su navegación. Entre las tareas descritas estuvieron:

- Recuperar la bandeja de expedientes.
- Revisar la pantalla de Revisión VIE.
- Recuperar la revisión documental.
- Revisar Validación Normativa.
- Revisar Subsanaciones.
- Reconectar accesos desde Inicio y el menú.
- Conservar las pantallas complementarias de Configuración y Ayuda.
- Considerar compatibilidad con los roles `PersonaGestoraVIE` y `GestoraVIE`.

También se revisaron los servicios y las rutas necesarias para que las pantallas pudieran comunicarse con el backend.

#### Problemas identificados

En una revisión posterior se reportaron:

- Error HTTP 403 al abrir el dashboard de Gestora VIE.
- Acciones que redirigían al inicio de sesión.
- Dudas sobre la persistencia de algunos datos.
- Funcionalidades que requerían verificar su conexión con los servicios reales.

#### Lección

Recuperar una pantalla visualmente no garantiza que el módulo esté integrado. Se deben comprobar también sus rutas, permisos, servicios, datos y persistencia.

---

### 3. Miembros CIE - Pantallas y flujo de evaluación

#### Contexto

El módulo CIE debía permitir que sus miembros consultaran propuestas y participaran en el proceso de evaluación.

#### Qué se hizo con IA

Se trabajó en la revisión y organización de:

- Pantallas del rol Miembro CIE.
- Consulta de propuestas.
- Visualización de documentos.
- Estructura de endpoints.
- Servicios de evaluación.
- Persistencia de información relacionada con las evaluaciones.
- Integración de la rúbrica.

También se analizó el flujo de estados de una evaluación, contemplando el paso de Borrador a Completada y su posterior resolución.

#### Problemas y pendientes identificados

- Completar y verificar el flujo de evaluación.
- Confirmar la carga de la rúbrica.
- Completar la integración del servicio de documentos.
- Comprobar la persistencia de las evaluaciones.
- Verificar que las propuestas aparecieran para el rol CIE.

En pruebas posteriores el usuario reportó que el módulo CIE no mostraba propuestas. No se confirmó en las conversaciones disponibles una resolución integral de este problema.

#### Lección

Un módulo de evaluación requiere más que una pantalla y un formulario: debe conectar correctamente propuestas, documentos, criterios, puntajes, estados y persistencia.

---

### 4. Dirección de Investigación - Revisión de dictámenes y documentos

#### Contexto

El módulo de Dirección de Investigación se enfocó en la consulta y revisión de dictámenes generados durante el proceso de evaluación.

#### Qué se hizo con IA

Se revisaron funcionalidades relacionadas con:

- Revisión de dictámenes.
- Consulta de documentos.
- Notificaciones.
- Configuración.
- Información de evaluación.
- Seguimiento de decisiones.

También se identificaron tareas adicionales que requerían atención, como el filtrado de dictámenes, el registro de decisiones propias de DI, la gestión de adjuntos y la generación de oficios.

#### Problemas identificados

En pruebas posteriores se reportó que DI no mostraba correctamente los roles o documentos esperados.

Se consideró necesario verificar las asignaciones, permisos, consultas, datos disponibles y conexión entre los servicios y el frontend.

#### Lección

La revisión de dictámenes depende de información generada en etapas anteriores. Si la evaluación o sus documentos no se guardan o consultan correctamente, el módulo de Dirección de Investigación tampoco puede presentar un expediente completo.

---

### 5. Corrección de la rúbrica VIE en Revisión de dictamen

#### Contexto

Se reportó que la pantalla **Revisión de dictamen** no mostraba la puntuación de la rúbrica VIE.

El problema afectaba la información que Dirección de Investigación necesitaba consultar para revisar el dictamen.

#### Diagnóstico realizado con IA

En la revisión previa se identificó que el servicio:

`direccion_investigacion_service.py`

En particular, la función:

`obtener_dictamen()`

devolvía el campo `criterios` como una lista vacía (`criterios: []`).

Por esa razón, el frontend no recibía los criterios ni sus puntuaciones.

#### Qué se hizo con IA

Se preparó una corrección que contemplaba:

1. Recuperar los detalles de evaluación desde `DetalleEvaluacion`.
2. Consultar los criterios correspondientes mediante `CriteriosEvaluacion`.
3. Devolver los criterios con sus puntajes y pesos.
4. Calcular o presentar el promedio correspondiente.
5. Ajustar el componente frontend `RevisionDictamen.jsx`.

Se preparó el paquete:

`DI_RevisionDictamen_Rubrica_Corregido.zip`

Este incluía los archivos de backend y frontend relacionados con la corrección.

#### Validación y limitaciones

Se reportó que la sintaxis y la preparación del paquete habían sido verificadas. Quedó pendiente comprobar el comportamiento integrado con PostgreSQL y el frontend en ejecución.

#### Lección

Cuando una pantalla muestra información incompleta, el problema no necesariamente está en el componente visual. Es necesario seguir el recorrido de los datos desde la consulta de base de datos, pasando por el servicio y el esquema de respuesta, hasta llegar al frontend.

---

### 6. Análisis de la arquitectura backend

#### Contexto

Durante el trabajo fue necesario comprender cómo estaba organizado el backend para poder modificar funcionalidades sin afectar otras partes del sistema.

#### Qué se hizo con IA

Se explicó la separación de responsabilidades entre los principales componentes:

**Routers**
- Reciben las solicitudes HTTP.
- Definen los endpoints.
- Conectan las solicitudes con los servicios.

**Schemas**
- Definen la estructura de los datos de entrada y salida.
- Validan la información recibida y devuelta.

**Services**
- Contienen la lógica de negocio.
- Ejecutan operaciones relacionadas con expedientes, evaluaciones, documentos y otros procesos.

**Models**
- Representan las entidades de la base de datos.
- Definen las relaciones y los campos persistidos.

**`main.py`**
- Configura la aplicación.
- Registra las rutas del sistema.

**`database.py`**
- Participa en la configuración de la conexión con PostgreSQL.

Se explicó el flujo general de una solicitud:

1. El frontend llama a un endpoint.
2. El router recibe la solicitud.
3. Se validan los datos.
4. El servicio ejecuta la lógica.
5. Se consulta o modifica la base de datos.
6. El resultado se devuelve al frontend.

También se explicaron códigos HTTP relevantes:

- `400`: solicitud incorrecta.
- `403`: acceso denegado.
- `404`: recurso no encontrado.
- `409`: conflicto con el estado o los datos existentes.

#### Lección

Comprender la arquitectura existente facilita hacer cambios localizados y reduce el riesgo de duplicar lógica o modificar componentes que no corresponden.

---

### 7. Configuración del entorno Python y dependencias

#### Contexto

Durante la configuración del backend se presentaron dificultades relacionadas con la versión de Python y la instalación de dependencias.

Se reportaron problemas al trabajar inicialmente con Python 3.14, particularmente con dependencias que requerían componentes compilados.

#### Qué se hizo con IA

Se revisó el problema y se decidió trabajar con Python **3.12.10**.

Entre las versiones de dependencias reportadas se encontraban:

| Dependencia | Versión |
|:---|:---|
| FastAPI | 0.115.6 |
| Uvicorn | 0.34.0 |
| SQLAlchemy | 2.0.36 |
| Psycopg | 3.2.10 |
| Pydantic | 2.10.4 |
| Alembic | 1.14.1 |

Se utilizó el siguiente comando para ejecutar el backend:

```bash
uvicorn src.main:app --reload --host 127.0.0.1 --port 8000
```

También se analizó el error:

```text
ImportError: no pq wrapper available
```

El problema estaba relacionado con la disponibilidad de una implementación de Psycopg y su conexión con PostgreSQL. Se consideró la instalación de la variante binaria de Psycopg.

#### Lección

La versión del intérprete y las dependencias deben ser compatibles entre sí. Antes de depurar errores de la aplicación, conviene confirmar que el entorno de ejecución está correctamente instalado.

---

### 8. PostgreSQL, Docker y preparación de datos

#### Contexto

Se preparó un entorno local para ejecutar el backend y realizar pruebas con PostgreSQL.

#### Configuración reportada

- Contenedor PostgreSQL: `sgpi_postgres`.
- Base de datos: `sgpi_db`.
- Puerto PostgreSQL: `5432`.
- Servicio de pgAdmin: `pgadmin`.
- Puerto de pgAdmin: `5050`.

Se trabajó con Docker Compose para levantar los servicios.

El comando utilizado fue:

```bash
docker compose up -d
```

También se advirtió que no debía ejecutarse `docker compose down -v` si se deseaba conservar los datos persistidos en los volúmenes.

#### Preparación de datos de prueba

Se preparó un script llamado:

`06_seed_roles_documentos_CIE_DI_Gestora.sql`

Su propósito era incorporar datos de prueba para:

- Gestora VIE.
- Miembro CIE.
- Dirección de Investigación.

También se preparó el paquete:

`SGPI_Datos_Prueba_CIE_DI_Gestora.zip`

La carga dependía de que ciertos documentos PDF estuvieran disponibles en `backend/storage`.

#### Error encontrado

Al ejecutar el script se reportó un conflicto de clave primaria duplicada en la tabla de usuarios (`usuarios_pkey`), porque el identificador que intentaba insertar ya existía.

Se identificó la necesidad de adaptar el seed a los datos existentes o hacerlo idempotente, para evitar que una segunda ejecución provocara duplicados.

#### Lección

Los datos de prueba deben prepararse considerando que la base de datos puede contener registros previos. Los scripts de carga deben ser repetibles o verificar la existencia de los registros antes de insertarlos.

---

### 9. Integración de versiones y control de cambios con Git

#### Contexto

Durante el desarrollo se utilizaron distintas copias y paquetes del proyecto. Algunas versiones tenían pantallas más completas, mientras que otras conservaban mejor la estructura de servicios, schemas, routers y scripts.

La integración de cambios requería evitar que una versión sobrescribiera funcionalidades válidas de otra.

#### Qué se hizo con IA

Se utilizó IA para:

- Comparar la organización de las versiones.
- Identificar qué componentes debían conservarse.
- Preparar instrucciones de integración.
- Organizar cambios en paquetes ZIP.
- Revisar el uso de ramas de Git.
- Evitar reemplazos completos cuando solo se necesitaban archivos específicos.

Se mencionó el repositorio:

`https://github.com/Geken02/SGPI-Fondos-VIE`

Y la rama:

`VIE-REPARADO`

También se trabajó con una rama de trabajo denominada `VIE`.

Se indicó que los cambios destinados a `main` debían limitarse a Gestora VIE, CIE y Dirección de Investigación.

Se recomendó evitar operaciones destructivas como:

```bash
git push --force
```

#### Lección

En proyectos con varias versiones, la integración debe hacerse de forma selectiva. Es importante identificar qué archivos cambiaron, qué funcionalidades dependen de ellos y cuál es la rama de destino antes de reemplazar componentes.

---

### 10. Revisión de interfaz y experiencia de usuario

#### Contexto

Además de la implementación técnica, se revisó la presentación de las pantallas para mantener una experiencia consistente.

#### Criterios definidos

- Apariencia profesional.
- Utilizar como máximo dos o tres colores principales.
- Colocar la línea de tiempo por encima de las cuatro secciones de documentos.
- Reducir la cantidad de columnas en las tablas o secciones de documentos.
- Evitar interfaces excesivamente saturadas.
- Mantener navegación clara entre las funcionalidades de cada rol.

#### Qué se hizo con IA

Se utilizó IA para analizar la distribución de los componentes y proponer ajustes visuales y de organización.

También se revisó la consistencia entre las pantallas de los diferentes roles.

#### Lección

La calidad de una interfaz no depende únicamente de que sus componentes funcionen. La jerarquía visual, la cantidad de información mostrada y la consistencia entre pantallas también afectan la facilidad de uso.

---

### 11. Análisis del Backend Después de las Integraciones

#### Contexto

Después de integrar diferentes funcionalidades al repositorio, se
detectaron errores que impedían utilizar correctamente determinadas
partes del sistema.

El objetivo técnico fue identificar las inconsistencias entre los
módulos existentes y determinar qué componentes del backend necesitaban
reparación.

#### Trabajo técnico realizado

Se analizó la estructura del backend y se revisaron archivos
relacionados con:

-   Routers de FastAPI.
-   Servicios de negocio.
-   Modelos SQLAlchemy.
-   Esquemas Pydantic.
-   Relaciones entre entidades.
-   Configuración de base de datos.
-   Módulos de autenticación y autorización.

Se identificaron archivos que requerían modificaciones, entre ellos:

-   `revision_gestora.py`
-   `presupuesto.py`
-   `subsanaciones.py`
-   `models/__init__.py`
-   `miembro_cie.py`

También se identificaron necesidades de reparación en los módulos de
expedientes, validación, documentos, Gestora VIE y CIE.

#### Resultado técnico

Se estableció una base de reparación que contemplaba los diferentes
niveles de la arquitectura backend, evitando limitar las correcciones
únicamente a los endpoints.

------------------------------------------------------------------------

### 12. Reparación de Servicios y Routers de Gestora VIE

#### Contexto

El módulo de Gestora VIE presentaba inconsistencias en algunas
operaciones relacionadas con expedientes, revisión de propuestas,
presupuesto y subsanaciones.

#### Trabajo técnico realizado

Se trabajó en la revisión y modificación de los componentes responsables
de estas operaciones.

**1. Router de revisión de Gestora VIE** - Revisión de las operaciones
de revisión de propuestas. - Corrección de referencias entre servicios y
modelos. - Ajustes en las respuestas de los endpoints.

**2. Presupuesto (`presupuesto.py`)** - Revisión de las operaciones
relacionadas con el presupuesto. - Corrección de inconsistencias en el
acceso a los datos. - Adaptación de las operaciones a la estructura de
los modelos existentes.

**3. Subsanaciones (`subsanaciones.py`)** - Revisión de las operaciones
de subsanación. - Ajustes en los estados utilizados. - Modificaciones
relacionadas con la persistencia de los cambios.

**4. Modelos y relaciones** - Revisión de las importaciones centrales en
`models/__init__.py`. - Corrección de referencias necesarias para que
los modelos estuvieran disponibles en los módulos correspondientes.

#### Resultado técnico

Se realizaron modificaciones sobre diferentes componentes del backend de
Gestora VIE, incluyendo servicios, routers y modelos.

------------------------------------------------------------------------

### 13. Corrección de Modelos y Relaciones SQLAlchemy

#### Contexto

Durante la ejecución de los endpoints se encontraron incompatibilidades
entre los atributos utilizados por los servicios y los atributos
realmente definidos en los modelos.

Estas diferencias ocasionaban excepciones al intentar recuperar
información de los usuarios y otros registros relacionados.

#### Trabajo técnico realizado

Se compararon las referencias utilizadas por el código con los atributos
definidos en los modelos SQLAlchemy.

Se revisaron especialmente:

-   Identificadores de entidades.
-   Relaciones entre usuarios y propuestas.
-   Referencias a estados.
-   Atributos utilizados por los servicios.
-   Importaciones de modelos.

También se trabajó sobre el archivo `models/__init__.py` para incorporar
correctamente las referencias a los modelos utilizados por los
diferentes módulos.

#### Resultado técnico

Se identificaron y corrigieron referencias incompatibles en los
componentes intervenidos.

------------------------------------------------------------------------

### 14. Corrección de Autenticación y Perfil de Usuario

#### Contexto

Durante las pruebas del backend se comprobó que el inicio de sesión
podía realizarse correctamente, pero determinadas operaciones
posteriores fallaban.

En los registros de ejecución aparecían respuestas exitosas para:

``` text
POST /api/auth/login 200
GET /api/auth/perfil 200
```

Sin embargo, otras solicitudes producían errores internos.

#### Error detectado

``` text
AttributeError:
'Usuario' object has no attribute 'getUsuarioId'.

Did you mean: 'usuarioId'?
```

El error se producía porque el código intentaba acceder a un método
llamado `getUsuarioId()` que no existía en el modelo `Usuario`.

El modelo utilizaba directamente el atributo:

``` python
usuario.usuarioId
```

#### Trabajo técnico realizado

-   Análisis de la excepción generada por Python.
-   Identificación de la diferencia entre el método esperado y el
    atributo existente.
-   Revisión de las referencias al identificador del usuario.
-   Identificación de la necesidad de utilizar los atributos reales del
    modelo SQLAlchemy.

#### Resultado técnico

Se identificó la causa concreta de la incompatibilidad. El problema
debía corregirse en los componentes que utilizaran la referencia
incorrecta, sin modificar innecesariamente el modelo de usuario.

------------------------------------------------------------------------

### 15. Diagnóstico del Error 500 en Notificaciones

#### Contexto

Después de iniciar sesión, el frontend solicitaba el conteo de
notificaciones pendientes. La solicitud generaba un error interno:

``` text
GET /notificaciones/conteo 500 Internal Server Error
```

La excepción se originaba en:

``` text
src/api/routers/notificaciones.py
```

En particular, en la operación:

``` python
conteo_no_leidas
```

#### Trabajo técnico realizado

Se analizó el traceback de FastAPI para:

1.  Identificar el método que generaba la excepción.
2.  Localizar el acceso incorrecto al identificador del usuario.
3.  Comparar el código con la estructura del modelo `Usuario`.
4.  Determinar la referencia correcta al atributo `usuarioId`.

También se identificó una advertencia relacionada con la ausencia del
catálogo:

``` text
AUTH.LOGIN_EXITOSO
```

en el script:

``` text
03_insertar_catalogos_logs.sql
```

#### Resultado técnico

Se localizaron dos problemas diferentes:

-   Una incompatibilidad entre el atributo utilizado por el router y el
    modelo de usuario.
-   Una entrada faltante en el catálogo de eventos de auditoría.

------------------------------------------------------------------------

### 16. Correcciones de Subsanaciones y Estados

#### Contexto

Durante la reparación del backend se identificaron necesidades de
modificación en la gestión de subsanaciones y sus estados.

Estas operaciones requerían consistencia entre los modelos SQLAlchemy,
los servicios y los valores almacenados en PostgreSQL.

#### Trabajo técnico realizado

Se trabajó sobre:

``` text
src/api/routers/subsanaciones.py
```

También se preparó una migración específica:

``` text
08_agregar_estado_subsanacion_completada.sql
```

Las actividades técnicas incluyeron:

-   Incorporación del estado de subsanación completada.
-   Adaptación de las referencias utilizadas por los componentes del
    backend.
-   Actualización de la estructura de datos mediante SQL.
-   Revisión de las operaciones que consultaban y modificaban el estado
    de las subsanaciones.

#### Resultado técnico

Se generó una migración para incorporar el estado requerido y se
realizaron ajustes en los componentes relacionados.

------------------------------------------------------------------------

### 17. Migraciones y Correcciones de PostgreSQL

#### Contexto

Algunas funcionalidades dependían de columnas, estados y estructuras que
no estaban disponibles o no coincidían con las referencias utilizadas
por el backend.

Para corregir estas inconsistencias se elaboraron y revisaron scripts
SQL.

#### Trabajo técnico realizado

Se trabajó con los siguientes scripts:

  ------------------------------------------------------------------------------------
  Archivo                                          Objetivo técnico
  ------------------------------------------------ -----------------------------------
  `07_migracion_direccion_investigacion.sql`       Incorporación de modificaciones
                                                   relacionadas con DI

  `08_agregar_estado_subsanacion_completada.sql`   Incorporación del estado de
                                                   subsanación completada

  `09_revision_gestora_vie.sql`                    Modificaciones relacionadas con
                                                   revisión de Gestora VIE
  ------------------------------------------------------------------------------------

También se utilizaron consultas SQL para inspeccionar la estructura de
las tablas y verificar columnas existentes.

Se trabajó con PostgreSQL mediante el contenedor Docker correspondiente
al proyecto:

``` text
sgpi_postgres
```

Y sobre la base de datos:

``` text
sgpi_db
```

#### Resultado técnico

Se prepararon scripts de migración y se realizaron comprobaciones
directas sobre la estructura de la base de datos.

------------------------------------------------------------------------

### 18. Implementación Técnica del Módulo CIE

#### Contexto

Se necesitaba implementar las funcionalidades correspondientes al Comité
de Investigación y Extensión, incluyendo las operaciones de evaluación
de propuestas y registro de resoluciones.

El módulo debía utilizar los expedientes existentes en el sistema y
mantener la información de evaluación asociada a cada propuesta.

#### Trabajo técnico realizado

Se trabajó en los componentes backend relacionados con CIE,
especialmente:

-   `miembro_cie.py`
-   Servicios de evaluación.
-   Operaciones de persistencia.
-   Consultas de expedientes.
-   Registro de evaluaciones.
-   Registro de resoluciones.

Se implementaron las operaciones necesarias para que el frontend pudiera
comunicarse con el backend.

Entre los endpoints utilizados durante la implementación se encuentran:

``` http
PUT /miembro-cie/expedientes/{codigo}/evaluacion
```

Para guardar o actualizar la evaluación.

``` http
POST /miembro-cie/expedientes/{codigo}/resolucion
```

Para registrar la resolución correspondiente.

#### Resultado técnico

Se desarrollaron los componentes necesarios para conectar la evaluación
de CIE con las operaciones de resolución.

------------------------------------------------------------------------

### 19. Integración del Frontend de CIE

#### Contexto

Una vez trabajados los servicios y endpoints del módulo CIE, se
realizaron modificaciones en React para conectar las operaciones con la
interfaz.

#### Trabajo técnico realizado

Se trabajó sobre los siguientes archivos:

**1. `RubricaVie.jsx`**

Se incorporó la comunicación con el endpoint de evaluación:

``` javascript
PUT /miembro-cie/expedientes/:codigo/evaluacion
```

El componente permite enviar los datos de evaluación y continuar hacia
la pantalla de resolución.

**2. `ResolucionCie.jsx`**

Se implementó la interacción con el endpoint:

``` javascript
POST /miembro-cie/expedientes/:codigo/resolucion
```

Este componente se relaciona con el registro de la resolución del
expediente.

**3. `cieService.js`**

Se centralizaron las operaciones de comunicación con el backend
correspondientes al módulo CIE.

**4. `App.jsx`**

Se incorporaron las rutas necesarias para acceder a las pantallas del
módulo.

#### Resultado técnico

Se conectaron los componentes de evaluación y resolución con los
servicios del backend.

------------------------------------------------------------------------

### 20. Integración Técnica del Módulo DI

#### Contexto

Se necesitaba incorporar las funcionalidades de Dirección de
Investigación sin afectar las operaciones existentes de Gestora VIE y
CIE.

La integración requería que DI pudiera trabajar con propuestas y
expedientes existentes en el sistema.

#### Trabajo técnico realizado

Se trabajó en la incorporación de modificaciones específicas para DI,
incluyendo:

-   Componentes de backend.
-   Modelos y referencias de base de datos.
-   Operaciones relacionadas con expedientes.
-   Integración con los datos existentes de las propuestas.
-   Migraciones SQL.
-   Preparación de información para pruebas.

Se identificó y utilizó el archivo:

``` text
07_migracion_direccion_investigacion.sql
```

También se revisó la estructura de los módulos para evitar que las
importaciones de funcionalidades nuevas interfirieran con las
funcionalidades existentes.

#### Resultado técnico

Se trabajó en la incorporación de la estructura técnica necesaria para
DI y en su compatibilidad con los componentes existentes.

La integración completa de las operaciones de DI quedó sujeta a pruebas
específicas del módulo.

------------------------------------------------------------------------

### 21. Corrección de Errores en la Validación de Expedientes

#### Contexto

Durante las pruebas de validación de propuestas se encontró un error
interno al consultar la información de un expediente.

La solicitud problemática fue:

``` http
GET /vie/expedientes/FVIE-2027-003/validacion
```

El backend respondía:

``` text
500 Internal Server Error
```

#### Diagnóstico técnico

El traceback identificó el siguiente archivo:

``` text
src/services/vie/validacion_service.py
```

Las funciones involucradas eran:

``` python
obtener_validacion()
construir_grupos_revisados()
construir_grupos()
_declaracion_etica()
```

El problema se originaba durante la consulta de información relacionada
con las declaraciones de la propuesta.

La excepción de PostgreSQL indicaba:

``` text
psycopg.errors.UndefinedColumn:
column propuestadeclaraciones.tienefinancimientoprevio does not exist
```

PostgreSQL proporcionaba una sugerencia indicando que la columna
existente era:

``` text
tienefinanciamientoprevio
```

Se trataba de una diferencia en el nombre de la columna utilizada por el
código.

#### Trabajo técnico realizado

-   Análisis del traceback completo.
-   Identificación de la función responsable.
-   Localización de la consulta que utilizaba la columna incorrecta.
-   Comparación entre el nombre utilizado en el backend y el nombre real
    de PostgreSQL.
-   Identificación de la inconsistencia en el identificador.

#### Resultado técnico

Se identificó la causa concreta del error 500. La corrección debía
mantener el mismo nombre de columna en la consulta, el modelo SQLAlchemy
y la estructura de PostgreSQL.

------------------------------------------------------------------------

### 22. Preparación de Datos de Prueba para DI

#### Contexto

Para probar las funcionalidades relacionadas con DI y su interacción con
los expedientes existentes, se necesitaban registros de prueba que
representaran propuestas que ya hubieran pasado por las etapas
anteriores del sistema.

#### Trabajo técnico realizado

Se trabajó en la preparación de un nuevo script SQL identificado como:

``` text
11
```

El objetivo era crear información de prueba para las operaciones
relacionadas con DI y CIE.

También se estableció como referencia documental el nombre:

``` text
DI-Ayuda a los patos
```

La preparación contemplaba utilizar una propuesta existente en la base
de datos y asociarla con la información necesaria para las pruebas del
módulo.

#### Resultado técnico

Se definió la preparación de datos de prueba mediante SQL, con el
objetivo de verificar las operaciones de DI sobre expedientes
previamente registrados.

------------------------------------------------------------------------

### 23. Diagnóstico de Persistencia y Recuperación de Evaluaciones CIE

#### Contexto

Durante las pruebas del módulo CIE se identificó un comportamiento
particular:

La pantalla de resolución abría correctamente después de realizar la
evaluación, pero, al salir de ella, ya no era posible volver a ingresar
al expediente.

Esto evidenció una diferencia entre el funcionamiento inicial de la
navegación y la recuperación posterior del estado almacenado.

#### Trabajo técnico realizado

Se analizaron los componentes involucrados:

``` text
RubricaVie.jsx
ResolucionCie.jsx
cieService.js
```

También se identificaron las siguientes condiciones técnicas:

-   `RubricaVie.jsx` enviaba la evaluación al backend.
-   `ResolucionCie.jsx` utilizaba el endpoint de registro de resolución.
-   La navegación dependía del estado de la evaluación.
-   La pantalla de resolución verificaba que la evaluación estuviera
    marcada como `Completada`.
-   Existía una condición relacionada con `expediente.resuelta` que
    podía impedir el acceso posterior.

Se identificó la necesidad de revisar la recuperación de evaluaciones
almacenadas en:

``` text
miembro_cie_service.py
```

#### Resultado técnico

Se localizó un posible problema en la recuperación del estado de las
evaluaciones y en las condiciones de acceso a los expedientes.

La corrección definitiva requería validar que el backend devolviera
correctamente el estado persistido y que el frontend no bloqueara
expedientes que debían seguir siendo consultables.

------------------------------------------------------------------------


## 5. Criterios transversales de implementación

### 5.1 Organización de la arquitectura

Durante el trabajo se revisó la separación de responsabilidades de los componentes del backend:

- **Routers:** reciben solicitudes HTTP, exponen endpoints y coordinan el acceso a los servicios.
- **Schemas:** definen y validan la estructura de los datos de entrada y salida.
- **Services:** concentran la lógica de negocio asociada con expedientes, evaluaciones, documentos y procesos.
- **Models:** representan las entidades persistidas y sus relaciones mediante SQLAlchemy.
- **`main.py`:** configura la aplicación y registra las rutas.
- **`database.py`:** participa en la configuración de la conexión con PostgreSQL.

El análisis de esta estructura permitió ubicar los cambios en la capa correspondiente y revisar las dependencias entre frontend, endpoints, servicios y modelos.

### 5.2 Frontend y experiencia de usuario

El trabajo de interfaz se concentró en componentes React y en la navegación propia de cada rol. Los criterios visuales establecidos fueron:

- Mantener una apariencia profesional y consistente.
- Limitar la paleta a dos o tres colores principales.
- Ubicar la línea de tiempo por encima de las cuatro secciones de documentos cuando correspondiera.
- Reducir columnas y evitar tablas o secciones excesivamente saturadas.
- Mantener una navegación clara entre las funcionalidades de cada rol.

Se revisaron pantallas y componentes de Gestora VIE, CIE y DI, prestando atención a que la presentación de los datos correspondiera con la información entregada por los servicios.

### 5.3 Integración frontend–backend

La integración requirió revisar las rutas de acceso, los servicios de comunicación y la estructura de las respuestas. En CIE se trabajó, entre otros, con los siguientes endpoints:

```http
PUT /miembro-cie/expedientes/{codigo}/evaluacion
POST /miembro-cie/expedientes/{codigo}/resolucion
```

En Gestora VIE y DI también se revisaron servicios y operaciones de consulta y actualización de expedientes, revisión, validación y dictámenes. La existencia de un endpoint o componente no se tomó como prueba suficiente de que el flujo completo estuviera operativo: también era necesario comprobar permisos, datos, persistencia y recuperación del estado.

### 5.4 Base de datos y persistencia

Se revisaron modelos SQLAlchemy y estructuras PostgreSQL para identificar diferencias entre atributos, relaciones, columnas y estados. Se prepararon scripts SQL para migraciones y datos de prueba. Entre los aspectos considerados estuvieron:

- Correspondencia entre nombres de columnas y atributos del modelo.
- Existencia de estados requeridos por los flujos de trabajo.
- Relaciones entre usuarios, expedientes, evaluaciones y documentos.
- Persistencia y recuperación de evaluaciones y resoluciones.
- Repetibilidad de los scripts de carga de datos.

### 5.5 Configuración del entorno

La configuración reportada incluyó:

| Componente | Configuración documentada |
|---|---|
| Python | 3.12.10 |
| FastAPI | 0.115.6 |
| Uvicorn | 0.34.0 |
| SQLAlchemy | 2.0.36 |
| Psycopg | 3.2.10 |
| Pydantic | 2.10.4 |
| Alembic | 1.14.1 |
| Contenedor PostgreSQL | `sgpi_postgres` |
| Base de datos | `sgpi_db` |
| Puerto PostgreSQL | `5432` |
| pgAdmin | Puerto `5050` |

Comando de ejecución del backend:

```bash
uvicorn src.main:app --reload --host 127.0.0.1 --port 8000
```

Para levantar los servicios de Docker Compose se documentó:

```bash
docker compose up -d
```

También se identificó que debía evitarse `docker compose down -v` cuando se necesitara conservar la información almacenada en los volúmenes.

### 5.6 Control de versiones e integración selectiva

Se trabajó con distintas versiones y paquetes del proyecto, por lo que fue necesario identificar qué archivos debían conservarse y cuáles debían integrarse. Se documentaron el repositorio `Geken02/SGPI-Fondos-VIE`, la rama `VIE-REPARADO` y una rama de trabajo denominada `VIE`.

La estrategia planteada fue integrar de forma selectiva los cambios correspondientes a Gestora VIE, CIE y DI, evitando reemplazar directorios completos cuando solo se requerían archivos concretos. También se señaló la conveniencia de evitar operaciones destructivas como `git push --force`.

## 6. Errores y situaciones técnicas identificadas

Los informes registran los siguientes problemas y diagnósticos:

1. **Acceso a Gestora VIE:** respuesta HTTP 403 al abrir el dashboard y acciones que redirigían al inicio de sesión.
2. **Disponibilidad de propuestas CIE:** el módulo no mostraba propuestas en una de las rondas de pruebas.
3. **Información de DI:** no se mostraban los roles o documentos esperados, por lo que se requería revisar asignaciones, permisos, consultas y datos.
4. **Rúbrica VIE en Revisión de dictamen:** el servicio devolvía `criterios: []`, por lo que el frontend no recibía criterios ni puntuaciones.
5. **Atributo de usuario:** se detectó una referencia a `getUsuarioId()` que no existía en el modelo `Usuario`, cuyo atributo disponible era `usuarioId`.
6. **Conteo de notificaciones:** se reportó un error 500 en `GET /notificaciones/conteo`.
7. **Catálogo de auditoría:** se identificó la ausencia de `AUTH.LOGIN_EXITOSO` en `03_insertar_catalogos_logs.sql`.
8. **Subsanaciones:** se requirió incorporar el estado de subsanación completada y alinear las referencias utilizadas por los componentes.
9. **Estructura SQL:** se identificaron diferencias entre las columnas reales de PostgreSQL y las referencias usadas por el backend.
10. **Validación de expedientes:** se detectó una referencia a `tienefinancimientoprevio` frente al nombre existente `tienefinanciamientoprevio`.
11. **Persistencia CIE:** se observó que, tras completar una evaluación y abrir la resolución, el acceso posterior al expediente podía quedar bloqueado.
12. **Datos de prueba:** se produjo un conflicto de clave primaria duplicada al insertar usuarios ya existentes.

Estos puntos representan problemas reportados o diagnosticados en los documentos fuente. No todos cuentan con evidencia de una corrección definitiva validada en el sistema integrado.

## 7. Archivos, componentes y scripts mencionados

### Backend

- `src/api/routers/revision_gestora.py`
- `src/api/routers/presupuesto.py`
- `src/api/routers/subsanaciones.py`
- `src/api/routers/miembro_cie.py`
- `src/services/vie/validacion_service.py`
- `direccion_investigacion_service.py`
- `miembro_cie_service.py`
- `src/models/__init__.py`

### Frontend

- `RubricaVie.jsx`
- `ResolucionCie.jsx`
- `cieService.js`
- `RevisionDictamen.jsx`
- `App.jsx`

### Base de datos y datos de prueba

- `03_insertar_catalogos_logs.sql`
- `06_seed_roles_documentos_CIE_DI_Gestora.sql`
- `07_migracion_direccion_investigacion.sql`
- `08_agregar_estado_subsanacion_completada.sql`
- `09_revision_gestora_vie.sql`
- Script de pruebas identificado como `11`.

### Paquetes mencionados

- `DI_RevisionDictamen_Rubrica_Corregido.zip`
- `SGPI_Datos_Prueba_CIE_DI_Gestora.zip`

La mención de un archivo o paquete indica que fue identificado o preparado durante el trabajo documentado; no constituye por sí sola una confirmación de que su contenido se encuentre incorporado en la rama final.

## 8. Tecnologías y herramientas

| Tecnología / herramienta | Uso documentado |
|---|---|
| React | Componentes de interfaz y navegación por rol |
| JavaScript / JSX | Lógica de componentes y comunicación con servicios |
| Python | Implementación y ejecución del backend |
| FastAPI | Routers y endpoints HTTP |
| SQLAlchemy | Modelos, atributos y relaciones de persistencia |
| PostgreSQL | Almacenamiento y consultas de datos |
| Psycopg | Conectividad entre Python y PostgreSQL |
| Alembic | Herramientas de migración |
| SQL | Inspección de estructuras, migraciones y datos de prueba |
| Docker / Docker Compose | Ejecución de servicios locales |
| Uvicorn | Servidor de desarrollo ASGI |
| Git / GitHub | Control de versiones e integración de cambios |

## 9. Uso de herramientas de inteligencia artificial

La IA se empleó como herramienta de apoyo en distintas actividades del ciclo de desarrollo:

### 9.1 Análisis y comprensión del sistema

- Explicación de la estructura del proyecto y de las responsabilidades de sus componentes.
- Revisión de relaciones entre pantallas, servicios, routers, modelos y base de datos.
- Organización del alcance por rol y funcionalidad.
- Identificación de archivos relacionados con errores o cambios solicitados.

### 9.2 Desarrollo y modificación de componentes

- Apoyo en la revisión y modificación de componentes React.
- Preparación y ajuste de endpoints, servicios y validaciones.
- Revisión de la comunicación entre frontend y backend.
- Organización de cambios en paquetes de archivos para su integración.

### 9.3 Diagnóstico y depuración

- Interpretación de trazas de ejecución y respuestas HTTP.
- Localización de referencias a atributos o columnas inexistentes.
- Comparación entre modelos SQLAlchemy y estructuras PostgreSQL.
- Análisis de problemas de autenticación, permisos, estados y persistencia.

### 9.4 Base de datos y configuración

- Preparación y revisión de consultas SQL, migraciones y datos de prueba.
- Análisis de errores de conexión y compatibilidad de dependencias.
- Orientación para configurar Python, Docker, PostgreSQL y Uvicorn.

### 9.5 Interfaz, documentación y aprendizaje técnico

- Revisión de jerarquía visual, navegación y consistencia de las pantallas.
- Preparación de documentación técnica e instrucciones de integración.
- Explicación de conceptos y errores para facilitar la revisión de los cambios.

La IA funcionó como apoyo para analizar alternativas y acelerar tareas técnicas. Las propuestas debían contrastarse con la estructura real del proyecto y con los resultados de ejecución; por esa razón, el documento diferencia las modificaciones preparadas de las verificaciones funcionales efectivamente reportadas.

## 10. Validación y estado del trabajo

### 10.1 Gestora VIE

Se documentaron trabajos sobre la recuperación y organización de pantallas, revisión de expedientes, validación normativa, documentos, presupuesto y subsanaciones. También se abordaron reparaciones de routers y servicios, así como migraciones relacionadas con el módulo.

Quedaron reportados problemas de permisos y de acceso al dashboard, además de verificaciones pendientes sobre la persistencia y la integración de determinadas operaciones.

### 10.2 Miembros CIE

Se trabajó en la consulta de expedientes, evaluación mediante rúbrica, registro de resoluciones y comunicación con los servicios del backend. Se identificaron los componentes frontend `RubricaVie.jsx`, `ResolucionCie.jsx` y `cieService.js`, junto con los endpoints de evaluación y resolución.

Se documentaron problemas relacionados con la disponibilidad de propuestas y con la recuperación del estado de las evaluaciones después de completar el flujo. La persistencia y el reingreso a los expedientes requerían validación adicional.

### 10.3 Dirección de Investigación

Se trabajó en la integración técnica del módulo, revisión de dictámenes, consulta de documentos y recuperación de información de evaluación. Para la rúbrica VIE en Revisión de dictamen se preparó una corrección orientada a recuperar los detalles desde `DetalleEvaluacion` y los criterios desde `CriteriosEvaluacion`, y a ajustar `RevisionDictamen.jsx`.

La preparación de la corrección y del paquete correspondiente fue reportada, pero la validación integrada con PostgreSQL y el frontend en ejecución quedó pendiente. También se documentaron tareas de preparación de datos para probar el módulo con expedientes existentes.

### 10.4 Base de datos y entorno

Se reportó la ejecución local del backend mediante Uvicorn y la preparación del entorno PostgreSQL con Docker. Se elaboraron o revisaron scripts SQL y se identificaron inconsistencias entre modelos, columnas y estados. La carga de datos de prueba presentó un conflicto de clave primaria que requería adaptar el script a registros preexistentes.

## 11. Lecciones aprendidas

### 11.1 Sobre arquitectura y desarrollo

- Delimitar los módulos y responsabilidades antes de realizar cambios ayuda a reducir modificaciones fuera del alcance.
- Comprender la separación entre routers, schemas, services y models facilita localizar el origen de un comportamiento.
- Una interfaz no está integrada únicamente porque la pantalla exista; también deben funcionar sus permisos, rutas, servicios y persistencia.
- Los cambios deben respetar los nombres y relaciones reales definidos en los modelos y en la base de datos.

### 11.2 Sobre depuración e integración

- Las trazas completas permiten seguir un error hasta el componente que lo origina.
- Una respuesta HTTP exitosa en una operación no garantiza que las solicitudes posteriores funcionen correctamente.
- Los estados deben mantenerse consistentes entre frontend, servicios, modelos y PostgreSQL.
- Los scripts de prueba deben considerar datos preexistentes y, cuando sea posible, permitir ejecuciones repetibles.
- La integración selectiva y el control de versiones reducen el riesgo de sobrescribir funcionalidades de otras áreas.

### 11.3 Sobre pruebas y validación

- Las correcciones deben verificarse en el entorno integrado, no solamente mediante revisión sintáctica o preparación de archivos.
- Los flujos que involucran varias pantallas deben probarse de principio a fin.
- La recuperación de información después de guardar una evaluación o resolución es tan importante como el registro inicial.
- Los resultados deben documentarse según la evidencia disponible, distinguiendo entre diagnóstico, cambio preparado y prueba completada.

## 12. Pendientes de verificación identificados

A partir de los informes, los principales puntos que requerían comprobación adicional eran:

- Confirmar el acceso de Gestora VIE con los permisos correspondientes.
- Verificar que las propuestas se cargaran correctamente para los miembros CIE.
- Comprobar la persistencia y recuperación de evaluaciones y resoluciones CIE.
- Verificar que DI mostrara los roles, documentos y puntuaciones esperados.
- Probar la corrección de la rúbrica VIE en Revisión de dictamen con la base de datos y el frontend en ejecución.
- Confirmar la aplicación de las migraciones y la correspondencia entre modelos y columnas.
- Revisar los scripts de datos de prueba para evitar conflictos con registros existentes.
- Ejecutar pruebas de integración completas para los tres módulos.

## 13. Conclusión

El trabajo documentado cubrió distintas fases del desarrollo y mantenimiento del SGPI-Fondos VIE: delimitación del alcance, recuperación y revisión de interfaces, desarrollo e integración de servicios, diagnóstico de errores, ajustes de base de datos, configuración del entorno y organización de cambios mediante control de versiones.

La consolidación de los cuatro informes permite observar la relación entre los módulos y los problemas transversales que afectaron su integración. También deja identificadas las áreas en las que se avanzó y aquellas cuya validación funcional debía completarse en el entorno integrado.

La inteligencia artificial se utilizó como apoyo técnico para analizar, proponer, revisar y documentar cambios. La calidad del resultado dependía de contrastar esas propuestas con el código, los datos y el comportamiento real del sistema, así como de registrar con precisión qué aspectos habían sido verificados y cuáles permanecían pendientes.

---

**Documento consolidado:** diciembre de 2026  
