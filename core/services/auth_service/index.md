Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Auth Service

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
      * Auth Service  [ Auth Service  ](./) Содержание 
        * auth_service 
          * Attributes 
          * Classes 
            * AuthService 
              * Functions 
                * auth_existing_user 
                * get_current_user 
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

  * auth_service 
    * Attributes 
    * Classes 
      * AuthService 
        * Functions 
          * auth_existing_user 
          * get_current_user 

# Auth Service¶

##  `app.core.services.auth_service` ¶

### Attributes¶

### Classes¶

####  `AuthService(repository, security)` ¶

Сервис для аутентификации пользователей.

Конструктор.

Parameters:

Name | Type | Description | Default  
---|---|---|---  
`repository` |  `RepositoryInterface` |  Репозиторий |  _required_  
`security` |  `[SecurityService](../security_service/#app.core.services.security_service.SecurityService "SecurityService \(app.core.services.security_service.SecurityService\)")` |  Секьюрити сервис |  _required_  
Source code in `app/core/services/auth_service.py`

    
    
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

|

    
    
    def __init__(
        self,
        repository: RepositoryInterface,
        security: SecurityService,
    ):
        """Конструктор.
    
        Args:
            repository (RepositoryInterface): Репозиторий
            security (SecurityService): Секьюрити сервис
        """
        self._repo = repository
        self._security = security
        pass
      
  
---|---  
  
##### Functions¶

######  `auth_existing_user(identifier, password)` `async` ¶

Аутентификация существующего пользователя по email или username.

Source code in `app/core/services/auth_service.py`

    
    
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
    55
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
    68
    69

|

    
    
    async def auth_existing_user(
        self, identifier: str, password: str
    ) -> tuple[UserDTO, str]:
        """Аутентификация существующего пользователя по email или username."""
        if re.match(r"[^@]+@[^@]+\.[^@]+", identifier):
            query = {"email": identifier.lower()}
        else:
            query = {"username": identifier}
    
        user = await self._repo.get_one(query)
        if not user:
            raise InvalidEmailOrPassword
    
        hash, salt = self._security.deserialize_hash(user["password_hash"])
        if not self._security.verify_hash(
            password=password, salt=salt, hash_=hash
        ):
            raise InvalidEmailOrPassword
    
        payload = jam.make_payload(
            exp=config.JWT_EXPIRE_TIME,
            data={
                "user_id": str(user["_id"]),
                "email": user["email"],
                "username": user["username"],
            },
        )
    
        token = jam.gen_jwt_token(payload)
    
        user_dto = UserDTO(
            id=str(user["_id"]),
            username=user["username"],
            email=user["email"],
        )
    
        return user_dto, token
      
  
---|---  
  
######  `get_current_user(request, container)` `async` `staticmethod` ¶

Возвращает текущего пользователя или None, если не авторизован.

Source code in `app/core/services/auth_service.py`

    
    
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
    82
    83
    84
    85
    86
    87
    88
    89
    90
    91
    92
    93

|

    
    
    @staticmethod
    async def get_current_user(
        request: Request, container: Container
    ) -> Optional[UserDTO]:
        """Возвращает текущего пользователя или None, если не авторизован."""
        token = request.cookies.get("token")
        if not token:
            return None
    
        try:
            payload = jam.verify_jwt_token(
                token=token, check_exp=True, check_list=False
            )
            user_id = payload["data"]["user_id"]
        except Exception:
            return None
    
        user_service = container.resolve(UserService)
        user = await user_service.get_user_by_id(user_id)
        if not user:
            return None
    
        return UserDTO.fromrow(user)
      
  
---|---  
  
Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

