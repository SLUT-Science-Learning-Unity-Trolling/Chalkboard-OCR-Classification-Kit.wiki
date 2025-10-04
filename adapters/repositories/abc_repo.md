Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Abstract Repository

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
      * Abstract Repository  [ Abstract Repository  ](./) Содержание 
        * Методы 
          * get_one(query: dict[str, Any]) -> T | None 
          * get_all(query: dict[str, Any]) -> List[T] 
          * add(entity: T) -> T 
          * get_or_create(entity: T) -> Tuple[T, bool] 
          * update(query: dict[str, Any], entity: T) -> T 
          * delete(query: dict[str, Any]) -> bool 
        * Пример использования 
      * [ Mongo Repository  ](../mongo_repo/)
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

  * Методы 
    * get_one(query: dict[str, Any]) -> T | None 
    * get_all(query: dict[str, Any]) -> List[T] 
    * add(entity: T) -> T 
    * get_or_create(entity: T) -> Tuple[T, bool] 
    * update(query: dict[str, Any], entity: T) -> T 
    * delete(query: dict[str, Any]) -> bool 
  * Пример использования 

# RepositoryInterface¶

`RepositoryInterface` — это абстрактный базовый класс с поддержкой generic-
типов, предназначенный для определения интерфейса репозиториев в проекте
**Chalkboard OCR Classification Kit**. Он задаёт контракт для работы с данными
в различных хранилищах (например, MongoDB, PostgreSQL и других).

Info

Все методы выбрасывают `NotImplementedError`, чтобы предотвратить
использование интерфейса напрямую. Реализация должна быть предоставлена в
классах-наследниках.

## Методы¶

### `get_one(query: dict[str, Any]) -> T | None`¶

Ищет и возвращает один объект по заданному запросу.

  * **Параметры** :
  * `query: dict[str, Any]`: Фильтр для поиска (например, `{"id": "123"}`).
  * **Возвращает** : Экземпляр объекта типа `T` или `None`, если ничего не найдено.
  * **Выбрасывает** : `NotImplementedError`.

### `get_all(query: dict[str, Any]) -> List[T]`¶

Возвращает список всех объектов, соответствующих запросу.

  * **Параметры** :
  * `query: dict[str, Any]`: Фильтр для поиска (опционально).
  * **Возвращает** : Список объектов типа `T`.
  * **Выбрасывает** : `NotImplementedError`.

### `add(entity: T) -> T`¶

Создаёт новый объект в хранилище.

  * **Параметры** :
  * `entity: T`: Данные для создания объекта.
  * **Возвращает** : Созданный объект типа `T`.
  * **Выбрасывает** : `NotImplementedError`.

### `get_or_create(entity: T) -> Tuple[T, bool]`¶

Ищет объект по критериям, а если он не найден — создаёт новый.

  * **Параметры** :
  * `entity: T`: Данные для поиска или создания.
  * **Возвращает** : Кортеж из объекта типа `T` и булева значения (`True`, если создан; `False`, если найден).
  * **Выбрасывает** : `NotImplementedError`.

### `update(query: dict[str, Any], entity: T) -> T`¶

Обновляет существующий объект по заданному запросу.

  * **Параметры** :
  * `query: dict[str, Any]`: Фильтр для поиска объекта.
  * `entity: T`: Данные для обновления.
  * **Возвращает** : Обновлённый объект типа `T`.
  * **Выбрасывает** : `NotImplementedError`.

### `delete(query: dict[str, Any]) -> bool`¶

Удаляет объект по заданному запросу.

  * **Параметры** :
  * `query: dict[str, Any]`: Фильтр для поиска объекта.
  * **Возвращает** : Булево значение (`True`, если объект удалён; `False`, если объект не найден).
  * **Выбрасывает** : `NotImplementedError`.

## Пример использования¶

Класс `RepositoryInterface` задаёт контракт для всех репозиториев с
использованием generic-типов. Пример наследования:

    
    
    from abc import ABC, abstractmethod
    from typing import Any, Generic, List, Tuple, TypeVar
    
    T = TypeVar("T")
    
    class RepositoryInterface(ABC, Generic[T]):
        """Абстрактный generic-интерфейс для репозиториев."""
    
        @abstractmethod
        async def get_one(self, query: dict[str, Any]) -> T | None:
            """Ищет и возвращает один объект по заданному запросу."""
            raise NotImplementedError
    
        @abstractmethod
        async def get_all(self, query: dict[str, Any]) -> List[T]:
            """Возвращает список всех объектов, соответствующих запросу."""
            raise NotImplementedError
    
        @abstractmethod
        async def add(self, entity: T) -> T:
            """Создаёт новый объект в хранилище."""
            raise NotImplementedError
    
        @abstractmethod
        async def get_or_create(self, entity: T) -> Tuple[T, bool]:
            """Ищет объект по критериям или создаёт новый.
    
            Возвращает кортеж (объект, создан ли новый).
            """
            raise NotImplementedError
    
        @abstractmethod
        async def update(self, query: dict[str, Any], entity: T) -> T:
            """Обновляет существующий объект по заданному запросу."""
            raise NotImplementedError
    
        @abstractmethod
        async def delete(self, query: dict[str, Any]) -> bool:
            """Удаляет объект по заданному запросу."""
            raise NotImplementedError
    
    class CustomRepo(RepositoryInterface[dict[str, Any]]):
        async def get_one(self, query: dict[str, Any]) -> dict[str, Any] | None:
            # Реализация поиска одного объекта
            pass
    
        async def get_all(self, query: dict[str, Any]) -> List[dict[str, Any]]:
            # Реализация поиска всех объектов
            pass
    
        async def add(self, entity: dict[str, Any]) -> dict[str, Any]:
            # Реализация создания объекта
            pass
    
        async def get_or_create(self, entity: dict[str, Any]) -> Tuple[dict[str, Any], bool]:
            # Реализация поиска или создания
            pass
    
        async def update(self, query: dict[str, Any], entity: dict[str, Any]) -> dict[str, Any]:
            # Реализация обновления объекта
            pass
    
        async def delete(self, query: dict[str, Any]) -> bool:
            # Реализация удаления объекта
            pass
    

Note

Интерфейс может быть расширен новыми методами по мере развития проекта.

Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

