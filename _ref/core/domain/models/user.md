# `user`¶

`core.domain.models.user`

##  `core.domain.models.user` ¶

### Classes¶

####  `User(_id, username, email, password_hash)` `dataclass` ¶

Доменная модель пользователя.

Attributes:

Name | Type | Description  
`_id` |  `ObjectId` |  Уникальный идентификатор пользователя  
`username` |  `str` |  Имя пользователя  
`email` |  `str` |  Email пользователя  
  
##### Attributes¶

######  `id` `property` ¶

Возвращает строковое представление ID.
