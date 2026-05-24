# Решение задания «Many-to-many связи»

В решении добавлены:

- модель `Tag` для тематических разделов;
- модель `Scope` как промежуточная таблица между `Article` и `Tag`;
- поле `is_main` в `Scope`, чтобы отмечать основной раздел статьи;
- связь `Article.tags` через `through='Scope'`;
- `related_name='scopes'`, чтобы шаблон мог работать через `article.scopes.all`;
- сортировка разделов: сначала основной, затем остальные по алфавиту;
- inline-редактирование разделов статьи в админке;
- проверка в админке: у статьи должен быть ровно один основной раздел;
- вывод статей во view через `object_list`.

## Запуск

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata articles.json
python manage.py createsuperuser
python manage.py runserver
```

По умолчанию проект использует PostgreSQL с базой `netology_m2m_relations`, как в исходном шаблоне задания.
Если нужен быстрый запуск без PostgreSQL, в `website/settings.py` можно заменить блок `DATABASES` на SQLite.
