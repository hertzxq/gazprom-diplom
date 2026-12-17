# Система закупок

Дипломный проект для сверки закупочных документов и подготовки отчётности. Пользователь загружает два файла, проверяет предложенные соответствия между позициями и скачивает заполненную книгу Excel.

**React · Vite · FastAPI · PostgreSQL · RapidFuzz · Tesseract · Ollama**

![Загрузка двух документов для сверки](screenshots/scr_upload.png)

## Что попробовать

| Сценарий | Как проверить результат |
| --- | --- |
| Сверка документов | Загрузите [пару демонстрационных файлов](examples/dlux/). Проверьте строки, которые система предложила сопоставить, и скачайте итоговый Excel. |
| Отчёт по закупкам у субъектов МСП | Загрузите [реестры платежей и договоров](examples/Task2/synthetic/). Проверьте исключения в предварительном своде, внесите правки и сформируйте итоговый отчёт. |
| Поиск производителей | Укажите название или характеристики товара. После завершения фоновой задачи проверьте предложенных моделью поставщиков перед экспортом. |

Подробный [разбор примеров](examples/README.md) описывает входные файлы и последовательность действий.

<details>
<summary>Результаты сопоставления позиций</summary>

![Таблица совпадений с оценками и строками для проверки](screenshots/scr_processing_results_top.png)

</details>

<details>
<summary>Итоговый свод по закупкам у субъектов МСП</summary>

![Итоговые суммы и количество договоров по категориям](screenshots/scr_task2_step3.png)

</details>

## Запуск

В корне проекта выполните команду Docker Compose.

```bash
docker compose up -d --build
```

Откройте [веб-приложение](http://localhost:3000). Для локальной демонстрации используйте логин и пароль `admin` / `admin`. [Swagger UI](http://localhost:8000/docs) доступен на порту 8000. Если он занят, задайте `BACKEND_PORT=8001` перед командой запуска и откройте [порт 8001](http://localhost:8001/docs).

Для базового сценария с XLSX модели не нужны. Для поиска производителей и дополнительной проверки неоднозначных совпадений загрузите модели в Ollama.

```bash
docker compose exec ollama ollama pull qwen2.5:1.5b
docker compose exec ollama ollama pull mistral:7b-instruct-v0.3-q4_K_M
```

## Как устроена обработка

1. [Парсер](backend/app/services/file_parser.py) читает таблицы и PDF. Для распознавания сканов [модуль OCR](backend/app/services/ocr_service.py) использует OpenCV и Tesseract.
2. [Модуль сопоставления](backend/app/services/matcher.py) сравнивает названия позиций с учётом различий в написании. Пользователь видит результат в [интерфейсе сверки](frontend/src/pages/ProcessingPage.jsx).
3. [Генератор Excel](backend/app/services/xls_generator.py) формирует выходной файл. За отдельный сценарий отчётности отвечают [классификация исключений](backend/app/services/smsp_classifier.py) и [расчёт свода](backend/app/services/smsp_summary.py).

## Проверки

Для фронтенда используйте Node.js 22. Запустите в каталоге `frontend/` команды `npm ci` и `npm run test:run`.

Для серверных тестов в каталоге `backend/` выполните следующие команды.

```bash
poetry install --no-root
poetry run pytest -m 'not integration and not llm'
```

Интеграционные тесты требуют PostgreSQL и отдельную базу. Настройки подключения описаны в [тестовых фикстурах](backend/tests/integration/conftest.py).
