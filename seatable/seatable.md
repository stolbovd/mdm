# Установка Seatable

- [Docker Desktop](https://docs.docker.com/desktop/)
- [Seatable](https://hub.docker.com/r/seatable/seatable-developer)
- [Переменные окружения Seatbale](https://admin.seatable.com/configuration/environment-variables/)

```bash
docker-compose up -d
docker-compose down
```

Добавьте CSRF_TRUSTED_ORIGINS (с Django 4 это стало важно)

Внутри контейнера SeaTable отредактируйте /shared/seatable/conf/dtable_web_settings.py и добавьте ровно ваш публичный URL (без завершающего «/», с протоколом):

```python
CSRF_TRUSTED_ORIGINS = ["http://localhost:8044"]
```


```http request
###
GET http://localhost:8044/api/v2.1/dtable/app-access-token/?exp=3d
Accept: application/json
Authorization: Bearer khgkjhvjhvbjkbkb

###
GET http://localhost:8044/api-gateway/api/v2/dtables/2637eb6e-8d11-4588-86af-159eb332f45f/metadata/
Accept: application/json
Authorization: Bearer rejvoberkbve

###
GET http://localhost:8044/api-gateway/api/v2/dtables/2637eb6e-8d11-4588-86af-159eb332f45f/rows/?table_name=ИСИТ
Accept: application/json
Authorization: Bearer rejvoberkbve
###
POST http://localhost:8044/api-gateway/api/v2/dtables/43a3dfa8-530f-47be-a93d-1b66d3c4c7c6/links
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXV

{
"table_id": "iaXz",
"other_table_id": "vXk7",
"link_id": "79Pn",
"other_rows_ids_map": {
"G4uOS_HlS62BOu-00fnX5A": ["PNR5E2KHRJ2e7apd3khWnQ"]
}
}
```