# Documentación del uso de inteligencia artificial

## Módulo: Consejo de Escuela

### Proyecto SGPI -- Sistema de Gestión de Propuestas de Investigación (Fondos VIE)

## 1. Introducción

Este documento describe el uso de herramientas de inteligencia artificial como apoyo para analizar, reproducir y documentar el backend correspondiente al módulo de Consejo de Escuela del sistema SGPI-Fondos VIE.

El trabajo se centra en comprender la implementación existente a partir de los archivos fuente del proyecto, identificar la responsabilidad de cada componente y documentar las rutas, esquemas, servicios, reglas de negocio e integraciones que forman parte del módulo.

La IA se utiliza como herramienta de apoyo técnico. Su función es facilitar la lectura y organización del código, explicar relaciones entre componentes, señalar aspectos que requieren revisión y proponer pruebas. 

## 2. Resumen ejecutivo

El análisis del módulo se organiza en tres áreas principales:

-   **Endpoints:** rutas HTTP, métodos, prefijos, parámetros,dependencias y permisos.
-   **Schemas:** estructuras de entrada y salida, tipos de datos y validaciones.
-   **Servicios:** reglas de negocio, consultas, modificaciones de datos, transacciones e interacción con modelos.

El módulo se relaciona con la etapa del flujo institucional en la que las propuestas son atendidas por el Consejo de Escuela. Entre sus responsabilidades se encuentran la consulta de propuestas remitidas a esta etapa, la gestión de votaciones y el registro de acuerdos, de acuerdo con las operaciones presentes en la implementación.

## 3. Organización del análisis

Para documentar el módulo se consideran los siguientes elementos:

1.  Los routers que declaran las rutas y los métodos HTTP.
2.  Los schemas utilizados para validar las solicitudes y estructurar las respuestas.
3.  Los servicios que contienen la lógica de aplicación.
4.  Los modelos y relaciones de base de datos utilizados por los servicios.
5.  Las dependencias de autenticación y autorización.
6.  Las migraciones y estructuras de base de datos relacionadas con votaciones y acuerdos.

El análisis debe conservar los nombres, las rutas, los métodos y las reglas que realmente aparecen en el código. Si un elemento no se encuentra o no puede comprobarse, se registra como pendiente de verificación en lugar de completarlo mediante suposiciones.

## 4. Desarrollo y documentación del módulo

### 4.1 Endpoints

La revisión de endpoints busca identificar, para cada operación:

-   Ruta y prefijo del router.
-   Método HTTP.
-   Función que atiende la solicitud.
-   Parámetros de ruta, consulta o cuerpo.
-   Dependencias de autenticación y permisos.
-   Schema de entrada y tipo de respuesta.
-   Servicio invocado y posibles errores controlados.

La tabla definitiva de rutas debe construirse directamente desde los routers del módulo. No se deben agregar rutas por analogía con otros módulos ni asumir que una función de servicio está expuesta como endpoint.

### 4.2 Schemas

Los schemas permiten establecer el contrato de comunicación de cada endpoint. Para cada uno se documentan:

-   Nombre de la clase.
-   Campos y tipos de datos.
-   Campos obligatorios y opcionales.
-   Restricciones y validaciones declaradas.
-   Relaciones entre schemas de entrada y salida.

Se debe distinguir entre una validación declarada en Pydantic y una regla de negocio aplicada posteriormente por el servicio. También debe conservarse la diferencia entre los datos recibidos por la API y los campos que se construyen a partir de la base de datos.

### 4.3 Servicios

Los servicios concentran la lógica de aplicación. Su documentación debe describir:

-   Operaciones de consulta, creación, actualización o cierre.
-   Modelos y relaciones consultados.
-   Condiciones que permiten o impiden una operación.
-   Cambios persistidos en la base de datos.
-   Manejo de transacciones y errores.
-   Relación con los routers y schemas.

La explicación debe seguir el comportamiento del código existente y no convertir una intención funcional en una regla implementada si no hay evidencia en el servicio.

### 4.4 Votaciones

La gestión de votaciones se analiza considerando la estructura de datos correspondiente, las operaciones disponibles y las validaciones que impiden registrar información inconsistente.

La documentación debe distinguir entre la creación de una votación, su consulta y el registro de los votos, siempre que esas operaciones estén presentes en los archivos fuente. También debe comprobarse cómo se relacionan las votaciones con las propuestas, los usuarios y los estados del proceso.

### 4.5 Acuerdos

La gestión de acuerdos se documenta a partir de las rutas, schemas, servicios y modelos que intervienen en su registro y consulta. Se debe identificar qué información se almacena, qué propuesta o expediente se relaciona con el acuerdo y qué condiciones se aplican antes de persistirlo.

No se debe asumir que un acuerdo equivale automáticamente a un dictamen de otro módulo ni trasladar reglas de CIE, Comité Técnico o Dirección de Investigación al Consejo de Escuela.

## 5. Reglas de negocio y consistencia

Durante el análisis se presta especial atención a:

-   Correspondencia entre las rutas y las funciones de servicio.
-   Coherencia entre los schemas y los campos de los modelos.
-   Relaciones entre propuestas, votaciones, votos, acuerdos y usuarios.
-   Validación de estados antes de ejecutar operaciones.
-   Control de acceso según las dependencias de autenticación y autorización.
-   Manejo de transacciones para evitar persistencia parcial.
-   Respuestas y errores coherentes con las condiciones del proceso.

Las reglas solo se presentan como implementadas cuando pueden localizarse en el código. Las reglas que pertenecen a la normativa institucional, pero que no aparecen reflejadas en la implementación revisada, deben señalarse como aspectos por verificar.

## 6. Pruebas y validaciones contempladas

La documentación puede incluir pruebas recomendadas para comprobar el comportamiento del módulo, por ejemplo:

-   Verificar que las rutas estén registradas en la aplicación.
-   Comprobar los métodos HTTP y los prefijos publicados.
-   Probar solicitudes válidas e inválidas según cada schema.
-   Comprobar el comportamiento sin autenticación y con roles no autorizados.
-   Crear y consultar votaciones con datos de prueba.
-   Verificar que no se permitan operaciones incompatibles con el estado de la propuesta.
-   Comprobar la relación entre los votos y la votación correspondiente.
-   Registrar y consultar acuerdos.
-   Revisar la persistencia y consistencia de los datos en PostgreSQL.

Una prueba propuesta no equivale a una prueba ejecutada. Los resultados deben documentarse únicamente cuando se hayan obtenido en el entorno correspondiente, indicando qué se probó y cuál fue la respuesta observada.

## 7. Participación humana y uso de IA

La inteligencia artificial se utiliza como apoyo para:

-   Analizar la estructura del backend.
-   Explicar la relación entre routers, schemas, servicios y modelos.
-   Organizar la información técnica en una documentación uniforme.
-   Detectar posibles inconsistencias que requieren revisión.
-   Proponer escenarios de prueba.
-   Mejorar la claridad de las explicaciones técnicas.

La participación humana es necesaria para revisar los archivos, decidir qué cambios realizar, ejecutar comandos, comprobar resultados, validar las reglas institucionales y determinar si una funcionalidad está realmente integrada.

La IA no sustituye la revisión del equipo ni la ejecución de pruebas. Las recomendaciones generadas deben contrastarse con el repositorio y con el comportamiento real del sistema.

## 8. Lecciones aprendidas

-   La documentación debe partir de los archivos fuente y no únicamente de descripciones generales del proceso.
-   Los endpoints, schemas y servicios deben revisarse en conjunto para comprender el comportamiento completo.
-   Las reglas de negocio deben diferenciarse de las validaciones de formato.
-   Los nombres, prefijos y permisos deben conservarse tal como están implementados.
-   Una compilación correcta o la existencia de una ruta no demuestra que el flujo completo funcione.
-   Las pruebas recomendadas deben separarse claramente de los resultados comprobados.
-   La IA es útil para organizar y explicar código, pero sus conclusiones requieren validación humana.

## 9. Estado, pendientes y limitaciones

El alcance de esta documentación es describir el análisis y la reproducción de la implementación del módulo Consejo de Escuela a partir de los archivos disponibles. No certifica que todas las funcionalidades estén desplegadas, integradas con el frontend o validadas de extremo a extremo.

Antes de considerar completo el módulo, se recomienda verificar:

-   Que todos los routers estén incluidos en la aplicación.
-   Que las migraciones necesarias se hayan aplicado en la base de datos utilizada.
-   Que las relaciones y restricciones de los modelos coincidan con el esquema real.
-   Que las dependencias de autenticación y autorización funcionen con usuarios y roles de prueba.
-   Que las operaciones de votación y acuerdos se prueben mediante solicitudes reales.
-   Que los resultados y errores observados se documenten con evidencia.

Si alguna ruta, schema, regla o integración no puede confirmarse en los archivos revisados, debe quedar identificada como pendiente.

## 10. Conclusión

La IA permitió apoyar la lectura, organización y explicación de los componentes del backend del módulo Consejo de Escuela. La separación entre endpoints, schemas y servicios facilita comprender las responsabilidades de cada parte y revisar su correspondencia con los modelos y las reglas de negocio.

La documentación constituye una guía técnica del análisis realizado, no una certificación de funcionamiento. La confirmación final del módulo depende de la revisión del código vigente, la integración de sus componentes y la ejecución de pruebas en el entorno del proyecto.
