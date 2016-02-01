# Класс Signer

Представление `CMS SignerInfo`

```
class Signer extends BaseObject
```

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| certificate | [Certificate](Certificate) | Задает или возвращает сертификат подписчика |
| digestAlgorithm | [Algorithm](Algorithm) | Возвращает хэш алгоритм проверки содержимого |

### Методы:

| Метод | Описание |
|---|---|
| [signedAttributes](#signedattributes)([SignerAttributeCollection](SignerAttributeCollection)) | Возвращает коллекцию подписанных атрибутов |
| [unsignedAttributes](#unsignedattributes)([SignerAttributeCollection](SignerAttributeCollection)) | Возвращает коллекцию неподписанных атрибутов |

## signedAttributes

возвращает коллекцию подписанных атрибутов

```
signedAttributes(): SignerAttributeCollection
```

__Результат:__

Коллекция атрибутов [SignerAttributeCollection](SignerAttributeCollection)

## unsignedAttributes

возвращает коллекцию неподписанных атрибутов

```
unsignedAttributes(): SignerAttributeCollection
```

__Результат:__

Коллекция атрибутов [SignerAttributeCollection](SignerAttributeCollection)