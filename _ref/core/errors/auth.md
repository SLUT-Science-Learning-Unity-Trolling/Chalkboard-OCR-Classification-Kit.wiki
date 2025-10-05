# `auth`¶

`core.errors.auth`

##  `core.errors.auth` ¶

### Classes¶

####  `EmailAlreadyTaken(message='Email уже зарегистрирован.')` ¶

Bases: `Exception`

Исключение, возникающее при зарегистрированном email.

Конструктор.

Parameters:

Name | Type | Description | Default  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Email уже зарегистрирован.'`  

    
    
    def __init__(
        self, message: str | Exception = "Email уже зарегистрирован."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
  
####  `EmailValidationError(message='Введите корректный email.')` ¶

Bases: `Exception`

Исключение, возникающее при невалидном email.

Конструктор.

Parameters:

Name | Type | Description | Default  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Введите корректный email.'`  

    
    
    def __init__(
        self, message: str | Exception = "Введите корректный email."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
  
####  `InvalidEmailOrPassword(message='Неверный логин или пароль.')` ¶

Bases: `Exception`

Исключение, возникающее при невалидном логине или пароле.

Конструктор.

Parameters:

Name | Type | Description | Default  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Неверный логин или пароль.'`  

    
    
    def __init__(
        self, message: str | Exception = "Неверный логин или пароль."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
  
####  `PasswordDontMatch(message='Пароли не совпадают.')` ¶

Bases: `Exception`

Исключение, возникающее при несовпадении паролей.

Конструктор.

Parameters:

Name | Type | Description | Default  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Пароли не совпадают.'`  

    
    
    def __init__(
        self, message: str | Exception = "Пароли не совпадают."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
  
####  `UsernameAlreadyTaken(message='Данный логин уже зарегистрирован.')` ¶

Bases: `Exception`

Исключение, возникающее при зарегистрированном email.

Конструктор.

Parameters:

Name | Type | Description | Default  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Данный логин уже зарегистрирован.'`  

    
    
    def __init__(
        self, message: str | Exception = "Данный логин уже зарегистрирован."
    ) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
  