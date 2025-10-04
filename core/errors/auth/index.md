Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Auth Errors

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
      * Auth Errors  [ Auth Errors  ](./) Содержание 
        * auth 
          * Classes 
            * EmailAlreadyTaken 
            * EmailValidationError 
            * InvalidEmailOrPassword 
            * PasswordDontMatch 
            * UsernameAlreadyTaken 
      * [ User Errors  ](../user/)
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

  * auth 
    * Classes 
      * EmailAlreadyTaken 
      * EmailValidationError 
      * InvalidEmailOrPassword 
      * PasswordDontMatch 
      * UsernameAlreadyTaken 

# Auth Errors¶

##  `app.core.errors.auth` ¶

### Classes¶

####  `EmailAlreadyTaken(message='Email уже зарегистрирован.')` ¶

Bases: `Exception`

Исключение, возникающее при зарегистрированном email.

Конструктор.

Parameters:

Name | Type | Description | Default  
---|---|---|---  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Email уже зарегистрирован.'`  
Source code in `app/core/errors/auth.py`

    
    
    32
    33
    34
    35
    36
    37
    38
    39
    40

|

    
    
    def __init__(
        self, message: str | Exception = "Email уже зарегистрирован."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
---|---  
  
####  `EmailValidationError(message='Введите корректный email.')` ¶

Bases: `Exception`

Исключение, возникающее при невалидном email.

Конструктор.

Parameters:

Name | Type | Description | Default  
---|---|---|---  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Введите корректный email.'`  
Source code in `app/core/errors/auth.py`

    
    
    18
    19
    20
    21
    22
    23
    24
    25
    26

|

    
    
    def __init__(
        self, message: str | Exception = "Введите корректный email."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
---|---  
  
####  `InvalidEmailOrPassword(message='Неверный логин или пароль.')` ¶

Bases: `Exception`

Исключение, возникающее при невалидном логине или пароле.

Конструктор.

Parameters:

Name | Type | Description | Default  
---|---|---|---  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Неверный логин или пароль.'`  
Source code in `app/core/errors/auth.py`

    
    
    60
    61
    62
    63
    64
    65
    66
    67
    68

|

    
    
    def __init__(
        self, message: str | Exception = "Неверный логин или пароль."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
---|---  
  
####  `PasswordDontMatch(message='Пароли не совпадают.')` ¶

Bases: `Exception`

Исключение, возникающее при несовпадении паролей.

Конструктор.

Parameters:

Name | Type | Description | Default  
---|---|---|---  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Пароли не совпадают.'`  
Source code in `app/core/errors/auth.py`

    
    
     4
     5
     6
     7
     8
     9
    10
    11
    12

|

    
    
    def __init__(
        self, message: str | Exception = "Пароли не совпадают."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
---|---  
  
####  `UsernameAlreadyTaken(message='Данный логин уже зарегистрирован.')` ¶

Bases: `Exception`

Исключение, возникающее при зарегистрированном email.

Конструктор.

Parameters:

Name | Type | Description | Default  
---|---|---|---  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Данный логин уже зарегистрирован.'`  
Source code in `app/core/errors/auth.py`

    
    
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

    
    
    def __init__(
        self, message: str | Exception = "Данный логин уже зарегистрирован."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
---|---  
  
Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

