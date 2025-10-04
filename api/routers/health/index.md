Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Health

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
      * [ User  ](../user/)
      * Health  [ Health  ](./) Содержание 
        * auth 
          * Classes 
          * Functions 
            * auth_user 
            * get_me 
            * logout_user 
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

  * auth 
    * Classes 
    * Functions 
      * auth_user 
      * get_me 
      * logout_user 

# Health Router¶

##  `app.api.routers.auth` ¶

### Classes¶

### Functions¶

####  `auth_user(data, container)` `async` ¶

Эндпоинт для авторизации пользователя с установкой JWT в cookie.

Source code in `app/api/routers/auth.py`

    
    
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
    49
    50
    51
    52
    53

|

    
    
    @post(
        "/auth/login",
        status_code=HTTP_201_CREATED,
        dto=DataclassDTO[UserLoginDTO],
        return_dto=DataclassDTO[UserDTO],
    )
    async def auth_user(
        data: UserLoginDTO,
        container: Container,
    ) -> Response:
        """Эндпоинт для авторизации пользователя с установкой JWT в cookie."""
        auth_service = container.resolve(AuthService)
    
        try:
            user, token = await auth_service.auth_existing_user(
                identifier=data.identifier,
                password=data.password,
            )
    
            response = Response({"user": UserDTO.fromrow(user.__dict__)})
            response.set_cookie(
                key="token",
                value=token,
                httponly=True,
                secure=True,
                samesite="strict",
                path="/",
            )
            return response
    
        except InvalidEmailOrPassword as e:
            print(f"Unexpected error: {str(e)}")
    
            raise HTTPException(
                status_code=500, detail="Internal server error occurred"
            )
      
  
---|---  
  
####  `get_me(current_user)` `async` ¶

Эндпоинт возвращает данные текущего пользователя.

Source code in `app/api/routers/auth.py`

    
    
    70
    71
    72
    73
    74
    75
    76
    77
    78
    79
    80
    81

|

    
    
    @get(
        "/me", dependencies={"current_user": Provide(AuthService.get_current_user)}
    )
    async def get_me(current_user: UserDTO | None) -> dict[str, Any]:
        """Эндпоинт возвращает данные текущего пользователя."""
        if current_user:
            return {"success": True, "user": current_user}
    
        return {
            "success": False,
            "message": "Пользователь не зарегистрирован или не найден в системе",
        }
      
  
---|---  
  
####  `logout_user()` `async` ¶

Эндпоинт выхода из профиля. Удаляет JWT из cookie, разлогинивая пользователя.

Source code in `app/api/routers/auth.py`

    
    
    56
    57
    58
    59
    60
    61
    62
    63
    64
    65
    66
    67

|

    
    
    @post("/auth/logout", status_code=HTTP_200_OK)
    async def logout_user() -> Response:
        """Эндпоинт выхода из профиля.
        Удаляет JWT из cookie, разлогинивая пользователя.
        """
        response = Response({"detail": "Logged out successfully"})
        response.delete_cookie(
            key="token",
            path="/",
        )
    
        return response
      
  
---|---  
  
Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

