# fitshub-1

* Grupo 1
* Curso escolar: 2025/2026
* Asignatura: Evolución y gestión de la configuración

## Miembros del grupo (en orden alfabético según apellido): 
* [Acuña Bellido, Aarón Jesús](https://github.com/aaronacuuna)
* [Arellano López, Javier](https://github.com/javiarellanoo)
* [Barragán Bernal, Álvaro](https://github.com/AlvaroBarragan)
* [Calero Capote, Raúl](https://github.com/RauruGW)
* [Prado Jiménez, Miguel](https://github.com/mpradoj04)
* [Romero Gómez, Pablo](https://github.com/TachoPablo2)

## Indicadores del proyecto


Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item| Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Acuña Bellido, Aarón Jesús](https://github.com/aaronacuuna) | HH | 28 | 1290 | 13 | 5 |[two-factor authentication](https://github.com/EGCETSII/uvlhub/issues/89) | H |
[Arellano López, Javier](https://github.com/javiarellanoo) | HH | 39 | 3375 | 49 |15|[integrate Elasticsearch into search](https://github.com/EGCETSII/uvlhub/issues/93)| H |
[Barragán Bernal, Álvaro](https://github.com/AlvaroBarragan) | HH | 27| 1168 | 72 | 6 | [admin roles](https://github.com/EGCETSII/uvlhub/issues/77)| M |
[Calero Capote, Raúl](https://github.com/RauruGW) | HH | 21 | 727 | 14 | 6 |[exploration by communities](https://github.com/EGCETSII/uvlhub/issues/99) | M |
[Prado Jiménez, Miguel](https://github.com/mpradoj04) | HH | 30 | 2709 | 11 | 5 |[create communities](https://github.com/EGCETSII/uvlhub/issues/74) | L |
[Romero Gómez, Pablo](https://github.com/TachoPablo2) | HH | 22 | 1546 | 27 | 5 | [recover my password](https://github.com/EGCETSII/uvlhub/issues/82)| L |
**TOTAL** | tHH  | 167 | 10815 | 186 | 42 | 6 | H (2)/M(2)/L(2) |

Lamentablemente, no hemos insertado un desglose de las horas puesto que no han sido contabilizadas durante la ejecución del proyecto y una estimación resultaría irregular e incierta.

Para el análisis utilizamos la herramienta _GitStats_, con la que pudimos obtener información detallada sobre el número de commits y LoC. 

Primero, ejecutamos el siguiente comando:

```console
gitstats . output
```

<img width="1207" height="488" alt="commits" src="https://github.com/user-attachments/assets/10cca64d-7b8d-41fd-9ba0-36a4ccf1b01e" />

Este comando realiza un análisis que nos permite ver las líneas de código y el número de tests de cada miembro del equipo. Lamentablemente, Pablo Romero aparece duplicado en la tabla, puesto que cambió de equipo y configuró otro nombre en Git. Sin embargo, desde las estadísticas de _GitHub_, todas aparecen bajo su mismo usuario, **TachoPablo2**.

Para averiguar el número de issues, se puede acceder a través del apartado [Projects](https://github.com/orgs/egc-fitshub/projects/2/views/2) de la organización en GitHub y filtrar por equipo y asignado. Por ejemplo, si quisieramos acceder a las issues del integrante Javier Arellano López, únicamente referentes a las tareas del Grupo 1 y no las conjuntas, filtrariamos usando:

```
responsabilidad:"Grupo 1" assignee:javiarellanoo
```



## Integración con otros equipos
El equipo fitshub-1 se ha coordinado con el equipo fitshub-2 
* [fitshub-2](https://github.com/orgs/egc-fitshub/teams/group-2): La integración entre ambos equipos ha consistido en la integración de Mailhog (fitshub-2) con el envío de e-mails de recuperación de contraseña (fitshub-1), así como de la división de los WIs obligatorios, siendo fakenodo responsabilidad de fitshub-1 y la migración de UVLHub a FITSHub de fitshub-2. Estos WIs tuvieron que integrarse entre sí. Finalmente, se hizo uso de las comunidades (fitshub-g1) para priorizar los datasets en los WIs Trending Datasets y Recomendaciones Automáticas (fitshub-g2)

## Resumen ejecutivo

**fitshub** es una plataforma colaborativa y un repositorio de modelos en formato **FITS (Flexible Image Transport System)**, diseñada específicamente para su uso en bases de datos astronómicas. La elección del formato FITS se debe a que es el estándar en astronomía para el almacenamiento, transmisión y procesamiento de datos científicos, ya que permite manejar estructuras multidimensionales complejas y almacenar metadatos detallados, como información fotométrica, espacial y de calibración instrumental.

Este proyecto parte como una evolución y mejora del repositorio [UVLhub](https://github.com/EGCETSII/uvlhub) proporcionado en la asignatura. A partir de dicha base, se ha desarrollado una versión extendida que incorpora la migración de los modelos del formato UVL a FITS. Además, se ha integrado un clon funcional de Zenodo (Fakenodo), mockeando la funcionalidad del mismo.

Aparte de las mejoras funcionales requeridas, **el proyecto se ha centrado principalmente en la automatización de procesos**, con el objetivo de garantizar un desarrollo más **eficiente**. Para ello, se ha implementado un conjunto de estrategias y herramientas orientadas a asegurar una **integración y despliegue continuos (CI/CD)**:

* **Plantillas de Issues:** Se han definido cinco tipos distintos de plantillas para facilitar y estandarizar la creación de issues. Estas cubren tareas de documentación, mejoras, incidencias, flujos de trabajo e ítems de trabajo, permitiendo una gestión más clara y homogénea del proyecto.
* **Gestión de tareas:** Se utiliza un tablero Kanban mediante GitHub Projects, en el que se refleja la prioridad de cada cambio, su estado actual, el tipo de tarea y los miembros del equipo asignados, favoreciendo el seguimiento y la coordinación del trabajo. Ambos equipos participantes utilizan el mismo tablero, aunque existe una clara distinción del trabajo asignado y realizado por cada uno.
* **Flujos de trabajo automatizados:** A través de _GitHub Actions_, se han configurado múltiples workflows que se ejecutan de forma automática según los eventos definidos:
  * En el ámbito de _integración continua_, se incluyen workflows para:
    * Codacy, asegurando la calidad del código y la cobertura de pruebas. Se ejecuta con cualquier push a las ramas trunk y main.
    * Conventional Commits, validando el formato de los mensajes de commit. Se ejecuta con cualquier push a cualquier rama.
    * Linting, mediante Ruff, para mantener un estilo de código consistente. Se ejecuta con cualquier push a cualquier rama.
    * Pytest, verificando la correcta ejecución de la batería de pruebas. Se ejecuta con cualquier push a las ramas trunk y main.
    * Release, generando automáticamente versiones etiquetadas al realizar un push a la rama principal (main).
  * Para el _despliegue continuo_, se han definido workflows que permiten el despliegue automático de la aplicación en _Render_ y la publicación de una imagen del proyecto en _DockerHub_. En el caso de _Render_, existen cuatro instancias desplegadas: una para cada rama trunk de cada equipo, una para la rama de integración y otra para main. En _DockerHub_, la imagen se publica únicamente cuando se genera una nueva release.
  * Adicionalmente, se ha incorporado un workflow de notificaciones vía _Telegram_, que informa al equipo cada vez que se ejecuta alguno de estos procesos automáticos.
* **Pre-commit:** El proyecto incluye un archivo de configuración de pre-commit, que valida el formato de los mensajes de commit, reforzando y complementando el uso de Conventional Commits dentro del flujo de CI.
* **Pre-push:** Se incluye un archivo de configuración de pre-push, que valida que todos los tests unitarios y de integración se ejecuten correctamente antes de realizar un push, reforzando el flujo de Pytest dentro del CI.
* **Scripts de ejecución:** Se hace uso del script run.py, que facilita el despliegue local del proyecto, permitiendo su ejecución tanto mediante Docker como mediante Vagrant, según las necesidades del desarrollador. Además, mediante el uso de argumentos, ofrece distintos casos de uso, como la detención de todos los contenedores Docker en ejecución.
* **Pruebas automatizadas:** Se han desarrollado tests para todas las nuevas funcionalidades implementadas, asegurando su correcta integración con el resto del sistema y permitiendo verificar que cumplen con los requisitos establecidos y funcionan conforme a lo esperado.

Tenemos que destacar que la **colaboración con el equipo de fitshub-2** ha sido un factor clave en el desarrollo del proyecto, impulsando la implementación de diversas configuraciones y herramientas destinadas a asegurar la correcta integración entre ambos sistemas. En este contexto, se ha demostrado que la definición de una estrategia de ramificación (branching strategy) clara y bien estructurada permite a ambos equipos integrar sus aportaciones de forma ordenada, reduciendo significativamente la aparición de conflictos y facilitando el trabajo paralelo.

Asimismo, aunque la comunicación directa ha sido fundamental para la coordinación general entre los equipos, la adopción de un sistema de integración continua ha permitido automatizar gran parte del proceso de validación y verificación del código. Esto ha hecho posible que la integración entre ambos proyectos se realice incluso sin una comunicación constante, aumentando la eficiencia y minimizando errores derivados de la integración manual.

## Descripción del sistema
El sistema resultante del proyecto FitsHub es un repositorio de modelos en formato FITS (Flexible Image Transport System), diseñados para astronomía. Se trata de un fork de la versión educativa del proyecto [UVLHub](https://github.com/EGCETSII/uvlhub), diseñado bajo una arquitectura modular para garantizar escalabilidad y mantenibilidad. El núcleo de la solución se basa en el framework **Flask**, integrando servicios de persistencia, indexación y simulación de entornos externos.

Las funcionalidades principales implementadas en el sistema son las siguientes:
- Sistema de cuentas de usuario, incluyendo autenticación de doble factor, un sistema de recuperación de contraseña en caso de pérdida (via e-mail de recuperación) y distintos roles de usuarios (administradores, moderadores de comunidades y usuarios estándar)
- Funcionalidad de creación y gestión de datasets compuestos por archivos en formato FITS, los cuales pueden ser subidos a la aplicación tanto directamente como desde archivos ZIP o repositorios de GitHub.
- Implementación de Fakenodo, un servicio de simulación de Zenodo, para poder probar la integración con el servicio sin necesidad de conectarse a la API oficial de Zenodo.
- Integración de Elasticsearch para enriquecer el módulo de exploración de la aplicación, añadiendo distintos filtros como el autor, la fecha de publicación o la comunidad a la que pertenece el dataset.
- Creación de comunidades, permitiendo la designación de moderadores de las mismas, o la proposición de distintos datasets a estas, pudiendo ser aceptados o rechazados.
- Recomendaciones automáticas de datasets, así como ranking de los mismos, mostrando los más populares al usuario.
- Visualización de archivos FITS, empleando la librería AstroPy para el manejo de los mismos.
- Inclusión de una badge customizada con el sistema embebible en páginas web.

Respecto a la arquitectura del sistema, el proyecto se divide en dos partes fundamentales, siguiendo una arquitectura modular:
- Backend: Construido en Python, usando Flask. Controla la base de datos del sistema e implementa la lógica de negocio en casi su totalidad, exponiendo una API al frontend.
- Frontend: Basado en plantillas HTML, que definen la interfaz de usuario, mayoritariamente estática, a excepción de algunos scripts en JavaScript.

Los principales módulos del sistema son los siguientes, en orden alfabético:
 
**`auth`**:
* Implementa la gestión de usuarios del sistema, además del proceso de autenticación

**`community`**:
* Implementa las funcionalidades relacionadas con las comunidades

**`dataset`**:
* Implementa las funcionalidades relacionadas con los datasets (uno o varios archivos FITS y metadatos), como por ejemplo el listado o subida de los mismos.

**`elasticsearch`**:
* Es responsable de la integración con ElasticSearch, empleada para mejorar la búsqueda del sistema. Se encarga de conectar a la instancia de ElasticSearch, indexar los datasets y archivos y definir la búsqueda en el índice.

**`explore`**: 
* Se encarga de la exploración de datasets y archivos,es decir, de la búsqueda y filtrado de los mismos. 

**`fakenodo`**:
* Se encarga de simular la conexión del sistema con Zenodo. Este módulo no realiza ninguna función más allá que devolver una respuesta válida siguiendo el formato que seguiría Zenodo.

**`fitsmodel`**:
* Implementa el modelo de datos de los modelos FITS, empleado por el módulo `dataset`.

**`hubfile`**:
Implementa las funcionalidades de gestión de archivos FITS para la aplicación.

**`profile`**:
Extiende el modelo de datos de los usuarios, añadiendo a cada usuario un perfil, con información adicional de los mismos.

### Cambios desarrollados para el proyecto: 
Los cambios desarrollados por el grupo FitsHub-1 son los siguientes: 


#### Implementación del módulo Fakenodo:

La implementación de este módulo fue realizada para el M2. Para ello, se simularon las funcionalidades necesarias provenientes de Zenodo, es decir, la de prueba de conexión, la creación de una deposición, la subida de archivos, la publicación de una deposición y la obtención de un DOI. Este servicio, fue configurado como un módulo más de la aplicación, expuesto a través de la API de Flask del propio FitsHub.

#### Recuperación de contraseña:

La recuperación de contraseña permite al usuario solicitar un enlace de restablecimiento a través de `GET/POST/forgot-password`. Se valida el e-mail ingresado y si se encuentra registrado en el sistema, genera un token seguro con expiración de 1 hora. A su vez, se envía un correo electrónico empleando Mailhog, con el link de restablecimiento. Este link también es perecedero ya que depende del token. 

El enlace apunta a `GET/POST/reset-password/<token> `donde, tras verificar el token y la validez temporal, el usuario establece una nueva contraseña y queda autenticado para seguir usando la plataforma. 

#### Integración de Elasticsearch en la búsqueda:

Para el desarrollo de este módulo, se partió usando la referencia del código fuente proporcionado por la distribución oficial de [UVLHub](https://github.com/diverso-lab/uvlhub) (bajo licencia LGPL v3), para la configuración de la comunicación con el motor de búsqueda y las funciones necesarias para realizar el indexado de los datos iniciales. Se crearon y refinaron los algoritmos de indexado y búsqueda, permitiendo consultas anidadas para la obtención de resultados más certeros sobre la información de los autores de los datasets, así como por nombre, descripción, fecha, *PublicationType* o tags, entre otros atributos, así como la interfaz de usuario dinámica para la obtención de resultados. Se modificó también el módulo `dataset` para indexar los datasets al subirlos, haciéndolos visibles para el algoritmo de búsqueda. 

 Se aseguró la interoperabilidad de la funcionalidad en distintos entornos de desarrollo (entornos locales, en Docker y Vagrant). Se modificó además el script de entrypoint para el desarrollo, haciendo que el indexado de los datos iniciales se produjese al levantar los contenedores. Además, se documentaron las instrucciones necesarias para levantar la instancia de ElasticSearch en entornos locales, necesarias para el funcionamiento de la aplicación, en el README.MD del proyecto. 

#### Exploración por comunidades:

Para el desarrollo de este módulo, se comenzó haciendo modificaciones en el módulo `explore`, incluyendo el campo de comunidades en la pantalla correspondiente y, en la primera versión, realizando el filtrado tras realizar la búsqueda indexada con ElasticSearch. Sin embargo, se observó que esto podría causar problemas con mayores cantidades de datos, dejando resultados correctos fuera del filtro. Por ello, se decidió implementar la búsqueda por comunidades dentro de ElasticSearch, para ello, se indexó la asociación entre dataset y comunidades, sólo si está aceptada.

Este cambio se puede observar en la pantalla de explore, donde se ha añadido un desplegable que muestra todas las comunidades junto a su logo. Cuando se selecciona una de estas comunidades, se listarán únicamente aquellos datasets, y sus respectivos archivos, que hayan sido aceptados por esa comunidad.

#### Gestión de roles por el administrador:
Para el desarrollo se este módulo, se hicieron modificaciones en el modelo de user para añadir un enumerado con los distintos roles descritos. Para este WI, el administrador es el encargado de la gestión de los roles de los usuarios pudiendo otorgarles el rol de curator, user o admin. El cuarto rol, guest, se contempla para los usuarios que no están loggeados en fitshub. A cada uno de los roles se le otorgan distintos permisos a lo largo de la aplicación, siendo los curators los que pueden administrar las comunidades y los administradores que pueden realizar lo mismo así como ver todos los usuarios para actualizar sus roles 

#### Creación de comunidades:

Para el desarrollo de este módulo se partió usando el comando *rosemary make:module community* proporcionado en la distribución oficial de [UVLHUB](https://github.com/diverso-lab/uvlhub), y a partir de ahí se empezó a desarrollar. Podemos diferenciar dos clases distinta tanto para el servicio, como para los modelos, como para el repositorio. Esto se debe a que se diferencia entre **Community** y **CommunityDataSet**, puesto que **Community** presenta dos relaciones *ManyToMany* (para los moderadores y para los datasets) y una de ellas tiene un atributo más aparte de la relación, por ello la necesidad de esta tabla intermedia. 

Este cambio presenta la siguiente funcionalidad: se puede proponer un **dataset** para formar parte de una comunidad por cualquier usuario (autenticado indistintamente del rol, o no autenticado); se puede crear una comunidad añadiendo un logo que indistintamente del tamaño se redimensionará; se puede editar y borrar la comunidad; se puede editar los moderadores (**curators**) de la comunidad, tanto para añadir como para eliminarlos; también se puede abandonar la comunidad (a excepción de si eres el último moderador); por último se pueden visualizar los **datasets** aceptados y los pendientes de aceptación, pudiendo aceptarlos o rechazarlos. 

Todos los cambios referentes a la moderación de comunidades es exclusivo para los usuarios con rol de administrador o moderador

#### Doble factor de autenticación:

Para el desarrollo de este módulo, se implementó una capa adicional de seguridad en el proceso de inicio de sesión mediante la integración de las librerías pyotp y qrcode. Se modificó el flujo de autenticación del servicio auth para interceptar el login tradicional. Tras verificar las credenciales, el sistema comprueba si el usuario tiene habilitada la verificación en dos pasos en su perfil.

La funcionalidad distingue dos estados: configuración inicial y validación recurrente. Si el usuario tiene el 2FA activo pero no configurado, el sistema genera un secreto único y presenta un código QR en pantalla para ser escaneado por una aplicación de autenticación (como Google Authenticator). Tras verificar el primer código ingresado, el token se almacena de forma persistente en la base de datos. Para los inicios de sesión posteriores, se requiere obligatoriamente el código TOTP (Time-based One-Time Password) obtenido en base al token almacenado en la base de datos, gestionando el estado intermedio mediante variables de sesión temporales para asegurar que el proceso se completa correctamente y no se puede iniciar sesión tratando de evitar la verificación 2FA.

## Visión global del proceso de desarrollo 
### Entorno de desarrollo

En esta sección se describen las **tecnologías y herramientas utilizadas** durante el desarrollo de FitsHub, con el fin de proporcionar una visión general del entorno técnico en el que se ha implementado la aplicación.

Cabe destacar que, de las tecnologías mencionadas, **algunas no han sido utilizadas** directamente por el equipo de FitsHub, sino que se incluyen al formar parte del proyecto base a partir del cual se ha desarrollado la aplicación.

#### Lenguajes, frameworks y tecnologías

FitsHub se ha desarrollado utilizando **Python como lenguaje de programación** principal, concretamente la versión **3.12.3**. Para el desarrollo de la aplicación web se ha empleado el **framework Flask (v3.1.1)**. Además, el proyecto **integra diversas extensiones** de este framework que facilitan tareas como la autenticación de usuarios y la construcción de la API.

El **ORM** utilizado ha sido **SQLAlchemy (v2.0.30)**, que proporciona una capa de abstracción para interactuar con la base de datos de forma desacoplada, evitando la dependencia a la base de datos escogida.

Dado que la aplicación trabaja con **datos astronómicos**, se ha incorporado la librería **Astropy (v6.1.0)** al proyecto base. Esta nos permite un manejo eficiente de archivos en formato FITS. Asimismo, se ha integrado **Elasticsearch (v8.13.0)** como **motor de búsqueda** para facilitar la indexación y consulta de los datos almacenados.

Además de Python, se han utilizado **HTML5, CSS y JavaScript** para la implementación de la **interfaz web** de la aplicación.

#### Herramientas de desarrollo

Para garantizar la **reproducibilidad y portabilidad** del entorno de desarrollo, se ofrece la posibilidad de utilizar tanto virtualización con **Vagrant**, como la contenerización mediante **Docker**.

La configuración de la aplicación se gestiona a través de **variables de entorno**, utilizando **python-dotenv (v1.0.1)** para facilitar su definición en distintos entornos (desarrollo, pruebas y producción). Aunque esta sección se centra en el entorno de desarrollo, es importante señalar estas herramientas **permiten replicar el entorno de producción**, asegurando consistencia entre desarrollo y despliegue.

Asimismo, se emplean herramientas de **análisis estático y formateo** de código, en concreto **Ruff (v0.4.4)**, con el objetivo de mantener la calidad, legibilidad y homogeneidad del código fuente.

Además, se utiliza **Rosemary CLI**, una interfaz de línea de comandos que facilita la gestión de tareas comunes del proyecto, como la ejecución de pruebas, la gestión de la base de datos o la actualización de dependencias.

También se ha utilizado **GitHub Actions**, una plataforma de integración continua (CI) que automatiza tareas relacionadas con el desarrollo. Esta permite ejecutar pruebas, aplicar análisis estático de código, validar commits y realizar despliegues automáticos, usando las herramientas descritas en estas secciones.

#### Sistema operativo y plataforma

FitsHub es una aplicación web desarrollada bajo una **arquitectura cliente-servidor**, que permite el acceso a los usuarios **a través de un navegador**. La aplicación está diseñada para ser compatible con los principales sistemas operativos, incluyendo **Linux, macOS y Windows**, aunque se recomienda el uso de Linux para el desarrollo y despliegue, debido a su mayor compatibilidad con herramientas de contenedorización y entornos de producción.

En el caso de elegir **Windows** y **macOS**, se recomienda el uso de **Docker o Vagrant** para el desarrollo.

#### Control de versiones

El **control de versiones** del proyecto se gestiona mediante **Git**, utilizando **GitHub** como plataforma de alojamiento del repositorio y colaboración. El desarrollo sigue una estrategia basada en múltiples ramas, incluyendo una **rama principal**, **ramas de integración**, y **ramas específicas por grupo** lo que permite el trabajo paralelo de distintos equipos y una integración progresiva de los cambios.

Para los mensajes de commit se adopta la convención de **Conventional Commits**, que estandariza los mensajes de commit y mejora la trazabilidad y comprensión del historial de cambios. Esta convención se valida utilizando el hook de pre-commit que emplea **Conventional-Pre-Commit 2.4.0**.

#### Base de datos

FitsHub utiliza una **base de datos relacional MariaDB (v10.11)**, gestionada a través de SQLAlchemy (v2.0.30), como mencionamos previamente. Para el control de versiones del esquema de la base de datos se utiliza **Alembic (v1.13.1)**, que permite aplicar **migraciones** de manera incremental y segura

#### Pruebas

Para garantizar la **calidad, estabilidad y correcto funcionamiento** de FitsHub, el proyecto incorpora diversas herramientas de pruebas que cubren tanto el **código backend** como la **interfaz web** y la **carga de la aplicación**.

##### Pruebas unitarias
- Se utiliza **Pytest (v8.2.1)** como framework principal para pruebas unitarias.
- La medición de la cobertura de código se realiza mediante **pytest-cov (v5.0.0)**, asegurando que los cambios en el código estén suficientemente testeados y detectando posibles errores tempranamente.

##### Pruebas de interfaz web
- Para las pruebas de interfaz de usuario, se emplea **Selenium (v4.21.0)** junto con **webdriver-manager (v4.0.1)**.  
- Estas herramientas permiten ejecutar pruebas en distintos navegadores de manera automática, validando la interacción de los usuarios con la aplicación y la correcta respuesta de la UI.  

##### Pruebas de carga y rendimiento
- El proyecto incluye **Locust (v2.29.1)** para realizar pruebas de carga y evaluar el rendimiento de la aplicación bajo múltiples peticiones simultáneas.  
- Esto permite detectar cuellos de botella, así como planificar mejoras de escalabilidad.

Estas herramientas en conjunto aseguran que FitsHub mantiene un **alto nivel de calidad**, que los cambios en el código no introduzcan errores y que la aplicación responda correctamente tanto en pruebas locales como en entornos de despliegue.

## Propuesta de flujo de trabajo para la gestión de cambios en el proyecto

### 1. Introducción

En este documento se describe el flujo de trabajo que se seguirá en el proyecto para gestionar **cualquier tipo de cambio**, independientemente de su tamaño o complejidad. Este flujo se basa en el uso de **Git** para el control de versiones, un **tablero kanban** para el seguimiento y la asignación de tareas.

Con respecto a las ramas, seguimos una variación del EGCFlow para la metodología de ramas para considerar la integración entre los dos equipos fitshub en un único repositorio. Cada equipo cuenta con un trunk, trunk-g1 y trunk-g2, donde se integra el trabajo de sus miembros. En integration-trunk se integra el contenido de los trunks individuales antes de subirlo a main. En main se encuentra el código que se presenta para los milestones. Adicionalmente se usan ramas feature-task con el formato ft/nombre y ramas bug fix con el formato bf/nombre.
El objetivo principal de este flujo es evitar conflictos, asegurar que los cambios funcionan correctamente antes de llegar a producción y facilitar el trabajo en equipo.

<img width="1320" height="500" alt="main (2)" src="https://github.com/user-attachments/assets/eadf2a09-fcd2-449a-9d99-15f3fd2759f0" />


---

### 2. Creación de la issue

Cada cambio que se quiera hacer en el proyecto debe comenzar con la creación de una **issue** en el tablero kanban. La issue sirve para dejar claro qué se quiere hacer, por qué es necesario y quién se va a encargar de ello.

#### 2.1 Elección de la plantilla

Al crear la issue, se elegirá la plantilla que mejor encaje con el tipo de cambio que se va a realizar. Por ejemplo:

* **Enhancement task**: para nuevas mejoras.
* **Documentation task**: para añadir documentación.
* **Incident**: para solucionar bugs.
* **Pipeline task**: para tareas de integración continua y despliegue continuo.
* **Work Item**: para los distintos work items del proyecto.

#### 2.2 Información de la issue

En la issue se rellenarán los campos necesarios para que el cambio quede bien definido:

* Estado de la tarea.
* Persona responsable.
* Nivel de prioridad.
* Tipo de la tarea.
* Persona asignada.
* Incidencia padre.

En algunos casos, la issue puede estar relacionada con otra más grande (Parent issue), pero esto no es obligatorio para todos los cambios.

Cuando la issue esté creada, quedará en el estado inicial del kanban hasta que alguien empiece a trabajar en ella.

---

### 3. Preparación del entorno

Antes de empezar a programar, es importante asegurarse de que el entorno de trabajo está bien preparado y actualizado.

#### 3.1 Comprobar la rama actual

Lo primero será abrir un terminal en el proyecto y comprobar en qué rama se está trabajando:

```bash
git branch
```

Si no estamos en la rama base de nuestro grupo (`trunk-g1`), cambiaremos a ella:

```bash
git checkout trunk-g1
```

#### 3.2 Crear una rama nueva

Cada cambio se desarrolla en su propia rama, lo que permite trabajar de forma aislada sin afectar al resto del equipo. La rama se crea siguiendo la convención de nombres del proyecto y usando un nombre descriptivo:

```bash
git checkout -b ft/nombre_del_cambio
```

Una vez creada la rama, la issue se moverá en el kanban al estado **“En progreso”**.

---

### 4. Desarrollo del cambio

Con la rama ya creada, se comienza a implementar el cambio. Dependiendo de lo que se quiera modificar, los cambios pueden afectar a distintas partes del proyecto.

#### 4.1 Cambios en backend

Si el cambio afecta al backend, se deberán modificar todos los archivos del módulo o módulos correspondientes. Es importante comprobar que los datos que se procesan siguen siendo correctos y que la aplicación continúa funcionando correctamente.

#### 4.2 Cambios en frontend

En el frontend, se deberán añadir todos los campos necesarios y asegurarse de que la comunicación con el backend funciona correctamente.

---

### 5. Comprobaciones y formato del código

Una vez terminado el desarrollo, es necesario comprobar que todo funciona correctamente antes de guardar los cambios.

#### 5.1 Comprobación del funcionamiento

Se ejecuta el proyecto en local y se revisa que:

* El cambio es el esperado.

#### 5.2 Formato y limpieza del código

Después, se pasan las herramientas de formato y revisión de código del proyecto para mantener un estilo uniforme:

```bash
ruff check --fix
ruff format
```

---

### 6. Commits

Cuando todo funciona correctamente, se guardan los cambios en la rama mediante commits.

#### 6.1 Mensajes de commit

Los mensajes de commit deben ser claros y seguir la convención de **Conventional Commits**:

```bash
git add .
git commit -m "tipo: descripción corta del cambio"
```

Si el cambio es grande, tendrá que dividirse en varios **commits atómicos**, fáciles de entender.

Al realizar los commits, se dispararán las siguientes **GitHub Actions**:

* **Python Lint / lint**: comprueba que el formato y el estilo son correctos.
* **Conventional Commits Syntax Checker / Validate Commit Messages**: valida que los commits siguen la convención de Conventional Commits.

---

### 7. Tests

Si el cambio afecta a la lógica del proyecto, será necesario actualizar o crear tests para asegurarse de que todo sigue funcionando correctamente.

#### 7.1 Actualización de tests

Se adaptan los tests existentes o se añaden nuevos para cubrir los nuevos casos que introduce el cambio. Según sea necesario, se realizarán:

* Tests unitarios.
* Tests de integración.
* Tests de carga.
* Tests de interfaz.

#### 7.2 Ejecución de tests

Después se ejecutan los tests correspondientes, por ejemplo:

```bash
rosemary test nombre_del_modulo
rosemary locust nombre_del_modulo
rosemary selenium nombre_del_modulo
```

Si todo pasa correctamente, se hace un commit con los tests y se suben los cambios al repositorio remoto:

```bash
git push
```

En este paso se ejecutarán las mismas **GitHub Actions** indicadas en el apartado anterior.

---

### 8. Integración de los cambios

Una vez los cambios están en el repositorio remoto, se empieza el proceso de integración siguiendo el flujo de ramas del proyecto.

#### 8.1 Merge a la rama intermedia

```bash
git checkout trunk-g1
git merge ft/nombre_del_cambio
git push
```

#### 8.2 Validación mediante GitHub Actions

En este punto se comprueba que las **GitHub Actions** se ejecutan correctamente. Si todo va bien, la issue se marca como completada.

En nuestro proyecto se ejecutan las siguientes acciones de integración continua:

* **Deploy to Render / Deploy to Render (push)**: despliega la aplicación en un servidor PaaS.
* **Conventional Commits Syntax Checker / Validate Commit Messages**: valida los mensajes de commit.
* **Codacy CI / build**: realiza análisis estático de código.
* **Python Lint / lint**: comprueba el formato y estilo del código.
* **Pytest / pytest**: verifica que todos los tests pasan correctamente.

#### 8.3 Merge a `integration-trunk`

```bash
git checkout integration-trunk
git merge trunk-g1
git push
```

#### 8.4 Merge a `main`

```bash
git checkout main
git merge integration-trunk
git push
```

En este último paso se disparan dos acciones adicionales:

* **Publish image in Docker Hub**: publica la imagen Docker en Docker Hub.
* **Semantic Release**: crea una nueva etiqueta y release siguiendo el versionado semántico:

  * `feat`: incrementa la versión **minor**.
  * `BREAKING CHANGE`: incrementa la versión **major**.
  * Otros cambios: incrementan la versión **patch**.

---

### 9. Limpieza final

Cuando el cambio ya está integrado en `main`, se elimina la rama de trabajo para mantener el repositorio limpio:

```bash
git push origin --delete <nombre_rama>
```

### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 

## Ejercicio de propuesta de cambio

Nuestra propuesta de cambio es añadir dos nuevos campos en el perfil de un usuario para mostrar más información relevante. Los campos que añadiremos serán:

* **Rol del usuario**, ya que hemos realizado el WI [Work Item- Admin Roles](https://github.com/egc-fitshub/fitshub/issues/14).
* **Estado de la autenticación en dos pasos (2FA)**, ya que realizamos el WI [Work Item- Two-factor authentication (2FA)](https://github.com/egc-fitshub/fitshub/issues/9).

Para ello, vamos a seguir los pasos que hemos seguido durante todo el proyecto:

---

### 1. Creación de la issue

Primero, crearemos la issue en el **kanban de seguimiento** y seleccionaremos la plantilla de **ENHANCEMENTS**. En dicha plantilla añadiremos:

* Estado
* Responsabilidad
* Priorización
* Categoría
* Persona asignada

> Destacar que, en este caso, debido al alcance de la issue, **no tiene Parent issue**.

---

### 2. Preparación del entorno

Segundo, abriremos un terminal en el directorio del proyecto y aplicaremos los siguientes comandos:

#### Comprobar la rama actual

```bash
git branch
```

En caso de no estar en la rama `trunk-g1`, aplicaremos:

```bash
git checkout trunk-g1
```

#### Crear una nueva rama

```bash
git checkout -b ft/enhance_profile_summary
```

Luego, en el tablero kanban, moveremos la issue al estado **“En progreso”**.

---

### 3. Implementación de cambios

#### Backend

En `routes.py`, añadiremos al método correspondiente a la ruta `@profile_bp.route("/profile/summary")` la siguiente modificación:
* Añadiremos una nueva variable, en este caso, `fa_status` para registrar el estado del factor de doble autenticación. Esta variable, será añadida también a los argumentos que se pasan a la plantilla html.
```python
fa_status = "Enabled" if current_user.profile.enabled_two_factor else "Disabled"  # ← línea añadida

return render_template(
    "profile/summary.html",
    user_profile=current_user.profile,
    user=current_user,
    datasets=user_datasets_pagination.items,
    pagination=user_datasets_pagination,
    total_datasets=total_datasets_count,
    fa_status=fa_status,  # ← línea añadida
```
> No se debe realizar nada extra para el campo del **rol**, ya que actualmente se pasa el perfil completo del usuario.

#### Frontend

Modificaremos `summary.html`, para reflejar los cambios que hemos realizado, en concreto queremos que muestre:
* Rol del usuario
* Estado del 2FA
```html
<div class="card shadow-sm" > 
            <div class="card-header card-dark"> 
                <h5 class="card-title mb-0" style="color: white; font-size: 15px;">Profile Information</h5>
            </div>
            <div class="card-body">
                <div class = "role-container mb-3">
                    <span class="badge bg-primary role-badge">Role: {{ user.role.name }}</span>
                </div>
                <p class="card-text h5"><i class="fa fa-user"></i> <strong>Name:</strong> {{user_profile.name}}</p>
                <p class="card-text h5"><i class="fa fa-user-circle"></i> <strong>Surname:</strong> {{user_profile.surname}}</p>
                <p class="card-text h5"><i class="fa fa-building"></i> <strong>Affiliation:</strong> {{user_profile.affiliation}}</p>
                <p class="card-text h5"><i class="fa fa-id-card"></i> <strong>Orcid:</strong> {{user_profile.orcid}}</p>
                <p class="card-text h5"><i class="fa fa-auth"></i> <strong>2FA:</strong> {{fa_status}}</p>
                <p class="card-text h5"><i class="fa fa-envelope"></i> <strong>Email:</strong> {{user.email}}</p>
                <p class="card-text h5"><i class="fa fa-database"></i> <strong>Uploaded datasets:</strong> {{ total_datasets }} datasets</p>
            </div>
            
        </div>
```

---

### 4. Verificación y formateo

Pondremos en funcionamiento el proyecto y comprobaremos que todo funciona correctamente visualizando los dos nuevos campos.

A continuación, aplicaremos los comandos para formato y estilo del código:

```bash
ruff check --fix
ruff format
```

---

### 5. Commit de los cambios

Realizamos el commit en la rama:

```bash
git add .
git commit -m "mensaje (debe seguir conventional commits)"
```

---

### 6. Actualización y ejecución de tests

En este caso, no es necesario modificar ningún test, solo ejecutaremos los ya existentes

### 7. Proceso de merge

#### Merge a `trunk-g1`

```bash
git checkout trunk-g1
git merge ft/enhance_profile_summary
git push
```

En este punto, comprobaremos que todas las **GitHub Actions** pasan correctamente y marcaremos la tarea como **hecha**.

#### Merge a `integration-trunk`

```bash
git checkout integration-trunk
git merge trunk-g1
git push
```

> Se vuelven a ejecutar las GitHub Actions.

#### Merge a `main`

```bash
git checkout main
git merge integration-trunk
git push
```

---
### 8. Limpieza final

Una vez la modificación haya sido exitosa, eliminaremos la rama de feature:

```bash
git push origin --delete ft/enhance_profile_summary
```
## Conclusiones y trabajo futuro
Durante este proyecto hemos extraído varios aprendizajes valiosos de los cuales podemos sacar diferentes conclusiones.

En primer lugar, consideramos que el uso de integración continua y despliegue continuo es una herramienta muy útil y de uso casi obligatorio en según que situaciones teniendo en cuenta el nivel de automatización que existe hoy en día. Son herramientas que nos han ayudado a no subir código con errores, con buen formato, siguiendo patrones de fácil reconocimiento, etc. Siguiendo por la misma línea, el haber colaborado con otro grupo ha hecho que hayamos sido capaces de poner a prueba toda esta integración conjunta, y aprender a gestionar un buen proceso de integración para evitar cuellos de botella y conflictos enormes.

También valoramos en gran medida las tecnologías de Docker y Vagrant, además del uso de entornos virtuales. El tener toda la imagen con sus dependencias subida en un contenedor, hace que el entorno de todos los desarrolladores sea el mismo, sin tener que preocuparse por variables de entorno o por cambiar de dispositivo a la hora de trabajar.

En cuanto a posibles mejoras para el futuro nos gustaría mencionar únicamente la siguiente: una revisión de la dificultad inicial de los *Work Items*. Consideramos que hay algunos que no están correctamente estimados, lo que puede llevar a una mala interpretación o a una sobrecarga de trabajo.

En conclusión, creemos que este trabajo ha sido muy provechoso por las nuevas habilidades que hemos desarrollado