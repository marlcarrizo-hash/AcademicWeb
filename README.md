# AcademicWeb

**Sistema de Gestión Académica Integrada**

Un ecosistema digital inclusivo, responsivo y de alta disponibilidad diseñado para modernizar los flujos administrativos y transformar la experiencia de autogestión de la comunidad educativa.

---

##  Fundamentación

La ejecución del presente proyecto se justifica por la necesidad imperativa de erradicar la obsolescencia tecnológica en la gestión institucional, un factor que impacta directamente en la democratización y permanencia en la educación superior. La viabilidad de un modelo educativo verdaderamente inclusivo depende de contar con herramientas de autogestión que no excluyan a los usuarios debido a interfaces poco intuitivas o fallas de disponibilidad crítica. La fricción administrativa actual actúa como un factor desmotivador en la trayectoria académica del estudiante.

Desde una perspectiva tecnológica, los sistemas de gestión heredados operan bajo arquitecturas monolíticas ineficientes para soportar la alta concurrencia. Este proyecto aborda dicho déficit implementando una arquitectura cliente-servidor desacoplada basada en una API REST, optimizando drásticamente el consumo de recursos y previniendo la denegación de servicio por saturación. A nivel institucional, automatiza procesos manuales, mitiga errores en la carga de actas y proporciona certidumbre operativa.

##  Objetivos

### Objetivo General
El propósito fundamental de este proyecto radica en la consolidación de un ecosistema digital inclusivo y de alta disponibilidad, destinado a transformar la gestión académica de toda la comunidad institucional. Esta solución tecnológica se concibe para agilizar los flujos administrativos mediante una arquitectura multiplataforma, garantizando la estabilidad operativa frente a demandas masivas de matriculación y el resguardo estricto de los datos personales.

### Objetivos Específicos
* **Estructurar** una base de datos relacional robusta (mediante ORM) que asegure la integridad y trazabilidad de la historia académica, evitando duplicidad o pérdida de registros.
* **Diseñar** una interfaz de usuario (UI) responsiva y accesible que reduzca la carga cognitiva de estudiantes y docentes al interactuar desde dispositivos móviles.
* **Desarrollar** módulos transaccionales específicos para cada rol (Estudiante, Profesor, Administración) que agilicen procesos clave como inscripciones y asistencia.
* **Implementar** protocolos de seguridad basados en tokens para proteger las peticiones concurrentes y blindar la privacidad de los usuarios.

---

##  Marco Teórico

### 1. Antecedentes de la Investigación
* **Diagnóstico Local:** Encuestas de usabilidad evidenciaron colapsos del servicio durante matriculaciones, interfaces obsoletas no móviles y carencia de accesibilidad.
* **Estado del Arte:** La literatura técnica valida que la migración de arquitecturas monolíticas hacia el consumo de **APIs REST** y **SPA (Single Page Applications)** optimiza la carga de los servidores y mejora la retención del usuario.

### 2. Bases Teóricas
* **UX y Accesibilidad Web:** Implementación de diseños limpios y altos contrastes bajo estándares WCAG para minimizar la carga cognitiva en perfiles demográficos heterogéneos.
* **Arquitectura SPA:** Desacoplamiento estructural absoluto. El Frontend se descarga una única vez y se comunica asíncronamente con el Backend mediante JSON, garantizando velocidad y resiliencia.
* **Concurrencia y CORS:** Uso de un entorno orientado a eventos (Node.js) para orquestar múltiples conexiones simultáneas sin bloqueos. Implementación de CORS para restringir y blindar el acceso a los recursos de la API.
* **Persistencia de Datos (ORM):** Utilización de una capa de abstracción avanzada para traducir lógica de programación en consultas SQL optimizadas, asegurando la atomicidad y previniendo la corrupción de datos.

### 3. Bases Legales y Normativas
* **Habeas Data y Protección de Datos:** Cumplimiento de la Ley 25.326, garantizando a los usuarios el acceso, actualización y supresión de su información personal mediante encriptación robusta.
* **Firma Digital y Documentos Electrónicos:** Adopción de lineamientos de la Ley 25.506. La autenticación otorga presunción de autoría a las acciones docentes (ej. cierre de actas), dotando a los registros digitales de validez jurídica.
* **Propiedad Intelectual:** Licenciamiento adecuado del software y resguardo de los derechos de autor sobre las producciones académicas alojadas.

### 4. Definición de Términos Básicos
* **API REST:** Interfaz que emplea HTTP para transferir datos estandarizados.
* **Backend / Frontend:** Capa lógica del servidor y capa visual interactiva del usuario, respectivamente.
* **CORS:** Mecanismo de seguridad web sobre intercambio de recursos cruzados.
* **ORM:** Herramienta que mapea bases de datos relacionales a objetos lógicos de código.
* **React / Node.js:** Librería para interfaces UI y entorno de ejecución asíncrono para el servidor.

---

##  Stack Tecnológico
* **Frontend:** React.js
* **Backend:** Node.js + Express
* **Base de Datos:** MySQL
* **ORM:** Prisma
* **Diseño UI/UX:** Figma
