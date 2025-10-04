Перейти к содержанию

[ ](../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Скрипты

Инициализация поиска

  * [ Главная ](../..)
  * [ Core ](../../core/domain/models/user/)
  * [ API ](../../api/routers/auth/)
  * [ Adapters ](../../adapters/gateways/mongo/)
  * [ Main ](../../main/)
  * [ Container ](../../container/)
  * [ Тесты ](../../tests/in_work.md)
  * [ Скрипты ](./)
  * [ Диаграммы ](../../diagrams/diagrams/)

[ ](../.. "Chalkboard OCR Classification Kit") Chalkboard OCR Classification
Kit

  * [ Главная  ](../..)
  * Core  Core 
    * Domain  Domain 
      * Models  Models 
        * [ User  ](../../core/domain/models/user/)
    * Services  Services 
      * [ User Service  ](../../core/services/user_service/)
      * [ Auth Service  ](../../core/services/auth_service/)
      * [ Security Service  ](../../core/services/security_service/)
    * Errors  Errors 
      * [ Auth Errors  ](../../core/errors/auth/)
      * [ User Errors  ](../../core/errors/user/)
      * [ Security Errors  ](../../core/errors/security/)
  * API  API 
    * Routers  Routers 
      * [ Auth  ](../../api/routers/auth/)
      * [ User  ](../../api/routers/user/)
      * [ Health  ](../../api/routers/health/)
    * Schemas  Schemas 
      * [ User DTO  ](../../api/schemas/user_dto/)
  * Adapters  Adapters 
    * Gateways  Gateways 
      * [ Mongo Gateway  ](../../adapters/gateways/mongo/)
    * Repositories  Repositories 
      * [ Abstract Repository  ](../../adapters/repositories/abc_repo/)
      * [ Mongo Repository  ](../../adapters/repositories/mongo_repo/)
    * Interfaces  Interfaces 
      * [ Database Interface  ](../../adapters/interfaces/db/)
  * [ Main  ](../../main/)
  * [ Container  ](../../container/)
  * [ Тесты  ](../../tests/in_work.md)
  * Скрипты  [ Скрипты  ](./) Содержание 
    * Использование 
    * Что удаляет 
    * Реализация 
    * Пример вывода 
    * Примечания 
  * Диаграммы  Диаграммы 
    * [ Обзор  ](../../diagrams/diagrams/)
    * [ Бизнес-логика  ](../../diagrams/business_logic_diagram.png)
    * [ Техническая архитектура  ](../../diagrams/tech_architecture_diagram.png)

Содержание

  * Использование 
  * Что удаляет 
  * Реализация 
  * Пример вывода 
  * Примечания 

# Скрипт: `clean_project.sh`¶

Скрипт предназначен для очистки мусора в Python-проекте.  
Удаляет временные файлы, кэш и артефакты сборки, чтобы поддерживать проект в
чистоте.

* * *

## Использование¶

    
    
    # Удалить весь мусор
    ./scripts/clean_project.sh
    
    # Dry-run: показать, что будет удалено, но не удалять файлы
    ./scripts/clean_project.sh -n
    

**Параметры:**

  * `-n` или `--dry-run` — режим показа, скрипт выводит, что будет удалено, но не удаляет файлы.

* * *

## Что удаляет¶

Скрипт ищет и удаляет следующие типы файлов и папок:

  * `__pycache__` — кэш компиляции Python
  * `.mypy_cache` — кэш `mypy`
  * `.pytest_cache` — кэш `pytest`
  * `.ruff_cache` — кэш `ruff`
  * `.cache` — общий кэш
  * `build/`, `dist/` — артефакты сборки
  * `*.egg-info`, `pip-wheel-metadata` — артефакты установки пакетов
  * `.venv`, `venv` — виртуальные окружения
  * `.ipynb_checkpoints` — контрольные точки Jupyter
  * `.DS_Store` — файлы macOS
  * `.coverage`, `htmlcov` — файлы покрытия тестов
  * `.tox`, `.eggs` — артефакты тестирования и пакетов
  * `*.pyc` — скомпилированные Python-файлы
  * `.benchmarks` — данные для бенчмарков

**Примечание:** Файлы `.env` не удаляются даже при совпадении с паттерном.

* * *

## Реализация¶

Скрипт использует следующие конструкции:

  * `set -euo pipefail` — строгий режим для обработки ошибок
  * Определение корня проекта:

`bash ROOT_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )/.." && pwd )"` *
Перебор целевых паттернов и рекурсивный поиск через `find` * Функция
`remove_item()`:

  * Удаляет элемент или выводит его путь в режиме dry-run

* * *

## Пример вывода¶

    
    
    >>> Очистка мусора в Python-проекте
    (режим dry-run: только показываю, что будет удалено)
    __pycache__/app/core/models
    .mypy_cache
    .pytest_cache
    >>> Готово!
    

* * *

## Примечания¶

  * Скрипт безопасно использовать в любом проекте Python, но внимательно проверяйте dry-run перед удалением.
  * Можно расширять список `TARGETS` для удаления специфичных временных файлов проекта.

Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

