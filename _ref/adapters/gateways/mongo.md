# `mongo`¶

`adapters.gateways.mongo`

##  `adapters.gateways.mongo` ¶

### Classes¶

####  `MongoGateway()` ¶

Класс для работы с MongoDB.

Конструктор.

Parameters:

Name | Type | Description | Default  
`self._uri` |  `str` |  Строка подключения к базе данных. |  _required_  
`self._database` |  `str` |  Имя базы данных. |  _required_  
`self._username` |  `str` |  Имя пользователя базы данных. |  _required_  
`self._password` |  `str` |  Пароль пользователя базы данных. |  _required_  
`self._client` |  `Optional[AsyncMongoClient]` |  Объект клиента MongoDB. |  _required_  
  
Raises:

Type | Description  
`ValueError` |  Если DATABASE_URL не установлен в конфигурации.  

    
    
    def __init__(self) -> None:
        """Конструктор.
    
        Args:
            self._uri (str): Строка подключения к базе данных.
            self._database (str): Имя базы данных.
            self._username (str): Имя пользователя базы данных.
            self._password (str): Пароль пользователя базы данных.
            self._client (Optional[AsyncMongoClient]): Объект клиента MongoDB.
    
        Raises:
            ValueError: Если DATABASE_URL не установлен в конфигурации.
        """
        self._uri = Config.DATABASE_URL
        self._database = Config.DATABASE_NAME
        self._username = Config.DATABASE_USER
        self._password = Config.DATABASE_PASSWORD
        self._client: Optional[AsyncMongoClient] = None
    
        if not self._uri:
            raise ValueError("DATABASE_URL is not set in configuration")
      
  
  
##### Functions¶

######  `close()` `async` ¶

Закрывает соединение с MongoDB.


    
    
    async def close(self) -> None:
        """Закрывает соединение с MongoDB."""
        if self._client:
            self._client.close()
      
  
  
######  `connect()` `async` ¶

Устанавливает соединение с MongoDB.


    
    
    async def connect(self) -> None:
        """Устанавливает соединение с MongoDB."""
        try:
            self._client = AsyncMongoClient(self._uri)
            await self._client.admin.command("ping")
        except Exception as e:
            raise ConnectionError(f"Failed to connect to MongoDB: {str(e)}")
      
  
  
######  `get_collection(name)` `async` ¶

Возвращает коллекцию по имени.


    
    
    async def get_collection(self, name: str) -> AsyncCollection:
        """Возвращает коллекцию по имени."""
        db = await self.get_database()
        return db[name]
      
  
  
######  `get_database()` `async` ¶

Возвращает объект базы данных.


    
    
    async def get_database(self) -> Database:
        """Возвращает объект базы данных."""
        if not self._client:
            await self.connect()
        return self._client[self._database]  # type: ignore
      
  
  