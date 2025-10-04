Перейти к содержанию

[ ](. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Главная

Инициализация поиска

  * [ Главная ](.)
  * [ Core ](core/domain/models/user/)
  * [ API ](api/routers/auth/)
  * [ Adapters ](adapters/gateways/mongo/)
  * [ Main ](main/)
  * [ Container ](container/)
  * [ Тесты ](tests/in_work.md)
  * [ Скрипты ](scripts/clean_project/)
  * [ Диаграммы ](diagrams/diagrams/)

[ ](. "Chalkboard OCR Classification Kit") Chalkboard OCR Classification Kit

  * Главная  [ Главная  ](.) Содержание 
    * Commands 
    * Project layout 
  * Core  Core 
    * Domain  Domain 
      * Models  Models 
        * [ User  ](core/domain/models/user/)
    * Services  Services 
      * [ User Service  ](core/services/user_service/)
      * [ Auth Service  ](core/services/auth_service/)
      * [ Security Service  ](core/services/security_service/)
    * Errors  Errors 
      * [ Auth Errors  ](core/errors/auth/)
      * [ User Errors  ](core/errors/user/)
      * [ Security Errors  ](core/errors/security/)
  * API  API 
    * Routers  Routers 
      * [ Auth  ](api/routers/auth/)
      * [ User  ](api/routers/user/)
      * [ Health  ](api/routers/health/)
    * Schemas  Schemas 
      * [ User DTO  ](api/schemas/user_dto/)
  * Adapters  Adapters 
    * Gateways  Gateways 
      * [ Mongo Gateway  ](adapters/gateways/mongo/)
    * Repositories  Repositories 
      * [ Abstract Repository  ](adapters/repositories/abc_repo/)
      * [ Mongo Repository  ](adapters/repositories/mongo_repo/)
    * Interfaces  Interfaces 
      * [ Database Interface  ](adapters/interfaces/db/)
  * [ Main  ](main/)
  * [ Container  ](container/)
  * [ Тесты  ](tests/in_work.md)
  * [ Скрипты  ](scripts/clean_project/)
  * Диаграммы  Диаграммы 
    * [ Обзор  ](diagrams/diagrams/)
    * [ Бизнес-логика  ](diagrams/business_logic_diagram.png)
    * [ Техническая архитектура  ](diagrams/tech_architecture_diagram.png)

Содержание

  * Commands 
  * Project layout 

# Welcome to MkDocs¶

For full documentation visit [mkdocs.org](https://www.mkdocs.org).

## Commands¶

  * `mkdocs new [dir-name]` \- Create a new project.
  * `mkdocs serve` \- Start the live-reloading docs server.
  * `mkdocs build` \- Build the documentation site.
  * `mkdocs -h` \- Print help message and exit.

## Project layout¶

    
    
    mkdocs.yml    # The configuration file.
    docs/
        index.md  # The documentation homepage.
        ...       # Other markdown pages, images and other files.
    

Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

