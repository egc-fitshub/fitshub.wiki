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
[Ferrería Hijón, Pablo](https://github.com/PFerreria) | HH | 39 | 2710 | 9 | 6 | [Automatic Recommendations](https://github.com/EGCETSII/uvlhub/issues/98) | M |
[Gómez de Terreros Oramas, Luis](https://github.com/LuisGomezdeTerreros) | HH | 16 | 469 | 6 | 2 | [Embeddable badges](https://github.com/EGCETSII/uvlhub/issues/102) | L |
[Herrera Urbano, Daniel](https://github.com/daniherurb) | HH | 33 | 462 | 8 | 8 | [Download counter](https://github.com/EGCETSII/uvlhub/issues/105) | L |
[Mora Pérez, Ignacio](https://github.com/IMora04) | HH | 25 | 875 | 7 | 4 | [Trending Datasets](https://github.com/EGCETSII/uvlhub/issues/100) | M |
[Quirós Quiroga, María](https://github.com/mquirosq) | HH | 49 | 2213 | 15 | 9 | [Mailhog](https://github.com/EGCETSII/uvlhub/issues/95) | H |
[Rodríguez Narbona, Guillermo](https://github.com/grnln) | HH | 47 | 1102 | 12 | 7 | [Upload from Github or ZIP](https://github.com/EGCETSII/uvlhub/issues/70) | H |
**TOTAL** | tHH  | 209 | 7831 | 57 | 36 | 6 | H (2)/M(2)/L(2) |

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
  * test_mailhog_via_compose()
  * test_web_sends_mail()
  * test_upload_one_zip_dataset()
  * test_upload_multiple_zip_dataset()
  * test_upload_folder_zip_dataset():
  * test_upload_empty_zip_dataset()
  * test_upload_from_github()
  * test_mailhog_reacheable_from_docker_1()
  * test_mailhog_shows_email_sent_1()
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
  * pload_no_zip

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
Se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto. 
### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega