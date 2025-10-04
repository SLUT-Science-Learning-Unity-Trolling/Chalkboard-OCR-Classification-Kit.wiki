Перейти к содержанию

[ ](.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Container

Инициализация поиска

  * [ Главная ](..)
  * [ Core ](../core/domain/models/user/)
  * [ API ](../api/routers/auth/)
  * [ Adapters ](../adapters/gateways/mongo/)
  * [ Main ](../main/)
  * [ Container ](./)
  * [ Тесты ](../tests/in_work.md)
  * [ Скрипты ](../scripts/clean_project/)
  * [ Диаграммы ](../diagrams/diagrams/)

[ ](.. "Chalkboard OCR Classification Kit") Chalkboard OCR Classification Kit

  * [ Главная  ](..)
  * Core  Core 
    * Domain  Domain 
      * Models  Models 
        * [ User  ](../core/domain/models/user/)
    * Services  Services 
      * [ User Service  ](../core/services/user_service/)
      * [ Auth Service  ](../core/services/auth_service/)
      * [ Security Service  ](../core/services/security_service/)
    * Errors  Errors 
      * [ Auth Errors  ](../core/errors/auth/)
      * [ User Errors  ](../core/errors/user/)
      * [ Security Errors  ](../core/errors/security/)
  * API  API 
    * Routers  Routers 
      * [ Auth  ](../api/routers/auth/)
      * [ User  ](../api/routers/user/)
      * [ Health  ](../api/routers/health/)
    * Schemas  Schemas 
      * [ User DTO  ](../api/schemas/user_dto/)
  * Adapters  Adapters 
    * Gateways  Gateways 
      * [ Mongo Gateway  ](../adapters/gateways/mongo/)
    * Repositories  Repositories 
      * [ Abstract Repository  ](../adapters/repositories/abc_repo/)
      * [ Mongo Repository  ](../adapters/repositories/mongo_repo/)
    * Interfaces  Interfaces 
      * [ Database Interface  ](../adapters/interfaces/db/)
  * [ Main  ](../main/)
  * Container  [ Container  ](./) Содержание 
    * container 
      * Classes 
      * Functions 
        * build_container 
  * [ Тесты  ](../tests/in_work.md)
  * [ Скрипты  ](../scripts/clean_project/)
  * Диаграммы  Диаграммы 
    * [ Обзор  ](../diagrams/diagrams/)
    * [ Бизнес-логика  ](../diagrams/business_logic_diagram.png)
    * [ Техническая архитектура  ](../diagrams/tech_architecture_diagram.png)

Содержание

  * container 
    * Classes 
    * Functions 
      * build_container 

# Container¶

##  `app.container` ¶

### Classes¶

### Functions¶

####  `build_container()` ¶

Билдер контейнера.

Source code in `app/container.py`

    
    
    12
    13
    14
    15
    16
    17
    18
    19
    20
    21
    22
    23
    24
    25
    26
    27
    28
    29
    30
    31
    32
    33
    34
    35
    36
    37
    38
    39
    40
    41
    42
    43
    44
    45
    46
    47
    48

|

    
    
    def build_container() -> Container:
        """Билдер контейнера."""
        container = Container()
    
        container.register(MongoGateway, factory=lambda: MongoGateway())
    
        container.register(
            MongoRepo,
            factory=lambda: MongoRepo(
                gateway=container.resolve(MongoGateway),
                collection_name="users",
            ),
        )
    
        container.register(SecurityService, factory=lambda: SecurityService())
        container.register(ValidationService, factory=lambda: ValidationService())
    
        container.register(
            UserService,
            factory=lambda: UserService(
                repository=container.resolve(MongoRepo),
                security=container.resolve(SecurityService),
                validator=container.resolve(ValidationService),
            ),
        )
    
        container.register(
            AuthService,
            factory=lambda: AuthService(
                repository=container.resolve(MongoRepo),
                security=container.resolve(SecurityService),
            ),
        )
    
        container.register("config", instance=Config())
    
        return container
      
  
---|---  
  
Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

