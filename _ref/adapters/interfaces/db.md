# `db`¶

`adapters.interfaces.db`

##  `adapters.interfaces.db` ¶

### Classes¶

####  `DBGatewayInterface` ¶

Bases: `ABC`

Гейтвей для подключения к базе данных.

##### Functions¶

######  `get_connection(**kwargs)` `abstractmethod` ¶

Получение или создание коннекшена.


    
    
    @abstractmethod
    def get_connection(self, **kwargs: dict[str, Any]) -> Any:
        """Получение или создание коннекшена."""
        raise NotImplementedError
      
  
  