# `abc_repo`¶

`adapters.repositories.abc_repo`

##  `adapters.repositories.abc_repo` ¶

### Classes¶

####  `RepositoryInterface(gateway)` ¶

Bases: `ABC`

Базовый репозиторий для работы с с БД.

Конструктор.

Parameters:

Name | Type | Description | Default  
`gateway` |  `DBGateway` |  Гейт к бд. |  _required_  

    
    
    def __init__(self, gateway: DBGatewayInterface) -> None:
        """Конструктор.
    
        Args:
            gateway (DBGateway): Гейт к бд.
        """
        self.__gw = gateway
      
  
  
##### Functions¶

######  `add(data)` `abstractmethod` `async` ¶

Добавление нового документа/таблицы.

Returns:

Name | Type | Description  
`Any` |  `Any` |  ID нового объекта  

    
    
    @abstractmethod
    async def add(self, data: dict[str, Any]) -> Any:
        """Добавление нового документа/таблицы.
    
        Returns:
            Any: ID нового объекта
        """
        raise NotImplementedError
      
  
  
######  `delete(query)` `abstractmethod` `async` ¶

Удаление объекта.


    
    
    @abstractmethod
    async def delete(self, query: dict[str, Any]) -> bool:
        """Удаление объекта."""
        raise NotImplementedError
      
  
  
######  `get_many(query, limit)` `abstractmethod` `async` ¶

Получение нескольких объектов.


    
    
    @abstractmethod
    async def get_many(
        self, query: dict[str, Any], limit: int
    ) -> list[dict[str, Any]]:
        """Получение нескольких объектов."""
        raise NotImplementedError
      
  
  
######  `get_one(query)` `abstractmethod` `async` ¶

Получение одного объекта.


    
    
    @abstractmethod
    async def get_one(self, query: dict[str, Any]) -> dict[str, Any]:
        """Получение одного объекта."""
        raise NotImplementedError
      
  
  
######  `update(query, update_data)` `abstractmethod` `async` ¶

Обновление объекта.


    
    
    @abstractmethod
    async def update(
        self, query: dict[str, Any], update_data: dict[str, Any]
    ) -> dict[str, Any]:
        """Обновление объекта."""
        raise NotImplementedError
      
  
  