# Класс Attribute

Представление `ASN1` `X509_ATTRIBUTE`

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| asnType | number | Задает или возвращает `ASN1` тип атрибута |
| typeId | [Oid](Oid) | Возвращает или задает `OID` |

### Методы:

| Метод | Описание |
|---|---|
| [duplicate](#duplicate)() | создает копию [Attribute](Attribute) |
| [export](#export)() | записывает Атрибут в буфер памяти |
| [values](#values)() | возвращает коллекцию значений Атрибута [AttributeValueCollection](AttributeValueCollection) |
| [values](#values)(number) | возвращает значение Атрибута по заданному индексу |

### Конструктор:

```
constructor()
```

## duplicate

создает копию [Attribute](Attribute)

```
duolicate(): Attribute
```

__Результат:__

Новый экземпляр [Attribute](Attribute)

## export

записывает Атрибут в буфер памяти

```
export(): Buffer
```

__Результат:__

DER представление Атрибута

## values

возвращает коллекцию значений Атрибута [AttributeValueCollection](AttributeValueCollection)

```
values(): AttributeValueCollection
```

__Результат:__

Коллекция значений Атрибута [AttributeValueCollection](AttributeValueCollection)

## values

возвращает значение Атрибута по заданному индексу

```
values(index: number): Buffer
```

__Результат:__

DER представление значения Атрибута