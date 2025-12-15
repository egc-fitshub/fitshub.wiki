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

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item| Dificultad
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |  ------------- | 
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
[Apellidos, nombre](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | II | Descripción breve | H/M/L |
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve | H (X)/M(Y)/L(Z) |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto
  * Dificultad: señalar el grado de dificultad en cada caso. Además, en los totales, poner cuántos se han hecho de cada grado de dificultad entre paréntesis. 

## Integración con otros equipos
Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración: 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
* [Nombre-del-equipo](https://github.com/nombredeusuariodegithub): breve descripción de la integración 
## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. 
## Descripción del sistema (1.500 palabras aproximadamente)
Se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto. 
## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción. Los detalles de cómo hacer el cambio vendrán en el apartado correspondiente. 
### Entorno de desarrollo (800 palabras aproximadamente)
Debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí. 
### Ejercicio de propuesta de cambio

Ejercicio de propuesta de cambio

Nuestra propuesta de cambio es añadir dos nuevos campos en el perfil de un usuario para mostrar más información que es relevante. Los campos que añadiremos serán el rol del usuario, (ya que hemos realizado el WI [Work Item- Admin Roles](https://github.com/egc-fitshub/fitshub/issues/14))y si el usuario tiene activada la autenticación en dos pasos (ya que realizamos el WI [Work Item- Two-factor authentication (2FA)](https://github.com/egc-fitshub/fitshub/issues/9).

Para ello, vamos a seguir los pasos que hemos seguido durante todo el proyecto:

Primero crearemos la issue en el kanban de seguimiento y seleccionaremos la plantilla de 
ENHANCEMENTS. En dicha plantilla, añadiremos a la issue el estado, la responsabilidad, la priorización, la categoría, la persona asignada. Destacar que en este caso,debido al alcance de la issue no tiene Parent issue.

Segundo, abriremos un terminal en el directorio del proyecto en el cual empezaremos a aplicar los siguientes comandos:
 
Comprobar en qué rama estamos
git branch
En caso de no estar en la rama trunk-g1 aplicaremos el siguiente comando 
-git checkout trunk-g1

Para crear nuestra nueva rama, aplicaremos el comando

-git checkout -b “ft/enhance_profile_summary”

Luego, en el tablero kanban, moveremos la issue al estado “En progreso”

A partir de este punto, vamos a empezar con los cambios. Primero, en la parte de backend, debemos añadir en el apartado de rutas una nueva variable que registrara el estado del 2FA. Luego, la añadiremos a los valores que la ruta envía al frontend. 

Por otro lado, con respecto al frontend, añadiremos dos líneas, una por cada nuevo campo para que se muestran ( no se debe realizar nada extra para el campo del rol ya que actualmente, ya se pasa el perfil completo del usuario)

Ahora, pondremos a funcionar el proyecto y comprobaremos que todo funciona viendo los dos nuevos campos. El siguiente paso, es aplicar los comandos para ayudarnos con el formato y estilo del código.  
- ruff check –fix
- ruff format

Justo después, procederemos a hacer el commit a la rama ejecutando lo siguiente 
-git add .
-git commit -m “mensaje (debe seguir conventional commits”

Después de esto, modificaremos el test de profile necesario para que se ajuste a el nuevo número de parámetros. Luego los ejecutamos con el comando 
-rosemary test profile

Ahora realizamos un commit de los tests y lo insertamos en el proyecto remoto con 
-git push

Finalmente, nos queda solo mergear los cambios hasta main por lo que realizaremos la siguiente secuencia de comandos para ir de rama en rama siguiendo el esquema de ramas:
-git checkout trunk-g1
-git merge ft/
-git push

En este punto, tenemos que comprobar que todas las github actions pasan correctamente y podremos marcar la tarea como hecho. Una vez ocurra esto, podemos continuar con la siguiente secuencia:
-git checkout integration-trunk
-git merge trunk-g1
-git push
(se vuelven a ejecutar las actions)
-git checkout main 
-git merge integration-trunk
-git push

Finalmente, después de la modificación haya sido exitosa, tendremos que borrar la rama ft/ enhance_profile_summary 
### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega