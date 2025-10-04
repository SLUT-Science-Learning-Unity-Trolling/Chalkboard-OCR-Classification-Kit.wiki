Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Database Interface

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
      * [ Abstract Repository  ](../../repositories/abc_repo/)
      * [ Mongo Repository  ](../../repositories/mongo_repo/)
    * Interfaces  Interfaces 
      * Database Interface  [ Database Interface  ](./) Содержание 
        * db 
          * Classes 
            * DBGatewayInterface 
              * Functions 
                * get_connection 
  * [ Main  ](../../../main/)
  * [ Container  ](../../../container/)
  * [ Тесты  ](../../../tests/in_work.md)
  * [ Скрипты  ](../../../scripts/clean_project/)
  * Диаграммы  Диаграммы 
    * [ Обзор  ](../../../diagrams/diagrams/)
    * [ Бизнес-логика  ](../../../diagrams/business_logic_diagram.png)
    * [ Техническая архитектура  ](../../../diagrams/tech_architecture_diagram.png)

Содержание

  * db 
    * Classes 
      * DBGatewayInterface 
        * Functions 
          * get_connection 

# DB Interface¶

##  `app.adapters.interfaces.db` ¶

### Classes¶

####  `DBGatewayInterface` ¶

Bases: `ABC`

Гейтвей для подключения к базе данных.

##### Functions¶

######  `get_connection(**kwargs)` `abstractmethod` ¶

Получение или создание коннекшена.

Source code in `app/adapters/interfaces/db.py`

    
    
     8
     9
    10
    11

|

    
    
    @abstractmethod
    def get_connection(self, **kwargs: dict[str, Any]) -> Any:
        """Получение или создание коннекшена."""
        raise NotImplementedError
      
  
---|---  
  
Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

