## Класс UserCreateDTO

**Данные для создания пользователя.**
![Класс UserCreateDTO](../../../docs/diagrams/UserCreateDTO_diagram.png)

**Args:**
- `username`: Имя пользователя
- `email`: Email пользователя
- `password`: Пароль пользователя
- `repeat_password`: Повтор пароля пользователя
## Класс UserDTO

**Данные о пользователе, возвращаемые пользователю.**
![Класс UserDTO](../../../docs/diagrams/UserDTO_diagram.png)

**Args:**
- `id`: Уникальный идентификатор пользователя
- `username`: Имя пользователя
- `email`: Email пользователя

---
## def fromrow:
#### Создает экземпляр класса из словаря.

#### Аргументы
| Аргумент | Тип | Описание |
|----------|-----|----------|
| `row` | `dict[str, Any]` | Словарь с данными пользователя |

#### Возвращает
| Тип | Описание |
|-----|----------|
| `UserDTO` | Экземпляр класса UserDTO |

```python
    @classmethod
    def fromrow(cls, row: dict[str, Any]) -> UserDTO:
        """Создает экземпляр класса из словаря.

        Args:
            row (dict[str, Any]): Словарь с данными пользователя

        Returns:
            UserDTO: Экземпляр класса UserDTO
        """
        return cls(
            id=str(row.get("_id") or row.get("id")),
            username=row["username"],
            email=row["email"],
        )
```
---
## Класс UserLoginDTO

**Данные для авторизации пользователя.**
![Класс UserLoginDTO](../../../docs/diagrams/UserLoginDTO_diagram.png)

**Args:**
- `identifier`: Email или username пользователя
- `password`: Пароль пользователя