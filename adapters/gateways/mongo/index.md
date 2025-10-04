Перейти к содержанию

[ ](../../.. "Chalkboard OCR Classification Kit")

Chalkboard OCR Classification Kit

Mongo Gateway

Инициализация поиска

  * [ Главная ](../../..)
  * [ Core ](../../../core/domain/models/user/)
  * [ API ](../../../api/routers/auth/)
  * [ Adapters ](./)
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
      * [ Auth  ](../../../api/routers/auth/)
      * [ User  ](../../../api/routers/user/)
      * [ Health  ](../../../api/routers/health/)
    * Schemas  Schemas 
      * [ User DTO  ](../../../api/schemas/user_dto/)
  * Adapters  Adapters 
    * Gateways  Gateways 
      * Mongo Gateway  [ Mongo Gateway  ](./) Содержание 
        * mongo 
          * Classes 
            * MongoGateway 
              * Functions 
                * close 
                * connect 
                * get_collection 
                * get_database 
    * Repositories  Repositories 
      * [ Abstract Repository  ](../../repositories/abc_repo/)
      * [ Mongo Repository  ](../../repositories/mongo_repo/)
    * Interfaces  Interfaces 
      * [ Database Interface  ](../../interfaces/db/)
  * [ Main  ](../../../main/)
  * [ Container  ](../../../container/)
  * [ Тесты  ](../../../tests/in_work.md)
  * [ Скрипты  ](../../../scripts/clean_project/)
  * Диаграммы  Диаграммы 
    * [ Обзор  ](../../../diagrams/diagrams/)
    * [ Бизнес-логика  ](../../../diagrams/business_logic_diagram.png)
    * [ Техническая архитектура  ](../../../diagrams/tech_architecture_diagram.png)

Содержание

  * mongo 
    * Classes 
      * MongoGateway 
        * Functions 
          * close 
          * connect 
          * get_collection 
          * get_database 

# Mongo Gateway¶

##  `app.adapters.gateways.mongo` ¶

### Classes¶

####  `MongoGateway()` ¶

Класс для работы с MongoDB.

Конструктор.

Parameters:

Name | Type | Description | Default  
---|---|---|---  
`self._uri` |  `str` |  Строка подключения к базе данных. |  _required_  
`self._database` |  `str` |  Имя базы данных. |  _required_  
`self._username` |  `str` |  Имя пользователя базы данных. |  _required_  
`self._password` |  `str` |  Пароль пользователя базы данных. |  _required_  
`self._client` |  `Optional[AsyncMongoClient]` |  Объект клиента MongoDB. |  _required_  
  
Raises:

Type | Description  
---|---  
`ValueError` |  Если DATABASE_URL не установлен в конфигурации.  
Source code in `app/adapters/gateways/mongo.py`

    
    
    13
    14
    15
    16
    17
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

|

    
    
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
      
  
---|---  
  
##### Functions¶

######  `close()` `async` ¶

Закрывает соединение с MongoDB.

Source code in `app/adapters/gateways/mongo.py`

    
    
    54
    55
    56
    57

|

    
    
    async def close(self) -> None:
        """Закрывает соединение с MongoDB."""
        if self._client:
            self._client.close()
      
  
---|---  
  
######  `connect()` `async` ¶

Устанавливает соединение с MongoDB.

Source code in `app/adapters/gateways/mongo.py`

    
    
    35
    36
    37
    38
    39
    40
    41

|

    
    
    async def connect(self) -> None:
        """Устанавливает соединение с MongoDB."""
        try:
            self._client = AsyncMongoClient(self._uri)
            await self._client.admin.command("ping")
        except Exception as e:
            raise ConnectionError(f"Failed to connect to MongoDB: {str(e)}")
      
  
---|---  
  
######  `get_collection(name)` `async` ¶

Возвращает коллекцию по имени.

Source code in `app/adapters/gateways/mongo.py`

    
    
    49
    50
    51
    52

|

    
    
    async def get_collection(self, name: str) -> AsyncCollection:
        """Возвращает коллекцию по имени."""
        db = await self.get_database()
        return db[name]
      
  
---|---  
  
######  `get_database()` `async` ¶

Возвращает объект базы данных.

Source code in `app/adapters/gateways/mongo.py`

    
    
    43
    44
    45
    46
    47

|

    
    
    async def get_database(self) -> Database:
        """Возвращает объект базы данных."""
        if not self._client:
            await self.connect()
        return self._client[self._database]  # type: ignore
      
  
---|---  
  
Made with [ Material for MkDocs ](https://squidfunk.github.io/mkdocs-
material/)

