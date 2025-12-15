# fitshub-2

* Grupo 2
* Curso escolar: 2025/2026
* Asignatura: Evolución y gestión de la configuración

## Miembros del grupo: 
* [Ferrería Hijón, Pablo](https://github.com/PFerreria)
* [Gómez de Terreros Oramas, Luis](https://github.com/LuisGomezdeTerreros)
* [Herrera Urbano, Daniel](https://github.com/daniherurb)
* [Mora Pérez, Ignacio](https://github.com/IMora04)
* [Quirós Quiroga, María](https://github.com/mquirosq)
* [Rodríguez Narbona, Guillermo](https://github.com/grnln)

## Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Ferrería Hijón, Pablo](https://github.com/PFerreria) | HH | 39 | 2710 | 9 | 6 | [Automatic Recommendations](https://github.com/EGCETSII/uvlhub/issues/98) | H |
[Gómez de Terreros Oramas, Luis](https://github.com/LuisGomezdeTerreros) | HH | 16 | 469 | 6 | 2 | [Embeddable badges](https://github.com/EGCETSII/uvlhub/issues/102) | M |
[Herrera Urbano, Daniel](https://github.com/daniherurb) | HH | 33 | 462 | 8 | 8 | [Download counter](https://github.com/EGCETSII/uvlhub/issues/105) | L |
[Mora Pérez, Ignacio](https://github.com/IMora04) | HH | 25 | 875 | 7 | 4 | [Trending Datasets](https://github.com/EGCETSII/uvlhub/issues/100) | M |
[Quirós Quiroga, María](https://github.com/mquirosq) | HH | 49 | 2213 | 13 | 15 | [Mailhog](https://github.com/EGCETSII/uvlhub/issues/95) | L |
[Rodríguez Narbona, Guillermo](https://github.com/grnln) | HH | 47 | 1102 | 12 | 7 | [Upload from Github or ZIP](https://github.com/EGCETSII/uvlhub/issues/70) | H |
**TOTAL** | tHH  | 209 | 7831 | 55 | 42 | 6 | H (2)/M(2)/L(2) |

Lamentablemente, no hemos insertado un desglose de las horas puesto que no han sido contabilizadas durante la ejecución del proyecto y una estimación resultaría irregular e incierta.

Para el análisis utilizamos la herramienta _GitStats_, con la que pudimos obtener información detallada sobre el número de commits y LoC. 

Primero, ejecutamos el siguiente comando:

```console
gitstats -c commit_begin=d356ce7 . output
```

Este comando limita el análisis a los commit realizados a partir del commit posterior al inicial ("commit_begin=d356ce7"). Esto se ha hecho así debido a que un integrante del equipo, Guillermo Rodríguez Narbona, realizó el commit inicial, por lo que todas las líneas del proyecto plantilla le fueron atribuidas y las estadísticas predeterminadas no reflejaban correctamente las contribuciones del equipo.

<img width="1329" height="576" alt="imagen" src="https://github.com/user-attachments/assets/1d55e926-e0d9-4933-9fde-9dada9598717" />

No obstante, debido a que otro de los miembros, Pablo Ferrería Guijón, realizó la tarea "Adapt to Fits", la cual requeria subir archivos  con extensión _.fits_ de prueba, sus lineas aumentaron en gran cantidad. Debido a que no hizo commits previos a la subida de dichos archivos, ejecutamos el siguiente comando para aislar sus métricas:

```console
gitstats -c commit_begin=1202f17 . output
```

De esta manera, se puede obtener todas sus LoC después de dicha tarea (a partir del commit con hash 1202f17).

<img width="1329" height="576" alt="imagen" src="https://github.com/user-attachments/assets/d4b46b96-3980-411f-a2ce-f4dee8af7b0b" />

Para averiguar el número de issues, se puede acceder a través del apartado [Projects](https://github.com/orgs/egc-fitshub/projects/2/views/3) de la organización en GitHub y filtrar por equipo y asignado. Por ejemplo, si quisieramos acceder a las issues de la integrante María Quirós Quiroga, filtrariamos usando:
```
responsabilidad:"Grupo 2" assignee:mquirosq
```

Finalmente, se adjunta un listado con los nuevos tests implementados por cada uno de los miembros del equipo:
* daniherurb
  * test_download_counter_exists()
  * test_download_counter_increments()
  * test_multiple_download_counter_increments()
  * test_download_counter_not_negative()
  * test_download_counter_set_to_zero()
  * test_download_counter_rendering()
  * test_trending_dataset()
  * test_recommended_datasets()

* mquirosq
  * test_upload_one_zip_dataset()
  * test_upload_multiple_zip_dataset()
  * test_upload_folder_zip_dataset()
  * test_upload_empty_zip_dataset()
  * test_upload_from_github()
  * test_mailhog_reacheable_from_docker()
  * test_mailhog_shows_email_sent()
  * test_mailhog_forgot_password_reset_link_works()
  * test_upload_from_github_non_existing_repo()
  * test_upload_from_github_invalid_repo()
  * test_upload_from_github_empty_entry()
  * test_connect_to_mailhog()
  * test_forgot_password_mailhog()

* grnln
  * test_view_dataset()
  * test_parse_fits_headers()
  * test_zip_upload_single_fits()
  * test_zip_upload_multiple_fits()
  * test_zip_upload_no_fits()
  * test_zip_upload_fits_in_folder()
  * test_zip_upload_fits_in_folder_repeated_name()
  * test_zip_upload_non_zip_file()
  * test_zip_upload_multiple_files_repeated_name()
  * upload_zip
  * upload_non_zip_file
  * upload_no_zip

* IMora04
  * test_github_upload_with_fits()
  * test_github_upload_without_fits()
  * test_github_upload_no_repo()
  * test_github_upload_not_existing_repo()
  * fetch_github_repo
  * fetch_non_existing_github_repo
  * fetch_no_github_repo

* LuisGomezdeTerreros
  * test_generate_json_badge_data()
  * test_badge
  * test_client_forTrending()
  * test_trending_datasets_order()
  * test_trending_datasets_limit_parameter()
  * ensure_generation_json_badge_data()

* PFerreria
  * test_parse_fits_headers()
  * test_get_image_from_fits_headers_generates_png()
  * test_get_image_from_fits_headers_invalid_file_raises()
  * test_client_for_communities()
  * test_recommendations_with_pending_communities()
  * test_recommendations_with_rejected_communities()
  * test_recommendations_combined_scoring()
  * test_recommendations_no_doi_excluded()
  * test_recommendations_empty_when_no_candidates()

## Integración con otros equipos 
* [fitshub-2](https://github.com/orgs/egc-fitshub/teams/group-1) - Esta integración ha consistido principalmente en:
  * Cada equipo realizó uno de los Work Items obligatorios: fitshub-1 implementó [Fakenodo](https://github.com/EGCETSII/uvlhub/issues/103), mientras que fitshub-2 implementó la [migración de UVLhub a Fitshub](https://github.com/EGCETSII/uvlhub/issues/104). Estos cambios tuvieron que integrarse el uno con el otro.
  * Integración de la funcionalidad de [Mailhog](https://github.com/EGCETSII/uvlhub/issues/95) (elaborada por fitshub-2) con el envío de emails de [recuperación de contraseña](https://github.com/EGCETSII/uvlhub/issues/82) (elaborado por fitshub-1).
  * Se hizo uso de las [comunidades](https://github.com/EGCETSII/uvlhub/issues/99) implementadas por fitshub-1 para los algoritmos de priorización de [Trending Datasets](https://github.com/EGCETSII/uvlhub/issues/100) y [Automatic Recommendations](https://github.com/EGCETSII/uvlhub/issues/98) de fitshub-1.

## Resumen ejecutivo (800 palabras aproximadamente)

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

Tenemos que destacar que la **colaboración con el equipo de fitshub-1** ha sido un factor clave en el desarrollo del proyecto, ya que ha impulsado a la implementación de diversas configuraciones y herramientas destinadas a asegurar la correcta integración entre ambos sistemas. En este contexto, se ha demostrado que la definición de una estrategia de ramificación (branching strategy) clara y bien estructurada permite a ambos equipos integrar sus aportaciones de forma ordenada, reduciendo significativamente la aparición de conflictos y facilitando el trabajo paralelo.

Asimismo, aunque la comunicación directa ha sido fundamental para la coordinación general entre los equipos, la adopción de un sistema de integración continua ha permitido automatizar gran parte del proceso de validación y verificación del código. Esto ha hecho posible que la integración entre ambos proyectos se realice de incluso sin una comunicación constante, aumentando la eficiencia y minimizando errores derivados de la integración manual.

## Descripción del sistema
El sistema implementado como parte del proyecto FitsHub es una plataforma colaborativa y repositorio de modelos en formato FITS (Flexible Image Transport System), diseñados para su uso en astronomía. Se trata de un fork del proyecto [UVLHub](https://github.com/EGCETSII/uvlhub), y consiste en una aplicación web desarrollada en Python, empleando el framework Flask.

Las funcionalidades principales implementadas en este proyecto son las siguientes:
- Sistema de cuentas de usuario, incluyendo autenticación de doble factor y funcionalidad de reseteo de contraseña en caso de pérdida (incluyendo email de recuperación).
- Funcionalidad de creación y gestión de datasets compuestos por archivos en formato FITS, los cuales pueden ser subidos a la aplicación tanto directamente como desde archivos ZIP o repositorios de GitHub.
- Integración con un servicio de simulación de Zenodo para poder probar la integración con el servicio sin necesidad de conectarse a la API oficial de Zenodo.
- Funcionalidad de exploración de datasets, integrando ElasticSearch para enriquecer las funcionalidades de búsqueda, y permitiendo descargar datasets, mostrando el sistema el número de descargas de cada dataset.
- Funcionalidad de creación de comunidades, permitiendo explorar datasets por comunidad, designación de "curators" para comunidades y proposición de datasets para su inclusión en comunidades.
- Funcionalidad de recomendación automática de datasets relacionados al ver un dataset, incluyendo recomendaciones por comunidad.
- Integración con Mailhog como contenedor de emails en el entorno de desarrollo.
- Funcionalidad de ranking de datasets, mostrando los más populares al usuario.
- Inclusión de una badge customizada del sistema embebible en páginas web.
- Visualización de archivos FITS mediante integración con AstroPy.

Desde el punto de vista arquitectónico, la aplicación está dividida en dos secciones:
- Backend: Construido en Python, utilizando Flask. Controla la base de datos del sistema e implementa la mayor parte de la lógica de negocio, exponiendo una API al frontend.
- Frontend: Construido empleando plantillas HTML. Define la presentación al usuario, principalmente mediante contenido estático. Implementa parte de la lógica de negocio con la que interactúa directamente el usuario.

El proyecto está compuesto por múltiples módulos, cada uno de los cuales contiene el código tanto de backend como de frontend para la sección:
- **`auth`**
- **`community`** 
- **`dataset`**
- **`elasticsearch`**
- **`explore`**
- **`fakenodo`**
- **`fitsmodel`** 
- **`hubfile`**
- **`profile`**
- **`public`**
- **`team`**
- **`webhook`**
- **`zenodo`** 

A continuación se desarrollarán las principales funcionalidades de cada módulo, así como sus interacciones.

#### `auth`
Este módulo implementa la funcionalidad necesaria para gestionar a los usuarios del sistema, así como la autenticación de los mismos.

Las principales funcionalidades implementadas por este módulo son las siguientes:
- Creación de cuentas de usuario.
- Inicio y cierre de sesión para usuarios.
- Reseteo de contraseña mediante envío de email en caso de olvido.
- Autenticación de doble factor.

Las funcionalidades de este módulo y, especialmente, su modelo de datos, son empleadas en gran parte del resto de módulos del proyecto, al constituir una funcionalidad base del mismo. 

#### `community`
Este módulo implementa las funcionalidades relacionadas con comunidades.

Las principales funcionalidades provistas por el módulo son las siguientes:
- Operaciones de gestión de comunidades (creación, borrado, vista, etc).
- Operaciones relacionadas con "curators" (designación de usuario como "curator", destitución, y vista).
- Propuesta de datasets para su inclusión en comunidades (con aprobación y rechazo de un "curator").

Las funcionalidades de este módulo son necesarias para el módulo `explore`, el cual permite filtrar datasets por comunidad, así como para el módulo `dataset`, el cual implementa recomendaciones de dataset según comunidad.

#### `dataset`
Este módulo implementa las funcionalidades relacionadas con los datasets (compuestos por uno o varios modelos FITS y metadatos asociados).

Las principales funcionalidades expuestas por el módulo son las siguientes:
- Operaciones básicas de gestión de datasets (creación, borrado, vista, etc).
- Operaciones de subida de archivos que compondrán el dataset:
  - Subida directa de archivos FITS.
  - Subida de archivos FITS desde un archivo ZIP.
  - Subida de archivos FITS almacenados en un repositorio de GitHub (siendo solo necesario aportar la URL del mismo).
- Descarga de datasets, incluyendo un contador de descargas por cada dataset.
- Generación de badges customizadas para datasets usando shields.io.
- Recomendación de datasets similares al que el usuario está visualizando, incluyendo según la comunidad.

Las funcionalidades de este módulo son empleadas por gran parte de los módulos del sistema, al contener funcionalidades base del mismo.

Este módulo emplea el modelo de datos definido en el módulo `fitsmodel`, así como funcionalidades implementadas en el módulo `fakenodo`, las cuales simulan la integración con el servicio Zenodo.
Este módulo también interactúa con el módulo `elasticsearch`, al emplear las funciones de indexado de datasets y de archivos provistas por dicho módulo.

#### `elasticsearch`
Este módulo se encarga de la integración con ElasticSearch, empleada para enriquecer las funcionalidades de búsqueda del sistema.

Las principales funcionalidades implementadas en el módulo son:
- Conexión al servicio de ElasticSearch (desplegado por separado).
- Creación de un índice de documentos.
- Añadido y borrado de documentos del índice.
- Indexado de datasets y archivos.
- Búsqueda entre los documentos del índice.

Las funcionalidades de este módulo son empleadas sobre todo por el módulo `explore` (en el cual reside la implementación de la funcionalidad de búsqueda de datasets), así como por el módulo `dataset`, como se mencionó anteriormente.

#### `explore`
Este módulo contiene las funcionalidades de exploración, incluyendo búsqueda y filtrado, de datasets.

Sus principales funcionalidades, por tanto, son:
- Búsqueda de datasets.
- Filtrado de datasets.

La funcionalidad de búsqueda hace uso de las funcionalidades implementadas en el módulo `elasticsearch` para realizar la búsqueda de datasets de forma más completa y eficiente. Las funcionalidades implementadas en este módulo no son utilizadas por el resto de módulos de la aplicación.

#### `fakenodo`
El proyecto original, el cual se forkeó para la realización de este proyecto (UVLHub), integraba el servicio Zenodo para almacenar los datasets en remoto. Sin embargo, dadas las características del proyecto FitsHub, fue dicha integración fue retirada y fue necesario integrar un servicio que simulase dicha integración sin realmente replicar el comportamiento del servicio original.

La implementación de dicho servicio reside en el módulo `fakenodo`, el cual expone las siguientes funcionalidades:
- Simulación de prueba de conexión con Zenodo.
- Simulación de creación de deposición en Zenodo.
- Simulación de subida de archivos a una deposición de Zenodo.
- Simulación de publicación de deposición de Zenodo.
- Simulación de obtención de DOI (Digital Object Identifier) desde Zenodo.

Dichas funcionalidades no realizan ninguna operación más allá de devolver una respuesta válida siguiendo el mismo formato que seguiría el servicio Zenodo.

Las funcionalidades implementadas en este módulo son empleadas en el módulo `dataset` a la hora de subir archivos a la plataforma.

#### `fitsmodel`
Este módulo implementa el modelo de datos de los modelos FITS (compuestos por uno o más archivos FITS y metadatos asociados). No expone ninguna funcionalidad.

El modelo de datos definido en este módulo se emplea en el módulo `dataset` (al estar un dataset compuesto por modelos FITS), así como en los módulos `explore` (para obtener los metadatos de un modelo FITS al filtrar) y `zenodo` (al subir archivos).

#### `hubfile`
Este módulo implementa funcionalidades de gestión de archivos FITS para la aplicación, implementando las siguientes funciones:
- Descarga de archivos FITS.
- Visualización de archivos FITS, incluyendo integración con la librería AstroPy para generar dicha visualización y mostrar el contenido textual del archivo.

Estas dos funcionalidades son invocadas en el frontend de los módulos `dataset` y `explore`, con el propósito de visualizar o descargar archivos desde las pantallas implementadas en dichos módulos.

#### `profile`
Este módulo extiende el modelo de datos implementado en el módulo `auth` para añadir a cada usuario un perfil, el cual contiene información adicional sobre el mismo e implementa las siguientes operaciones:
- Edición del perfil de usuario.
- Visualización de un resumen del perfil del usuario.

El modelo de datos de este módulo es empleado por varios de los otros módulos, al constituir parte de las funcionalidades base del sistema.

#### `public`
Este módulo implementa la pantalla a mostrar a usuarios no autenticados, la cual muestra los datasets más populares, permite buscar entre los datasets en público (los "sincronizados" con Zenodo) y visualizar ciertas estadísticas globales del sistema, así como iniciar sesión para acceder al conjunto completo de funcionalidades del mismo.

#### `team`
Este módulo implementa una pantalla que muestra las instituciones involucradas en el desarrollo de la plataforma UVLHub.

#### `webhook`
Este módulo implementa funcionalidades empleadas para desplegar el proyecto utilizando un contenedor web al llamar a un endpoint de la aplicación.

La funcionalidad de este módulo no se emplea en el proyecto.

#### `zenodo`
Este módulo aloja la integración con el servicio Zenodo. La funcionalidad implementada consiste sobre todo en llamadas directas a la API de Zenodo.

Las funcionalidades implementadas en este módulo son las siguientes:
- Prueba de conexión con Zenodo.
- Obtención y creación de deposiciones con Zenodo.
- Subida de archivos a Zenodo.
- Publicación de deposiciones en Zenodo.
- Obtención de DOI de una deposición de Zenodo.

En el caso del proyecto FitsHub, al haberse sustituido la integración con Zenodo por un módulo que simula las respuestas de la API (`fakenodo`), las llamadas a funcionalidades implementadas en este módulo han sido sustituidas por llamadas a funcionalidades del módulo `fakenodo` y, por ende, no se emplean.

### Cambios desarrollados para el proyecto
Los cambios desarrollados para el proyecto FitsHub por el grupo FitsHub-G2 son los siguientes:
- Conversión del proyecto UVLHub al proyecto FitsHub (el cambio obligatorio de implementación de FakeNodo fue realizado por el grupo FitsHub-1).
- Implementación de la funcionalidad de contador de descargas para datasets.
- Integración con Mailhog para emplearlo como contenedor de emails en el entorno de desarrollo.
- Recomendaciones automáticas de datasets (incluyendo por comunidad).
- Muestra de datasets populares en la aplicación.
- Badge embebible personalizada generada para cada dataset.
- Subida de archivos FITS desde un archivo ZIP o desde un repositorio de GitHub.

De forma adicional, se han realizado los siguientes añadidos al proyecto:
- Implementación de un sistema de visualización de archivos FITS mediante la integración con AstroPy.
- Desarrollo de un script que permita ejecutar fácilmente el proyecto en múltiples entornos.

## Visión global del proceso de desarrollo
### Entorno de desarrollo

En esta sección se describen las **tecnologías y herramientas utilizadas** durante el desarrollo de FitsHub, con el fin de proporcionar una visión general del entorno técnico en el que se ha implementado la aplicación.

Cabe destacar que, de las tecnologías mencionadas, **algunas no han sido utilizadas** directamente por el equipo de FitsHub, sino que se incluyen al formar parte del proyecto base a partir del cual se ha desarrollado la aplicación.

#### Lenguajes, frameworks y tecnologías

FitsHub se ha desarrollado utilizando **Python como lenguaje de programación** principal, concretamente la versión **3.12**. Para el desarrollo de la aplicación web se ha empleado el **framework Flask (v3.1.1)**. Además, el proyecto **integra diversas extensiones** de este framework que facilitan tareas como la autenticación de usuarios y la construcción de la API.

El **ORM** utilizado ha sido **SQLAlchemy (v2.0.30)**, que proporciona una capa de abstracción para interactuar con la base de datos de forma desacoplada, evitando la dependencia a la base de datos escogida.

Dado que la aplicación trabaja con **datos astronómicos**, se ha incorporado la librería **Astropy (v6.1.0)** al proyecto base. Esta nos permite un manejo eficiente de archivos en formato FITS. Asimismo, se ha integrado **Elasticsearch (v8.13.0)** como **motor de búsqueda** para facilitar la indexación y consulta de los datos almacenados.

Además de Python, se han utilizado **HTML5, CSS y JavaScript** para la implementación de la **interfaz web** de la aplicación.

#### Herramientas de desarrollo

Para garantizar la **reproducibilidad y portabilidad** del entorno de desarrollo, se ofrece la posibilidad de utilizar tanto virtualización con **Vagrant**, como la contenerización mediante **Docker**.

La configuración de la aplicación se gestiona a través de **variables de entorno**, utilizando **python-dotenv (v1.0.1)** para facilitar su definición en distintos entornos (desarrollo, pruebas y producción). Aunque esta sección se centra en el entorno de desarrollo, es importante señalar estas herramientas **permiten replicar el entorno de producción**, asegurando consistencia entre desarrollo y despliegue.

Asimismo, se emplean herramientas de **análisis estático y formateo** de código, como **Black (v24.4.2)**, **Flake8 (v7.0.0)** y **Ruff (v0.4.4)**, con el objetivo de mantener la calidad, legibilidad y homogeneidad del código fuente.

Además, se utiliza **Rosemary CLI**, una interfaz de línea de comandos que facilita la gestión de tareas comunes del proyecto, como la ejecución de pruebas, la gestión de la base de datos o la actualización de dependencias.

También se ha utilizado **GitHub Actions**, una plataforma de integración continua (CI) que automatiza tareas relacionadas con el desarrollo. Esta permite ejecutar pruebas, aplicar análisis estático de código, validar commits y realizar despliegues automáticos, usando las herramientas descritas en estas secciones.

#### Sistema operativo y plataforma

FitsHub es una aplicación web desarrollada bajo una **arquitectura cliente-servidor**, que permite el acceso a los usuarios **a través de un navegador**. La aplicación está diseñada para ser compatible con los principales sistemas operativos, incluyendo **Linux, macOS y Windows**, aunque se recomienda el uso de Linux para el desarrollo y despliegue, debido a su mayor compatibilidad con herramientas de contenedorización y entornos de producción.

En el caso de elegir **Windows** y **macOS**, se recomienda el uso de **Docker o Vagrant** para el desarrollo.

#### Control de versiones

El **control de versiones** del proyecto se gestiona mediante **Git**, utilizando **GitHub** como plataforma de alojamiento del repositorio y colaboración. El desarrollo sigue una estrategia basada en múltiples ramas, incluyendo una **rama principal**, **ramas de integración**, y **ramas específicas por grupo** lo que permite el trabajo paralelo de distintos equipos y una integración progresiva de los cambios.

Para los mensajes de commit se adopta la convención de **Conventional Commits**, que estandariza los mensajes de commit y mejora la trazabilidad y comprensión del historial de cambios. Esta convención se valida utilizando el plug-in **CommitLint (v17.6.7)**.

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

### Integración continua y procesos de gestión
En cuanto a la metodología de ramas, este repositorio sigue una variación del EGCFlow, considerando la integración entre los dos equipos fitshub en un único repositorio. Cada equipo cuenta con una rama trunk: `trunk-g1` y `trunk-g2`. En estas ramas se integra el trabajo de los miembros del equipo correspondiente. Adicionalmente, en la rama `integration-trunk` se integra el contenido de las ramas de los equipos. Finalmente en `main` se encuentra el código que se presenta para los milestones y las releases del proyecto. Adicionalmente se usan ramas feature-task con el formato ft/nombre y ramas bug fix con el formato bf/nombre.

En cuanto a la política de commits, los mensajes de commit han de seguir Conventional Commits. 

En cuanto a la integración continua, hay definidos cinco scripts de CI y dos scripts de CD. Cuando se hace push a `main`, `integration-trunk`, `trunk-g1` o `trunk-g2`, se ejecutan las siguientes acciones de CI: 
- Codacy CI: Realiza un análisis estático automático del proyecto.
- Conventional Commits Syntax Checker: Asegura que los mensajes de commit siguen Conventional Commits.
- Pytest: Corre los tests unitarios y de integración del proyecto.
- Python Lint: Comprueba si el nuevo código cumple el estilo del proyecto.

Adicionalmente, cuando se hace un push a main se realiza automáticamente una release del proyecto a la que se le añade una etiqueta siguiendo el versionado semántico según si el último commit del merge es fix, feat o feat con breaking change.

En cuanto a los scripts de CD, contamos con una acción que despliega el código de la aplicación a _Render_ cuando se hace push a `main`, `integration-trunk`, `trunk-g1` o `trunk-g2`. Adicionalmente, cuando se publica una nueva release del proyecto, se publica también la imagen de Docker del proyecto en _Dockerhub_.

Además, contamos con una acción de _Github_ que envía una notificación a un grupo de _Telegram_ con el resultado de cada acción una vez que estas finalizan su ejecución.

En cuanto a la gestión del cambio, para la creación de issues se han establecido una serie de plantillas dependiendo del tipo de issue. Contamos con los siguientes tipos de issue:
- Enhancement task: para nuevas mejoras.
- Documentation task: para añadir documentación.
- Incident: para solucionar bugs.
- Pipeline task: para tareas de integración continua y despliegue continuo.
- Work Item: para los distintos work items del proyecto.

Una vez creada, en el tablero de Github Projects se les asigna un estado (Pendiente, En progreso, Hecho), una responsabilidad (dependiendo del equipo al que afecta la issue) y una prioridad (alta, media o baja). Adicionalmente, asignamos un issue padre si se trata de una subtarea de un issue mayor. Finalmente, se le asigna a uno de los miembros de los equipos.

El proyecto se puede correr en local, Docker o Vagrant. Esto se puede hacer de forma sencilla usando el comando:

```
python -m run
```

Adicionalmente, el proyecto está desplegado en _Render_. La rama `main` está desplegada en producción, mientras que `trunk-g1`, `trunk-g2` e `integration-trunk` están desplegados en desarrollo.


### Ejercicio de propuesta de cambio
Como propuesta de cambio, se plantea incorporar el número de descargas como un parámetro adicional para incrementar el score de recomendación. De este modo, cuando un usuario acceda a un dataset, podrá visualizar aquellos conjuntos de datos que, además de ser similares al mismo, cuentan con mayor popularidad, es decir, mayor número de descargas.

En caso de empate entre recomendaciones, se priorizará el score calculado sin considerar las descargas. Asimismo, se habilitará un botón que permitirá al usuario alternar entre las recomendaciones basadas únicamente en la relevancia (implementación actual) y aquellas que incluyen el factor de descargas (propuesta de cambio).

#### Flujo de trabajo a seguir

##### 1. Crear la issue
Antes de empezar a ejercutar el cambio, se ha de crear una issue en el proyecto empleando una de las plantillas disponibles. En este caso, se trata de un enhancement por lo que usaremos la plantilla correspondiente.

Una vez creada, iremos al _Github Projects_ del proyecto para añadir valores para:
- Estatus: En este caso "Pendiente", ya que la tarea aún no se ha iniciado.
- Responsabilidad: En este caso "Grupo 2", ya que corresponde a nuestro equipo (fitshub-2).
- Prioridad: En este caso "Alta", ya que tendremos que realizar el cambio inmediatamente.
- Categoría: En este caso Enhancement, como comentamos anteriormente.
- Persona Asignada: En este caso todos los miembros del equipo fitshub-2, ya que todos participaremos en el cambio.
- Parent Issue: Como se trata de una modificación sobre el Work Item "Automatic Recommendations", asignaremos el issue como padre.

##### 2. Creación de rama:
Tras haber creado el issue, debemos preparar el entorno para desarrollar el cambio. Para esto crearemos una rama feature task. Abriremos la terminal y ejecutaremos los siguientes comandos:

```
  git checkout trunk-g2
  git pull
  git checkout -b ft/downloads_in_scoring
```

Una vez que la rama está creada, moveremos la tarea de "Pendiente" a "En Progreso".

##### 3. Realizar el cambio: 

Para realizar el cambio tendremos que editar los siguientes archivos del módulo `dataset`:

  * `repositories.py`: Tendremos que cambiar el método `recommended_datasets` para añadir un nuevo parámetro `mode`. Adicionalmente, añadiremos la lógica para el nuevo modo que considera las descargas para la puntuación (`score`).

```python
    def recommended_datasets(self, reference_dataset_id, limit=10, mode="noDownload"):
        ref_dataset = self.get_by_id(reference_dataset_id)
        if not ref_dataset or not ref_dataset.ds_meta_data:
            return []

        ref_tags = set()
        if ref_dataset.ds_meta_data.tags:
            ref_tags = set(tag.strip().lower() for tag in ref_dataset.ds_meta_data.tags.split(",") if tag.strip())

        ref_authors = set()
        if ref_dataset.ds_meta_data.authors:
            ref_authors = set(author.id for author in ref_dataset.ds_meta_data.authors)

        community_repo = CommunityDataSetRepository()
        ref_community_associations = community_repo.get_approved_communities_associated_to_dataset(reference_dataset_id)
        ref_communities = set(assoc.community_id for assoc in ref_community_associations)

        all_candidates = (
            self.session.query(DataSet)
            .join(DSMetaData, DataSet.ds_meta_data_id == DSMetaData.id)
            .filter(DataSet.id != reference_dataset_id)
            .filter(DSMetaData.dataset_doi.isnot(None))
            .all()
        )

        classified_datasets = []
        for dataset in all_candidates:
            score = 0.0

            if dataset.ds_meta_data and dataset.ds_meta_data.authors:
                for author in dataset.ds_meta_data.authors:
                    if author.id in ref_authors:
                        score += 1.5

            if dataset.ds_meta_data and dataset.ds_meta_data.tags:
                candidate_tags = set(tag.strip().lower() for tag in dataset.ds_meta_data.tags.split(",") if tag.strip())
                shared_tags_count = len(ref_tags & candidate_tags)
                score += shared_tags_count * 2.0

            candidate_community_associations = community_repo.get_approved_communities_associated_to_dataset(dataset.id)
            candidate_communities = set(assoc.community_id for assoc in candidate_community_associations)
            shared_communities_count = len(ref_communities & candidate_communities)
            score += shared_communities_count * 2.5

            if score > 0:
                download_count = (
                    self.session.query(func.count(DSDownloadRecord.id))
                    .filter(DSDownloadRecord.dataset_id == dataset.id)
                    .scalar()
                    or 0
                )
                if mode == "noDownload":
                    classified_datasets.append((dataset, score, download_count))
                else:
                    scoreWDownloads = score + (download_count * 0.001)
                    classified_datasets.append((dataset, scoreWDownloads, score))

        classified_datasets.sort(key=lambda x: (x[1], x[2]), reverse=True)

        return [ds for ds, _, _ in classified_datasets[:limit]]
```

  * `services.py`: Añadiremos el nuevo parámetro `mode` al servicio para poder cambiarlo:
```python
   def recommended_datasets(self, reference_dataset_id: int, limit: int = 10, mode: string = "noDownload"):
        return self.repository.recommended_datasets(reference_dataset_id=reference_dataset_id, limit=limit, mode=mode)
```

  * `routes.py`: Añadiremos la gestión del cambio del parámetro a las funciones de rutas (`subdomain_index` y `get_unsynchronized_dataset`)

Añadiremos a ambas las siguientes líneas de código:

```python
    enable_scoring = request.args.get("enable_scoring", "false")
    mode = "withDownload" if enable_scoring == "true" else "noDownload"
    recommended_datasets = dataset_service.recommended_datasets(reference_dataset_id=dataset.id, limit=5, mode=mode)
```
Las funciones tras los cambios quedarían así:
```python
@dataset_bp.route("/doi/<path:doi>/", methods=["GET"])
def subdomain_index(doi):
    # Check if the DOI is an old DOI
    new_doi = doi_mapping_service.get_new_doi(doi)
    if new_doi:
        # Redirect to the same path with the new DOI
        return redirect(url_for("dataset.subdomain_index", doi=new_doi), code=302)

    # Try to search the dataset by the provided DOI (which should already be the new one)
    ds_meta_data = dsmetadata_service.filter_by_doi(doi)

    if not ds_meta_data:
        abort(404)

    # Get dataset
    dataset = ds_meta_data.data_set

    enable_scoring = request.args.get("enable_scoring", "false")
    mode = "withDownload" if enable_scoring == "true" else "noDownload"
    recommended_datasets = dataset_service.recommended_datasets(reference_dataset_id=dataset.id, limit=5, mode=mode)

    # Save the cookie to the user's browser
    user_cookie = ds_view_record_service.create_cookie(dataset=dataset)
    resp = make_response(
        render_template(
            "dataset/view_dataset.html",
            dataset=dataset,
            recommended_datasets=recommended_datasets,
        )
    )
    resp.set_cookie("view_cookie", user_cookie)

    return resp


@dataset_bp.route("/dataset/unsynchronized/<int:dataset_id>/", methods=["GET"])
@login_required
def get_unsynchronized_dataset(dataset_id):
    # Get dataset
    dataset = dataset_service.get_unsynchronized_dataset(current_user.id, dataset_id)

    if not dataset:
        abort(404)

    enable_scoring = request.args.get("enable_scoring", "false")
    mode = "withDownload" if enable_scoring == "true" else "noDownload"
    recommended_datasets = dataset_service.recommended_datasets(reference_dataset_id=dataset.id, limit=5, mode=mode)

    return render_template(
        "dataset/view_dataset.html",
        dataset=dataset,
        recommended_datasets=recommended_datasets,
    )

```

  * `view_dataset.html`: Añadiremos un botón para poder realizar el cambio de modo desde el frontend de la aplicación.

```python
<div class="card">
            <div class="card-body mb-0 pb-0">
                <h3> Related datasets </h3>
                <div class="button mb-2">
                {% set enable_scoring = request.args.get('enable_scoring', 'false') %}
                {% set next_state = 'false' if enable_scoring == 'true' else 'true' %}
                <a href="{{ url_for(request.endpoint, enable_scoring=next_state, **request.view_args) }}"
                   style="border-radius: 5px;"
                   class="btn {{ 'btn-primary' if enable_scoring == 'true' else 'btn-outline-secondary' }} btn-sm">
                    Count downloads
                </a>
            </div>
            </div>
            <div class="card-body mt-0 pt-0 pb-3">
                {% if recommended_datasets %}
                    {% for recommendation in recommended_datasets %}
.......
```

##### 4. Testeo informal
Tras realizar los cambios, ejecutaremos la aplicación:
```
flask run
```
En la aplicación probaremos la funcionalidad de forma manual para verificar que funciona como se espera.

##### 5. Realizar commit de los cambios
Tras comprobar que la nueva funcionalidad se ejecuta como se esperaba, haremos commit de los cambios. Para esto corremos los siguientes comandos.

Para asegurarnos de que el formato es el adecuado:
```
ruff check –fix
ruff format 
```
Para realizar el commit usaremos los siguientes comandos. Para el mensaje de commit, haremos uso de conventional commits.

```
git add .
git commit -m “feat: Added toggle to consider or not downloads when scoring recommendations”
```

##### 6. Tests formales:

Tras hacer commit de la nueva funcionalidad pasaremos a probarla formalmente. Tendremos que añadir un nuevo test unitario para comprobar la nueva funcionalidad en `test_unit.py`. Para esto, primero copiaremos el test `test_recommendations_combined_scoring` para usarlo como base. Tendremos que cambiar su nombre para adaptarlo al nuevo caso que vamos a probar. Después, actualizaremos los datos y añadiremos las aserciones necesarias para probar la nueva funcionalidad:

```python
def test_recommendations_combined_scoring_with_toggle(test_client):
    """
    Test todos los factores (comunidad, tags y autores) en la puntuación.
    """
    with test_client.application.app_context():
        unique_email = f"test_{uuid.uuid4().hex[:8]}@example.com"
        user = User(email=unique_email, password="password")
        db.session.add(user)
        db.session.flush()

        profile = UserProfile(user_id=user.id, name="Test", surname="User")
        db.session.add(profile)

        community = Community(name="Download Test Community", description="Test")
        db.session.add(community)
        db.session.flush()

        ref_metadata = DSMetaData(
            title="Combined Scoring Reference",
            description="Test",
            publication_type=PublicationType.NONE,
            tags="machine learning,ai",
        )
        db.session.add(ref_metadata)
        db.session.flush()

        ref_author = Author(
            name="John Doe",
            affiliation="University",
            ds_meta_data_id=ref_metadata.id,
        )
        db.session.add(ref_author)

        ref_dataset = DataSet(user_id=user.id, ds_meta_data_id=ref_metadata.id)
        db.session.add(ref_dataset)
        db.session.flush()

        ref_assoc = CommunityDataSet(
            community_id=community.id,
            dataset_id=ref_dataset.id,
            status=CommunityDataSetStatus.ACCEPTED,
        )
        db.session.add(ref_assoc)

        candidate1_metadata = DSMetaData(
            title="All Factors Match",
            description="Test",
            publication_type=PublicationType.NONE,
            dataset_doi="10.1234/all",
            tags="machine learning,ai,deep learning",
        )
        db.session.add(candidate1_metadata)
        db.session.flush()

        candidate1_author = Author(
            name="John Doe",
            affiliation="University",
            ds_meta_data_id=candidate1_metadata.id,
        )
        db.session.add(candidate1_author)

        candidate1 = DataSet(user_id=user.id, ds_meta_data_id=candidate1_metadata.id)
        db.session.add(candidate1)
        db.session.flush()

        c1_assoc = CommunityDataSet(
            community_id=community.id,
            dataset_id=candidate1.id,
            status=CommunityDataSetStatus.ACCEPTED,
        )
        db.session.add(c1_assoc)

        candidate2_metadata = DSMetaData(
            title="Only Tags Match",
            description="Test",
            publication_type=PublicationType.NONE,
            dataset_doi="10.1234/tags",
            tags="machine learning",
        )
        db.session.add(candidate2_metadata)
        db.session.flush()

        candidate2 = DataSet(user_id=user.id, ds_meta_data_id=candidate2_metadata.id)
        db.session.add(candidate2)
        db.session.flush()

        downloads = [
            DSDownloadRecord(
                dataset_id=candidate2.id, download_date=datetime.now(timezone.utc), download_cookie=f"c_{i}"
            )
            for i in range(10001)
        ]
        db.session.add_all(downloads)
        db.session.commit()

        repo = repositories.DataSetRepository()
        recommendations = repo.recommended_datasets(ref_dataset.id, limit=10, mode="withDownload")

        assert len(recommendations) >= 2, "Should have recommendations"
        assert recommendations[0].id == candidate2.id, "Dataset matching all factors should rank highest"
```

##### 7. Ejecutar los tests
Ejecutaremos los tests unitarios haciendo uso del siguiente comando para intentar detectar posibles bugs introducidos con el cambio:
```
rosemary tests
```

Si todos los tests se ejecutan y todas las aserciones se cumplen, realizaremos otro commit con los tests:

Para asegurarnos de que el formato es el adecuado:
```
ruff check –fix
ruff format 
```
Para realizar el commit usaremos los siguientes comandos. Para el mensaje de commit, haremos uso de conventional commits.

```
git add .
git commit -m “test: Added test for dataset recommendations downloads toggle”
```

En caso de que los tests fallen o alguna aserción no se cumpla se habrá de investigar el error, diagnosticar su causa y solventarlo.

##### 8. Push
Antes de realizar el push al repositorio, correremos los tests de selenium para tratar de identificar bugs introducidos por nuestro código:
```
rosemary selenium
```
Este proceso puede tardar unos minutos. Si todos los tests pasan, iniciaremos el proceso de push. En caso contrario, trataremos de diagnosticar el error y solventarlo.

Para realizar el push se correrá el comando:
```
git push
```

##### 9. Proceso de merge

Tras la realización del cambio, lo elevaremos a las ramas correspondientes. Primero elevaremos a la rama `trunk-g2`:
```
git checkout trunk-g2
git pull
git merge ft/downloads_in_scoring
```
En caso necesario, se solventaran los conflictos causados por el merge (en el caso de la presentación del cambio no debería haber ninguno).

Tras el merge y antes de hacer el push al repositorio deberán correrse de nuevo los test de selenium en el caso de que se hayan añadido funcionalidades entre la creación de la rama y el merge.

Finalmente, realizaremos el push:
```
git push
```
Cuando el push haya finalizado, en el repositorio se correrán las siguientes acciones:
- Codacy CI: Realiza un análisis estático automático del proyecto.
- Conventional Commits Syntax Checker: Se asegura que los mensajes de commit siguen Conventional Commits, esto también se realiza en el pre-commit.
- Pytest: Ejecuta los tests unitarios y de integración del proyecto.
- Python Lint: Comprueba que el nuevo código cumple el estilo del proyecto.

Si alguna de estas acciones falla, se deberá encontrar la causa y corregirla.

Normalmente, en este paso se cambiará la tarea de "En Progreso" a "Hecho".

Tras esto, se elevará el código a `integration-trunk` siguiendo el mismo proceso. Normalmente, el código en `trunk-g2` se eleva al `integration-trunk` cuando un WI se considera terminado y testeado por completo.
```
git checkout integration-trunk
git pull
git merge trunk-g2
```
Se ejecutaran los test de selenium de nuevo y se realizará el push:
```
git push
```
Una vez más, nos aseguraremos de que todas las acciones se han ejecutado sin errores antes de continuar.

Finalmente, elevaremos el código a main. Normalmente, esto solo se realiza cuando se tiene un incremento del proyecto (para un milestone) o cuando hay que corregir un bug. Para esto:

```
git checkout main
git pull
git merge integration-trunk
```
Se ejecutaran los test de selenium de nuevo. Realizaremos un commit de merge iniciado por la palabra feat.
```
git commit -m "feat: Merge automatic dataset recommendation download toggle"
git push
```
De nuevo correran las acciones anteriores. Adicionalmente se ejecutará una acción que realizará automáticamente el versionado de la rama y creará una release del proyecto usando versionado semántico. Dado que el último commit empieza por "feat", se aumentará la major version del proyecto.

##### 10. Limpieza final:
Una vez la modificación haya sido exitosa, eliminaremos la rama de feature task:
```
git branch -d ft/downloads_in_scoring
```

### Conclusiones y trabajo futuro
El proyecto **fitshub** nos ha permitido no solo reforzar los conocimientos que ya poseíamos en desarrollo web y bases de datos, sino también adquirir nuevas herramientas relacionadas con la automatización, la integración y el despliegue de aplicaciones. Asimismo, nos ha ayudado a comprender la importancia del testing y de la colaboración entre distintos equipos de trabajo.

De cara a futuras mejoras, podemos destacar las siguientes:
* Evolución del sistema de recomendaciones: Incorporar nuevas metodologías para los sistemas de recomendación, similares a las estudiadas en la asignatura de AII (Acceso Inteligente a la Información).
* Ampliación del límite de carga de archivos FITS: Incrementar el tamaño máximo permitido para que los usuarios puedan subir y gestionar archivos de mayor tamaño.

En definitiva, consideramos que la realización de este proyecto nos ha aportado un aprendizaje muy valioso sobre la automatización, un área en la que previamente teníamos menos experiencia. Tras comprobar su utilidad, creemos que será un aspecto para incorporar en futuros proyectos siempre que se presente la oportunidad.
