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

## Ejercicio de propuesta de cambio

Nuestra propuesta de cambio es añadir dos nuevos campos en el perfil de un usuario para mostrar más información relevante. Los campos que añadiremos serán:

* **Rol del usuario**, ya que hemos realizado el WI [[Work Item- Admin Roles](https://github.com/egc-fitshub/fitshub/issues/14)](https://github.com/egc-fitshub/fitshub/issues/14).
* **Estado de la autenticación en dos pasos (2FA)**, ya que realizamos el WI [[Work Item- Two-factor authentication (2FA)](https://github.com/egc-fitshub/fitshub/issues/9)](https://github.com/egc-fitshub/fitshub/issues/9).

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

* Modificaremos `summary.html`, para reflejar los cambios que hemos realizado, en concreto queremos que muestre:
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

* Modificaremos el **test de interfaz de profile** necesario para que se ajuste al nuevo número de parámetros.
* Ejecutaremos los tests con:

```bash
rosemary selenium profile
```

Luego, realizamos un commit de los tests y subimos los cambios al repositorio remoto:

```bash
git push
```

---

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
git branch -d ft/enhance_profile_summary
```
## Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega