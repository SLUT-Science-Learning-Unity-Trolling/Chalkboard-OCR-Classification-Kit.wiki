# `mongo_repo`¶

`adapters.repositories.mongo_repo`

##  `adapters.repositories.mongo_repo` ¶

### Classes¶

####  `MongoRepo(gateway, collection_name)` ¶

Bases: `RepositoryInterface`

Репозиторий для работы с mongodb.

Конструктор.

Parameters:

Name | Type | Description | Default  
`gateway` |  `[DBGatewayInterface](../../../../adapters/interfaces/db/#app.adapters.interfaces.db.DBGatewayInterface "DBGatewayInterface \(app.adapters.interfaces.db.DBGatewayInterface\)")` |  Гейт подключения к бд |  _required_  
`collection_name` |  `str` |  Имя коллекции |  _required_  

    
    
    def __init__(
        self, gateway: DBGatewayInterface, collection_name: str
    ) -> None:
        """Конструктор.
    
        Args:
            gateway (DBGatewayInterface): Гейт подключения к бд
            collection_name (str): Имя коллекции
        """
        self.__gw = gateway
        self.collection_name = collection_name
      
  
  
##### Functions¶

######  `add(data)` `async` ¶

Добавление документа в БД.

Parameters:

Name | Type | Description | Default  
`data` |  `dict[str, Any]` |  Документ |  _required_  
  
Returns:

Name | Type | Description  
`ObjectId` |  `ObjectId` |  ID нового документа  

    
    
    async def add(self, data: dict[str, Any]) -> ObjectId:
        """Добавление документа в БД.
    
        Args:
            data (dict[str, Any]): Документ
    
        Returns:
            ObjectId: ID нового документа
        """
        collection = await self._init_collection()
        result = await collection.insert_one(data)
        return result.inserted_id
      
  
  
######  `delete(query)` `async` ¶

Удаление объекта.

Parameters:

Name | Type | Description | Default  
`query` |  `dict[str, Any]` |  Поисковый запрос |  _required_  
  
Returns:

Name | Type | Description  
`bool` |  `bool` |  Результат операции  
  
Raises:

Type | Description  
`ValueError` |  При неудачной операции  

    
    
    async def delete(self, query: dict[str, Any]) -> bool:
        """Удаление объекта.
    
        Args:
            query (dict[str, Any]): Поисковый запрос
    
        Returns:
            bool: Результат операции
    
        Raises:
            ValueError: При неудачной операции
        """
        try:
            collection = await self._init_collection()
            await collection.find_one_and_delete(query)
            return True
        except Exception as e:
            raise ValueError(e)
      
  
  
######  `get_many(query, limit=10)` `async` ¶

Получение N объектов из БД.

Parameters:

Name | Type | Description | Default  
`query` |  `dit[str, Any]` |  Поисковый запрос |  _required_  
`limit` |  `int` |  Кол-во объектов |  `10`  
  
Returns:

Type | Description  
`list[dict[str, Any]]` |  list[dict[str, Any]]: Результат поиска  

    
    
    async def get_many(
        self, query: dict[str, Any], limit: int = 10
    ) -> list[dict[str, Any]]:
        """Получение N объектов из БД.
    
        Args:
            query (dit[str, Any]): Поисковый запрос
            limit (int): Кол-во объектов
    
        Returns:
            list[dict[str, Any]]: Результат поиска
        """
        collection = await self._init_collection()
        result = collection.find(query).limit(limit)
        return await result.to_list()
      
  
  
######  `get_one(query)` `async` ¶

Получение конкретного объекта из БД.

Parameters:

Name | Type | Description | Default  
`query` |  `dict[str, Any]` |  Поисковый запрос |  _required_  
  
Returns:

Type | Description  
`dict[str, Any]` |  dict[str, Any]: Результат поиска  

    
    
    async def get_one(self, query: dict[str, Any]) -> dict[str, Any]:
        """Получение конкретного объекта из БД.
    
        Args:
            query (dict[str, Any]): Поисковый запрос
    
        Returns:
            dict[str, Any]: Результат поиска
        """
        collection = await self._init_collection()
        result = await collection.find_one(query)
        return result
      
  
  
######  `update(query, update_data)` `async` ¶

Обновление документа.

Parameters:

Name | Type | Description | Default  
`query` |  `dict[str, Any]` |  Поисковый запрос |  _required_  
`update_data` |  `dict[str, Any]` |  Данные для обновления |  _required_  
  
Returns:

Type | Description  
`dict[str, Any]` |  dict[str, Any]: Обновленный документ  

    
    
    async def update(
        self, query: dict[str, Any], update_data: dict[str, Any]
    ) -> dict[str, Any]:
        """Обновление документа.
    
        Args:
            query (dict[str, Any]): Поисковый запрос
            update_data (dict[str, Any]): Данные для обновления
    
        Returns:
            dict[str, Any]: Обновленный документ
        """
        collection = await self._init_collection()
        result = await collection.find_one_and_update(
            filter=query, update=update_data
        )
        return result
      
  
  