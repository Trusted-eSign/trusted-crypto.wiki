# Класс SignerCollection

Представление коллекции `Signer`

```
class SignerCollection extends BaseObject implements ICollection
```

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| length | number | Возвращает размер коллекции |

### Методы

| Метод | Описание |
|---|---|
| [items](#items)(number) | Возвращает элемент из коллекции по заданному индексу |

## items

Возвращает элемент из коллекции по заданному индексу

```
items(index: number): Signer
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| index | number | Индекс элемента в коллекции |

__Результат:__

Подписчик [Signer](Signer)