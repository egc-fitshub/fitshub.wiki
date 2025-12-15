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
[Quirós Quiroga, María](https://github.com/mquirosq) | HH | 49 | 2213 | 13 | 15 | [Mailhog](https://github.com/EGCETSII/uvlhub/issues/95) | H |
[Rodríguez Narbona, Guillermo](https://github.com/grnln) | HH | 47 | 1102 | 12 | 7 | [Upload from Github or ZIP](https://github.com/EGCETSII/uvlhub/issues/70) | H |
**TOTAL** | tHH  | 209 | 7831 | 55 | 42 | 6 | H (2)/M(2)/L(2) |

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
Como propuesta de cambio se presentará la adición de la consideración de las descargas como parámetro de incremento de score de recomendación. Es decir, el usuario, al entrar a un dataset, podrá ver los datasets que más relación tienen con este y además son populares (tienen descargas). En caso de empate, se considerará el score sin descargas. Se habilitará un botón para que el usuario pueda decidir entre las recomendaciones sin descargas (implementación actual) o con ellas (propuesta de cambio).

#### Flujo de trabajo a seguir
1. Crear la issue en el kanban empleando la plantilla ENHANCEMENTS

2. Ir a Projects y añadir: Estatus (Pendiente), Responsabilidad (Grupo 2), Priorización (Alta), Categoría (Enhancement), Persona Asignada (Grupo 2 Completo), Parent Issue (WI Recommendations)


3. Creación de rama: Abrir la terminal y ejecutar los siguientes comandos:
```
  git checkout trunk-g2
  git checkout -b ft/downloads_in_scoring
```
  Movemos la tarea de Pendiente a En Progreso

4. Trabajar en los cambios: Archivos a editar (todo en módulo dataset):
  * repositories.py: Cambiar recommended_datasets (adición nuevo parámetro mode y adición lógica de suma de descargas al score)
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

  * services.py: Añadir nuevo parámetro al servicio
```python
   def recommended_datasets(self, reference_dataset_id: int, limit: int = 10):
        return self.repository.recommended_datasets(reference_dataset_id=reference_dataset_id, limit=limit, mode=mode)
```
  * routes.py: Añadir gestión del cambio del parámetro a las funciones de rutas (subdomain_index y get_unsynchronized_dataset)
Adición a ambas:
```python
    enable_scoring = request.args.get("enable_scoring", "false")
    mode = "withDownload" if enable_scoring == "true" else "noDownload"
    recommended_datasets = dataset_service.recommended_datasets(reference_dataset_id=dataset.id, limit=5, mode=mode)
```
   Funciones cambiadas:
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

  * view_dataset.html: Adición de botón para el cambio
    Botón + Lógica:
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
5. Tras los cambios, haremos un test informal para comprobar su funcionamiento y, tras comprobar que funciona, commitearemos. Para los commits en general haremos: 
```
ruff check –fix
ruff format 
git add .
git commit -m “feat: Cambio descargas en scoring”
```

6. Pasaremos ahora a los tests: Adición de nuevo test para comprobar la nueva función en test_unit.py: Copiar test test_recommendations_combined_scoring, cambiar nombre test y de community testeada y añadir descargas automáticas
```html
def test_recommendations_combined_scoring_with_toogle(test_client):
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
7. Correr los tests y commit en caso de pasar, modificaciones si no pasan y se corren de nuevo.

8. Push y mergeo de cambios:
```
git push
Mergear los cambios: 
git checkout trunk-gx
git merge ft/downloads_in_scoring
git push (subida de cambios del merge) 
```
9. Mirar las actions que se ejecutan sin problema y comentario sobre resultados.
10. Lanzar todo al proyecto principal:
```
git checkout integration-trunk
git merge trunk-gx
git push
git checkout main
git pull 
git merge integration-trunk
git push
```
11. Si el commit anterior al merge ha sido un fix: o feat:, creará automáticamente la tag y la release. Si no, creación manual.

12. Una vez todo esta lanzado correctamente, mover la tarea a Hecho y borrar la rama trabajada.


** Comentarios: ** Si dispusieramos de más tiempo:
* Correríamos los tests de Selenium antes de cada merge y que no necesitamos correr ruff al ser un merge limpio.
* En algunos pushes no se esperará a la compleción de las Actions por la duración de estas y el tiempo del que disponemos.

### Conclusiones y trabajo futuro
Se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega