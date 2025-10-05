# `__init__`¶

`core.errors.__init__`

##  `core.errors` ¶

### Classes¶

####  `UserCreationError(message)` ¶

Bases: `Exception`

Исключение, возникающее при ошибке создания пользователя.

Конструктор.

Parameters:

Name | Type | Description | Default  
`message` |  `str | Exception` |  Сообщение об ошибке. |  _required_  

    
    
    def __init__(self, message: str | Exception) -> None:
        """Конструктор.
    
        Args:
            message (str | Exception): Сообщение об ошибке.
        """
        self.message: str | Exception = message
      
  
  