# `user_service`¶

`core.services.user_service`

##  `core.services.user_service` ¶

### Classes¶

####  `UserService(repository, security, validator)` ¶

Сервис для работы с пользователями.

Конструктор.

Parameters:

Name | Type | Description | Default  
`repository` |  `RepositoryInterface` |  Репозиторий |  _required_  
`security` |  `[SecurityService](../../../../core/services/security_service/#app.core.services.security_service.SecurityService "SecurityService \(app.core.services.security_service.SecurityService\)")` |  Секьюрити сервис |  _required_  
`validator` |  `ValidationService` |  Сервис валидации |  _required_  

    
    
    def __init__(
        self,
        repository: RepositoryInterface,
        security: SecurityService,
        validator: ValidationService,
    ) -> None:
        """Конструктор.
    
        Args:
            repository (RepositoryInterface): Репозиторий
            security (SecurityService): Секьюрити сервис
            validator (ValidationService): Сервис валидации
        """
        self._repo = repository
        self._security = security
        self._validator = validator
      
  
  
##### Functions¶

######  `create_user(username, email, password, repeat_password)` `async` ¶

Создает нового пользователя.

Parameters:

Name | Type | Description | Default  
`username` |  `str` |  Имя пользователя |  _required_  
`email` |  `str` |  Email пользователя |  _required_  
`password` |  `str` |  Пароль пользователя |  _required_  
`repeat_password` |  `str` |  Повтор пароля пользователя |  _required_  
  
Returns:

Name | Type | Description  
`User` |  `User` |  Созданный пользователь  
  
Raises:

Type | Description  
`UserCreationError` |  Если пользователь не был создан  

    
    
    async def create_user(
        self, username: str, email: str, password: str, repeat_password: str
    ) -> User:
        """Создает нового пользователя.
    
        Args:
            username: Имя пользователя
            email: Email пользователя
            password: Пароль пользователя
            repeat_password: Повтор пароля пользователя
    
        Returns:
            User: Созданный пользователь
    
        Raises:
            UserCreationError: Если пользователь не был создан
        """
        if password != repeat_password:
            raise PasswordDontMatch
    
        if not await self._validator.validate_password(password):
            raise PasswordValidationError
    
        if not await self._validator.validate_username(username):
            raise UsernameValidationError
    
        existing_user = await self.does_user_exists(username, email)
        if existing_user:
            if existing_user.get("username") == username:
                raise UsernameAlreadyTaken
            if existing_user.get("email") == email.lower():
                raise EmailAlreadyTaken
    
        try:
            validate_email(email, test_environment=config.Config.DEBUG)
        except EmailNotValidError:
            raise EmailValidationError("Введите корректный email")
    
        salt, _hash = self._security.hash_password(password)
        password_hash = self._security.serialize_hash(salt, _hash)
    
        user_data = {
            "username": username,
            "email": email.lower(),
            "password_hash": password_hash,
        }
        try:
            id = await self._repo.add(user_data)
    
        except Exception:
            raise UserCreationError("Произошла ошибка")
    
        user = await self._repo.get_one({"_id": id})
    
        return User(**user)
      
  
  
######  `does_user_exists(username, email)` `async` ¶

Проверяет, существует ли пользователь по username или email.

Parameters:

Name | Type | Description | Default  
`username` |  `str` |  Имя пользователя |  _required_  
`email` |  `str` |  Email пользователя |  _required_  
  
Returns:

Type | Description  
`dict[str, Any] | None` |  dict[str, Any]: Пользователь  

    
    
    async def does_user_exists(
        self, username: str, email: str
    ) -> dict[str, Any] | None:
        """Проверяет, существует ли пользователь по username или email.
    
        Args:
            username (str): Имя пользователя
            email (str): Email пользователя
    
        Returns:
            dict[str, Any]: Пользователь
        """
        user = await self._repo.get_one({"username": username})
        if user:
            return user
    
        user = await self._repo.get_one({"email": email.lower()})
        return user
      
  
  
######  `get_user_by_id(user_id)` `async` ¶

Возвращает пользователя по ID.

Parameters:

Name | Type | Description | Default  
`user_id` |  `str` |  ID пользователя |  _required_  
  
Returns:

Type | Description  
`dict[str, Any]` |  dict[str, Any]: Пользователь  

    
    
    async def get_user_by_id(self, user_id: str) -> dict[str, Any]:
        """Возвращает пользователя по ID.
    
        Args:
            user_id (str): ID пользователя
    
        Returns:
            dict[str, Any]: Пользователь
        """
        user = await self._repo.get_one({"_id": ObjectId(user_id)})
        return user
      
  
  