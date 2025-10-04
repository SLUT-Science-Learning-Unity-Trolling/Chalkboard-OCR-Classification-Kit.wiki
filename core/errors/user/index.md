Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

User Errors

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
      * [ User Service  ](../../services/user_service/)
      * [ Auth Service  ](../../services/auth_service/)
      * [ Security Service  ](../../services/security_service/)
    * Errors  Errors 
      * [ Auth Errors  ](../auth/)
      * User Errors  [ User Errors  ](./) Содержание 
        * Класс: UserCreationError 
        * Использование 
        * Примечания 
      * [ Security Errors  ](../security/)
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

  * Класс: UserCreationError 
  * Использование 
  * Примечания 

# User Errors¶

В этом модуле собраны ошибки, связанные с работой с пользователями.  
Исключения позволяют централизованно обрабатывать ошибки и упрощают отладку.

* * *

## Класс: `UserCreationError`¶

    
    
    class UserCreationError(Exception):
        """Исключение, возникающее при ошибке создания пользователя."""
    
        def __init__(self, message: str = "Failed to create user"):
            self.message = message
            super().__init__(self.message)
    

**Описание:** Исключение выбрасывается, если при создании пользователя
возникла ошибка. Например, если репозиторий не смог сохранить пользователя в
базе данных.

**Параметры конструктора:**

  * `message (str, optional)` — сообщение об ошибке (по умолчанию `"Failed to create user"`).

* * *

## Использование¶

    
    
    from app.errors.user import UserCreationError
    
    def create_user_safe(username: str, email: str):
        try:
            # Допустим, тут вызов сервиса
            user = await service.create_user(username, email)
            return user
        except Exception:
            raise UserCreationError(f"Не удалось создать пользователя {username}")
    

* * *

## Примечания¶

  * Исключение унаследовано от стандартного `Exception`.
  * Может использоваться в сервисном или репозиторном слое для более точного контроля ошибок.

Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

