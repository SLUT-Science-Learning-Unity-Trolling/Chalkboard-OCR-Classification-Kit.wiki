# `validation`¶

`core.errors.validation`

##  `core.errors.validation` ¶

### Classes¶

####  `PasswordValidationError(message='Пароль не валиден')` ¶

Bases: `Exception`

Исключение, возникающее при невалидном пароле.

Конструктор.

Parameters:

Name | Type | Description | Default  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Пароль не валиден'`  

    
    
    def __init__(self, message: str | Exception = "Пароль не валиден") -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
  
####  `UsernameValidationError(message='Логин не валиден')` ¶

Bases: `Exception`

Исключение, возникающее при невалидном пароле.

Конструктор.

Parameters:

Name | Type | Description | Default  
`message` |  `str | Exception` |  Сообщение об ошибке". |  `'Логин не валиден'`  

    
    
    def __init__(self, message: str | Exception = "Логин не валиден") -> None:
        """Конструктор.
    
        Args:
            message (str | Exception, optional): Сообщение об ошибке".
        """
        self.message: str | Exception = message
      
  
  