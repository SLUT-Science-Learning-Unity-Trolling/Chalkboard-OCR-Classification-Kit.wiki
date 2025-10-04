Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

User

Инициализация поиска

  * [ Главная ](../../..)
  * [ Core ](../../../core/domain/models/user/)
  * [ API ](../auth/)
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
      * [ Auth  ](../auth/)
      * User  [ User  ](./) Содержание 
        * user 
          * Classes 
          * Functions 
            * create_user 
      * [ Health  ](../health/)
    * Schemas  Schemas 
      * [ User DTO  ](../../schemas/user_dto/)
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

  * user 
    * Classes 
    * Functions 
      * create_user 

# User Router¶

##  `app.api.routers.user` ¶

### Classes¶

### Functions¶

####  `create_user(data, container)` `async` ¶

Эндпоинт создания пользователя.

Source code in `app/api/routers/user.py`

    
    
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
    49
    50
    51
    52
    53
    54

|

    
    
    @post(
        "/users/create",
        status_code=HTTP_201_CREATED,
        dto=DataclassDTO[UserCreateDTO],
        return_dto=DataclassDTO[UserDTO],
    )
    async def create_user(
        data: UserCreateDTO,
        container: Container,
    ) -> UserDTO:
        """Эндпоинт создания пользователя."""
        user_service = container.resolve(UserService)
        try:
            user: User = await user_service.create_user(
                username=data.username,
                email=data.email,
                password=data.password,
                repeat_password=data.repeat_password,
            )
            return UserDTO.fromrow(user.__dict__)
    
        except (
            PasswordDontMatch,
            PasswordValidationError,
            EmailValidationError,
            UsernameValidationError,
            EmailAlreadyTaken,
            UsernameAlreadyTaken,
        ) as e:
            raise HTTPException(status_code=HTTP_400_BAD_REQUEST, detail=str(e))
      
  
---|---  
  
Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

