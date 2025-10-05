# `security_service`¶

`core.services.security_service`

##  `core.services.security_service` ¶

### Classes¶

####  `SecurityService` ¶

Секьюрити сервис для работы с сессиями и т.п.

##### Functions¶

######  `deserialize_hash(data)` ¶

Функция десериализации хэша пароля.


    
    
    def deserialize_hash(self, data: str) -> tuple[str, str]:
        """Функция десериализации хэша пароля."""
        return utils.deserialize_hash(data)
      
  
  
######  `hash_password(password)` ¶

Функция хэширования пароля.


    
    
    def hash_password(self, password: str) -> tuple[str, str]:
        """Функция хэширования пароля."""
        return utils.hash_password(password, salt_size=36)
      
  
  
######  `serialize_hash(salt, hash_)` ¶

Функция сериализации хэша пароля.


    
    
    def serialize_hash(self, salt: str, hash_: str) -> str:
        """Функция сериализации хэша пароля."""
        return utils.serialize_hash(salt, hash_)
      
  
  
######  `verify_hash(password, salt, hash_)` ¶

Функция проверки хэша пароля.


    
    
    def verify_hash(self, password: str, salt: str, hash_: str) -> bool:
        """Функция проверки хэша пароля."""
        return utils.check_password(password, hash_, salt)
      
  
  