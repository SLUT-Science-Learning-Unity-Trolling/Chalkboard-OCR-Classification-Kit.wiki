Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Mongo Repository

Инициализация поиска

  * [ Главная ](../../..)
  * [ Core ](../../../core/domain/models/user/)
  * [ API ](../../../api/routers/auth/)
  * [ Adapters ](../../gateways/mongo/)
  * [ Main ](../../../main/)
  * [ Container ](../../../container/)
  * [ Тесты ](../../../tests/in_work.md)
  * [ Скрипты ](../../../scripts/clean_project/)
  * [ Диаграммы ](../../../diagrams/diagrams/)

[ ](../../.. "Chalkboard OCR Classification Kit") Chalkboard OCR
Classification Kit

  * [ Главная  ](../../..)
  * Core  Core 
    * Domain  Domain 
      * Models  Models 
        * [ User  ](../../../core/domain/models/user/)
    * Services  Services 
      * [ User Service  ](../../../core/services/user_service/)
      * [ Auth Service  ](../../../core/services/auth_service/)
      * [ Security Service  ](../../../core/services/security_service/)
    * Errors  Errors 
      * [ Auth Errors  ](../../../core/errors/auth/)
      * [ User Errors  ](../../../core/errors/user/)
      * [ Security Errors  ](../../../core/errors/security/)
  * API  API 
    * Routers  Routers 
      * [ Auth  ](../../../api/routers/auth/)
      * [ User  ](../../../api/routers/user/)
      * [ Health  ](../../../api/routers/health/)
    * Schemas  Schemas 
      * [ User DTO  ](../../../api/schemas/user_dto/)
  * Adapters  Adapters 
    * Gateways  Gateways 
      * [ Mongo Gateway  ](../../gateways/mongo/)
    * Repositories  Repositories 
      * [ Abstract Repository  ](../abc_repo/)
      * Mongo Repository  [ Mongo Repository  ](./) Содержание 
        * Инициализация 
        * Методы 
          * get_one(query: dict[str, Any]) -> Optional[dict[str, Any]] 
          * get_all(query: dict[str, Any]) -> List[dict[str, Any]] 
          * add(document: dict[str, Any]) -> dict[str, Any] 
          * get_or_create(document: dict[str, Any]) -> Tuple[dict[str, Any], bool] 
          * update(query: dict[str, Any], update_data: dict[str, Any]) -> dict[str, Any] 
        * Примечания 
    * Interfaces  Interfaces 
      * [ Database Interface  ](../../interfaces/db/)
  * [ Main  ](../../../main/)
  * [ Container  ](../../../container/)
  * [ Тесты  ](../../../tests/in_work.md)
  * [ Скрипты  ](../../../scripts/clean_project/)
  * Диаграммы  Диаграммы 
    * [ Обзор  ](../../../diagrams/diagrams/)
    * [ Бизнес-логика  ](../../../diagrams/business_logic_diagram.png)
    * [ Техническая архитектура  ](../../../diagrams/tech_architecture_diagram.png)

Содержание

  * Инициализация 
  * Методы 
    * get_one(query: dict[str, Any]) -> Optional[dict[str, Any]] 
    * get_all(query: dict[str, Any]) -> List[dict[str, Any]] 
    * add(document: dict[str, Any]) -> dict[str, Any] 
    * get_or_create(document: dict[str, Any]) -> Tuple[dict[str, Any], bool] 
    * update(query: dict[str, Any], update_data: dict[str, Any]) -> dict[str, Any] 
  * Примечания 

# MongoRepo¶

`MongoRepo` — это реализация интерфейса `RepositoryInterface` для работы с
MongoDB в проекте **Chalkboard OCR Classification Kit**. Использует библиотеку
`motor` для асинхронного взаимодействия с MongoDB и `pydantic` для валидации
данных.

Info

Класс предназначен для работы с коллекцией MongoDB. Все методы возвращают
данные в формате словарей

## Инициализация¶

    
    
    from motor.motor_asyncio import AsyncIOMotorCollection
    from pydantic import BaseModel
    from app.repositories.mongo_repo import MongoRepo
    
    class MyModel(BaseModel):
        id: str
        name: str
    
    collection = AsyncIOMotorCollection(...)  # Коллекция MongoDB
    repo = MongoRepo(collection=collection, model=MyModel)
    

  * **Параметры** :
  * `collection: AsyncIOMotorCollection`: Коллекция MongoDB для работы.
  * `model: Type[BaseModel]`: Pydantic-модель для валидации данных.

## Методы¶

### `get_one(query: dict[str, Any]) -> Optional[dict[str, Any]]`¶

Ищет и возвращает один документ по заданному запросу.

  * **Параметры** :
  * `query: dict[str, Any]`: Фильтр для поиска (например, `{"id": "123"}`).
  * **Возвращает** : Словарь, соответствующий Pydantic-модели, или `None`, если документ не найден.

**Пример** :

    
    
    document = await repo.get_one({"id": "123"})
    if document:
        print(document["name"])  # Доступ к полям словаря
    

### `get_all(query: dict[str, Any]) -> List[dict[str, Any]]`¶

Возвращает список всех документов, соответствующих запросу.

  * **Параметры** :
  * `query: dict[str, Any]`: Фильтр для поиска (опционально, например, `{}` для всех документов).
  * **Возвращает** : Список словарей, соответствующих Pydantic-модели.

**Пример** :

    
    
    documents = await repo.get_all({})
    for doc in documents:
        print(doc["name"])
    

### `add(document: dict[str, Any]) -> dict[str, Any]`¶

Создаёт новый документ в коллекции.

  * **Параметры** :
  * `document: dict[str, Any]`: Данные для создания документа.
  * **Возвращает** : Словарь, соответствующий созданной Pydantic-модели.

**Пример** :

    
    
    new_doc = await repo.add({"id": "123", "name": "Example"})
    print(new_doc["id"])  # "123"
    

### `get_or_create(document: dict[str, Any]) -> Tuple[dict[str, Any], bool]`¶

Ищет документ по критериям, а если он не найден — создаёт новый.

  * **Параметры** :
  * `document: dict[str, Any]`: Данные для поиска или создания.
  * **Возвращает** : Кортеж из словаря (Pydantic-модель) и флага (`True`, если создан; `False`, если найден).

**Пример** :

    
    
    doc, created = await repo.get_or_create({"id": "123", "name": "Example"})
    print(doc["name"], created)  # "Example", True (или False, если уже существует)
    

### `update(query: dict[str, Any], update_data: dict[str, Any]) -> dict[str,
Any]`¶

Обновляет существующий документ по заданному запросу.

  * **Параметры** :
  * `query: dict[str, Any]`: Фильтр для поиска документа.
  * `update_data: dict[str, Any]`: Данные для обновления.
  * **Возвращает** : Словарь, соответствующий обновлённой Pydantic-модели.

**Пример** :

    
    
    updated_doc = await repo.update({"id": "123"}, {"name": "New Name"})
    print(updated_doc["name"])  # "New Name"
    

## Примечания¶

  * Все методы используют Pydantic для валидации данных, обеспечивая типобезопасность.
  * Метод `model_dump(exclude_unset=True)` исключает неустановленные поля при создании или обновлении.
  * Для работы требуется настроенная коллекция MongoDB через `motor.motor_asyncio`.
  * Все возвращаемые данные преобразуются в словари через `model_dump()` для соответствия интерфейсу.

Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

