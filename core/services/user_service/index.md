Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

User Service

Инициализация поиска

  * [ Главная ](../../..)
  * [ Core ](../../domain/models/user/)
  * [ API ](../../../api/routers/auth/)
  * [ Adapters ](../../../adapters/gateways/mongo/)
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
        * [ User  ](../../domain/models/user/)
    * Services  Services 
      * User Service  [ User Service  ](./) Содержание 
        * Класс: UserService 
          * Конструктор 
          * Метод: create_user 
        * Использование 
      * [ Auth Service  ](../auth_service/)
      * [ Security Service  ](../security_service/)
    * Errors  Errors 
      * [ Auth Errors  ](../../errors/auth/)
      * [ User Errors  ](../../errors/user/)
      * [ Security Errors  ](../../errors/security/)
  * API  API 
    * Routers  Routers 
      * [ Auth  ](../../../api/routers/auth/)
      * [ User  ](../../../api/routers/user/)
      * [ Health  ](../../../api/routers/health/)
    * Schemas  Schemas 
      * [ User DTO  ](../../../api/schemas/user_dto/)
  * Adapters  Adapters 
    * Gateways  Gateways 
      * [ Mongo Gateway  ](../../../adapters/gateways/mongo/)
    * Repositories  Repositories 
      * [ Abstract Repository  ](../../../adapters/repositories/abc_repo/)
      * [ Mongo Repository  ](../../../adapters/repositories/mongo_repo/)
    * Interfaces  Interfaces 
      * [ Database Interface  ](../../../adapters/interfaces/db/)
  * [ Main  ](../../../main/)
  * [ Container  ](../../../container/)
  * [ Тесты  ](../../../tests/in_work.md)
  * [ Скрипты  ](../../../scripts/clean_project/)
  * Диаграммы  Диаграммы 
    * [ Обзор  ](../../../diagrams/diagrams/)
    * [ Бизнес-логика  ](../../../diagrams/business_logic_diagram.png)
    * [ Техническая архитектура  ](../../../diagrams/tech_architecture_diagram.png)

Содержание

  * Класс: UserService 
    * Конструктор 
    * Метод: create_user 
  * Использование 

# UserService¶

Сервис для работы с пользователями. Отвечает за бизнес-логику, связанную с
созданием и управлением сущностью `User`.

* * *

## Класс: `UserService`¶

    
    
    from app.core.models.user import User
    from app.infrastructure.repositories.__abc_repo__ import RepositoryInterface
    

### Конструктор¶

    
    
    UserService(repository: RepositoryInterface) -> None
    

**Описание:** Инициализирует сервис с переданным репозиторием пользователей.
Использует абстрактный интерфейс `RepositoryInterface`, что позволяет легко
подменять реализацию (например, MongoDB, PostgreSQL или In-Memory).

**Параметры:**

  * `repository (RepositoryInterface)` — реализация интерфейса репозитория.

* * *

### Метод: `create_user`¶

    
    
    async def create_user(self, username: str, email: str) -> User
    

**Описание:** Создаёт нового пользователя и сохраняет его в репозиторий.

**Параметры:**

  * `username (str)` — имя пользователя.
  * `email (str)` — email пользователя.

**Возвращает:**

  * `User` — созданный объект пользователя.

**Исключения:**

  * `ValueError` — если пользователь не был создан (репозиторий вернул `None`).

* * *

## Использование¶

    
    
    from app.core.services.user_service import UserService
    from app.infrastructure.repositories.user_repo import UserRepository
    
    repo = UserRepository()
    service = UserService(repo)
    
    user = await service.create_user("ivan", "ivan@example.com")
    print(user.username)  # ivan
    

Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

