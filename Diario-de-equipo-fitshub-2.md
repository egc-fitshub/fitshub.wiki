# fitshub-2

* Grupo 2
* Curso escolar: 2025/2026
* Asignatura: Evolución y gestión de la configuración

## Miembros del grupo (en orden alfabético según apellido): 
* [Ferrería Hijón, Pablo](https://github.com/PFerreria)
* [Gómez de Terreros Oramas, Luis](https://github.com/LuisGomezdeTerreros)
* [Herrera Urbano, Daniel](https://github.com/daniherurb)
* [Mora Pérez, Ignacio](https://github.com/IMora04)
* [Quirós Quiroga, María](https://github.com/mquirosq)
* [Rodríguez Narbona, Guillermo](https://github.com/grnln)

# Resumen de total de reuniones empleadas en el equipo
* Total de reuniones: 5
* Total de reuniones presenciales: 1
* Total de reuniones virtuales: 4
* Total de tiempo empleado en reuniones presenciales: 1 hora
* Total de tiempo empleado en reuniones virtuales: 1.45 (la común)

# Actas de acuerdos de las reuniones en las que se tomaron decisiones importantes
## ACTA 2025-01
* **Asistentes:** todos los integrantes de los equipos fitshub-1 y fitshub-2.
* **Acuerdos tomados:**
  * **Acuerdo 2025-01-01:** Los equipos fitshub-1 y fitshub-2 se comprometen a trabajar juntos en este proyecto.
  * **Acuerdo 2025-01-02:** Se hará un fork de `uvlhub`, reemplazando los feature models por archivos `.fits`, dando lugar al proyecto `fitshub`.
  * **Acuerdo 2025-01-03:** Los equipos trabajarán de manera colaborativa, utilizando las técnicas y herramientas para conseguir una participación equitativa de todos los miembros.
  * **Acuerdo 2025-01-04:** Se buscará alcanzar la máxima calificación posible, asegurando que el proyecto cumpla con los criterios establecidos.
  * **Acuerdo 2025-01-05:** Se establecerán medios de comunicación y apoyo entre los equipos, incluyendo una comunidad de *WhatsApp* y un grupo de *Discord*, definiendo límites claros para evitar interferencias en el trabajo de cada equipo.
  * **Acuerdo 2025-01-06:** Aquellos miembros que no participen en el proyecto, ya sea con aportes al proyecto en sí o falta de comunicación con alguno de los otros miembros, de forma injustificada (sin previa notificación a otros miembros) durante 48 horas pasarán a considerarse “miembros inactivos”.
  * **Acuerdo 2025-01-07:** Ambos equipos trabajarán juntos y, si hubiera conflictos de opinión, ambos grupos se sentarán a discutir para buscar un acuerdo y compartir diferentes puntos de vista. Si esta discusión se extendiese en exceso sin llegar a ningún tipo de acuerdo, el vínculo entre los equipos se disolverá y los dos grupos continuarán con el proyecto por separado.
  * **Acuerdo 2025-01-08:** Aquel miembro cuyo trabajo comprometa al trabajo del resto de miembros o al proyecto en general en términos de calidad será informado de los problemas detectados para su pronta resolución. La calidad del trabajo será estudiada cuando alguno de los miembros detecte un problema en el mismo trabajo y se someterá a voto si este afecta al trabajo o no. Pasará a ser considerado problemático cuando en la votación más de tres miembros consideren que afecta al trabajo. Una vez parte del trabajo pase a esta fase, el miembro encargado deberá tratar de resolverlo. En caso de negarse a resolverlo o no tratar resolverlo de forma activa en un plazo de 72 horas, este miembro será considerado “inactivo” y su trabajo será repartido entre los miembros restantes.
  * **Acuerdo 2025-01-09:** Se notificará al tutor del proyecto sobre aquellos miembros que pasen al estado de inactivos, para que este tome las medidas que considere oportunas.
  * **Acuerdo 2025-01-10:** Para evitar conflictos durante el desarrollo de las actividades, se informará a todos los miembros de la finalización de cada tarea y, a partir de ese punto, aquellos que no estaban trabajando ya en ella podrán aportar sugerencias y cambios sobre la misma. Todos aquellos miembros que trabajen en una misma tarea podrán y deberán trabajar simultáneamente, de forma que se eviten retrasos, por lo que la regla anterior no aplica de la misma forma.
  * **Acuerdo 2025-01-11:** Se asignará un valor de implicación a cada miembro del equipo de proyecto. Inicialmente, todos los miembros contarán con un valor de implicación de 10 puntos. Durante el desarrollo del proyecto, este valor no será modificado, siempre y cuando todos los miembros trabajen de manera adecuada y según los acuerdos establecidos previamente. En el caso de detectar problemas relativos a la insuficiente implicación en el proyecto de algún miembro del equipo, se procederá a reducir en 1 punto su valor de implicación. Se considerará un valor inferior al 5 problemático y una situación que necesitaría solución inmediata e inferior al 4, inaceptable y supondría la notificación de lo ocurrido al coordinador para que este tome las medidas pertinentes.
  * **Acuerdo 2025-01-12:** La estrategia de ramas seguirá una variación de EGCFlow: Se hará una rama `trunk` para cada equipo (`trunk-g1`, `trunk-g2`), adicionalmente se hará una rama `integration-trunk` para integrar el trabajo de ambos equipos antes de subirlo a `main`.
  * **Acuerdo 2025-01-13:** En cuanto a la estrategia de ramas, la rama `main` solo se usará para el código correspodiente a las entregas.
  * **Acuerdo 2025-01-14:** Se hará uso de Conventional Commits para los mensajes de commit.
  * **Acuerdo 2025-01-15:** Se hará uso del Versionado Semántico para la rama `main`.
  * **Acuerdo 2025-01-16:** Se desplegarán las ramas `integration-trunk`, `trunk-g1` y `trunk-f2` en configuración de desarrollo y la rama `main` en configuración de producción.
  * **Acuerdo 2025-01-17:** Los desplieguen se harán con _Render_ y _Filess_ como se ha visto en las práctica.
  * **Acuerdo 2025-01-18:** Se hará un workflow de _Github Actions_ para automatizar el despliegue de las ramas cuando se hace *push* a cualquiera de las ramas mencionadas.
  * **Acuerdo 2025-01-19:** Se configurará un workflow de *GitHub Actions* para ejecutar los tests unitarios y de integración al hacer *push* a `main`, `integration-trunk`, `trunk-g1` o `trunk-g2`.
  * **Acuerdo 2025-01-20:** Se creará un workflow de *GitHub Actions* para ejecutar un linter al hacer *push* a `main`, `integration-trunk`, `trunk-g1` o `trunk-g2`.
  * **Acuerdo 2025-01-21:** Se implementará un workflow de *GitHub Actions* para generar automáticamente un *tag* y una *release* con notas, siguiendo el versionado semántico, al hacer *push* a `main`.
  * **Acuerdo 2025-01-22:** Se definirá un workflow en *GitHub Actions* para ejecutar Codacy automáticamente ante cualquier *push* a las ramas `main`, `integration-trunk`, `trunk-g1` o `trunk-g2`.


## ACTA 2025-02
* **Asistentes:** todos los integrantes del equipo fitshub-2.
* **Acuerdos tomados**:
  * **Acuerdo 2025-02-01:** Se realizarán los WIs [download counter](https://github.com/EGCETSII/uvlhub/issues/105), [embeddable badge](https://github.com/EGCETSII/uvlhub/issues/102), [trending datasets](https://github.com/EGCETSII/uvlhub/issues/100), [automatic recommendations](https://github.com/EGCETSII/uvlhub/issues/98), [mailhog](https://github.com/EGCETSII/uvlhub/issues/95) y [upload from Github or ZIP](https://github.com/EGCETSII/uvlhub/issues/70).
  * **Acuerdo 2025-02-02:** El responsable del WI [download counter](https://github.com/EGCETSII/uvlhub/issues/105) será Daniel Herrera.
  * **Acuerdo 2025-02-03:** El responsable del WI [embeddable badge](https://github.com/EGCETSII/uvlhub/issues/102) será Luis Gómez de Terreros.
  * **Acuerdo 2025-02-04:** El responsable del WI [trending datasets](https://github.com/EGCETSII/uvlhub/issues/100) será Ignacio Mora.
  * **Acuerdo 2025-02-05:** El responsable del WI [automatic recommendations](https://github.com/EGCETSII/uvlhub/issues/98) será Pablo Ferrería.
  * **Acuerdo 2025-02-06:** El responsable del WI [mailhog](https://github.com/EGCETSII/uvlhub/issues/95) será María Quirós.
  * **Acuerdo 2025-02-07:** El responsable del WI [upload from Github or ZIP](https://github.com/EGCETSII/uvlhub/issues/70) será Guillermo Rodríguez.

## ACTA 2025-03
* **Asistentes:** todos los integrantes del equipo fitshub-2.
* **Acuerdos tomados**:
  * **Acuerdo 2025-03-01:** redacción del acuerdo
  * ..
  * **Acuerdo 2025-03-NN:** redacción del acuerdo