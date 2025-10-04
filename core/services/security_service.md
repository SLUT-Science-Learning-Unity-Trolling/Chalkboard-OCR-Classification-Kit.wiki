Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Security Service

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
      * [ User Service  ](../user_service/)
      * [ Auth Service  ](../auth_service/)
      * Security Service  [ Security Service  ](./) Содержание 
        * security_service 
          * Classes 
            * SecurityService 
              * Functions 
                * deserialize_hash 
                * hash_password 
                * serialize_hash 
                * verify_hash 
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

  * security_service 
    * Classes 
      * SecurityService 
        * Functions 
          * deserialize_hash 
          * hash_password 
          * serialize_hash 
          * verify_hash 

# Security Service¶

##  `app.core.services.security_service` ¶

### Classes¶

####  `SecurityService` ¶

Секьюрити сервис для работы с сессиями и т.п.

##### Functions¶

######  `deserialize_hash(data)` ¶

Функция десериализации хэша пароля.

Source code in `app/core/services/security_service.py`

    
    
    15
    16
    17

|

    
    
    def deserialize_hash(self, data: str) -> tuple[str, str]:
        """Функция десериализации хэша пароля."""
        return utils.deserialize_hash(data)
      
  
---|---  
  
######  `hash_password(password)` ¶

Функция хэширования пароля.

Source code in `app/core/services/security_service.py`

    
    
    7
    8
    9

|

    
    
    def hash_password(self, password: str) -> tuple[str, str]:
        """Функция хэширования пароля."""
        return utils.hash_password(password, salt_size=36)
      
  
---|---  
  
######  `serialize_hash(salt, hash_)` ¶

Функция сериализации хэша пароля.

Source code in `app/core/services/security_service.py`

    
    
    11
    12
    13

|

    
    
    def serialize_hash(self, salt: str, hash_: str) -> str:
        """Функция сериализации хэша пароля."""
        return utils.serialize_hash(salt, hash_)
      
  
---|---  
  
######  `verify_hash(password, salt, hash_)` ¶

Функция проверки хэша пароля.

Source code in `app/core/services/security_service.py`

    
    
    19
    20
    21

|

    
    
    def verify_hash(self, password: str, salt: str, hash_: str) -> bool:
        """Функция проверки хэша пароля."""
        return utils.check_password(password, hash_, salt)
      
  
---|---  
  
Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

