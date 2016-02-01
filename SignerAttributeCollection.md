# Класс SignerAttributeCollection

Представление коллекции атрибутов подписчика

```
class SignerAttributeCollection extends BaseObject implements ICollection
```

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| length | number | Возвращает размер коллекции |

### Методы

| Метод | Описание |
|---|---|
| [items](#items)(number) | Возвращает элемент из коллекции по заданному индексу |
| [push](#push)([Attribute](Attribute)) | Добавляет новый элемент в коллекцию |
| [removeAt](#removeat)(number) | Удаляет элемент из коллекции по заданному индексу |

## items

Возвращает элемент из коллекции по заданному индексу

```
items(index: number): Attribute
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| index | number | Индекс элемента в коллекции |

__Результат:__

Атрибут [Attribute](Attribute)

## push

Добавляет новый элемент в коллекцию

```
push(attr: [Attribute](Attribute)): void
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| attr | [Attribute](Attribute) | Элемент для добавления в коллекцию |

## removeAt

Удаляет элемент из коллекции по заданному индексу

```
removeAt(index: number): void
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| index | number | Индекс элемента в коллекции |