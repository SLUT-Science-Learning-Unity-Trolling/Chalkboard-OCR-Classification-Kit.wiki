# `user_dto`¶

`api.schemas.user_dto`

##  `api.schemas.user_dto` ¶

### Classes¶

####  `UserCreateDTO(username, email, password, repeat_password)` `dataclass`
¶

Данные для создания пользователя.

####  `UserDTO(id, username, email)` `dataclass` ¶

Данные о пользователе, возвращаемые пользователю.

##### Functions¶

######  `fromrow(row)` `classmethod` ¶

Создает экземпляр класса из словаря.


    
    
    @classmethod
    def fromrow(cls, row: dict[str, Any]) -> UserDTO:
        """Создает экземпляр класса из словаря."""
        return cls(
            id=str(row.get("_id") or row.get("id")),
            username=row["username"],
            email=row["email"],
        )
      
  
  
####  `UserLoginDTO(identifier, password)` `dataclass` ¶

Данные для авторизации пользователя.
