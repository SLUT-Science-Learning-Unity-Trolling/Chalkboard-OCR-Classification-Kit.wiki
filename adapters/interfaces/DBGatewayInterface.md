## Класс DBGatewayInterface

**Гейтвей для подключения к базе данных.**
![Класс DBGatewayInterface](../../../docs/diagrams/DBGatewayInterface_diagram.png)

---
## def get_connection:
#### Получение или создание коннекшена.

```python
    @abstractmethod
    def get_connection(self, **kwargs: dict[str, Any]) -> Any:
        """Получение или создание коннекшена."""
        raise NotImplementedError
```
---