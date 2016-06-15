##### Класс Signer

```
class Signer : SSLObject
```

###### Свойства:

Свойство | Описание 
---|---
 Handle<[SignerAttributeCollection](#signerattributecollection)> [signedAttributes()](#signedattributes()) | Возвращает коллекцию подписанных атрибутов 
| Handle<[Attribute](#Attribute)> [signedAttributes(int index)](#signedattributes(int index)) | Возвращает подписанный атрибут по индексу index |
| Handle<[Attribute](#Attribute)> [signedAttributes](#signedAttributes)(int index, int location) | Возвращает подписанный атрибут по индексу index |
| Handle<[Attribute](#Attribute)> [signedAttributes](#signedAttributes)(Handle<OID> oid) | Возвращает подписанный атрибут по идентификатору oid |
| Handle<[Attribute](#Attribute)> [signedAttributes](#signedAttributes)(Handle<OID> oid, int location) | Возвращает подписанный атрибут по идентификатору oid |
| Handle<[SignerAttributeCollection](#SignerAttributeCollection)> unsignedAttributes() | Возвращает коллекцию неподписанных атрибутов |
| Handle<Attribute> [unsignedAttributes](#unsignedAttributes)(int index) | Возвращает неподписанный атрибут по индексу index |
| Handle<[Attribute](#Attribute)> [unsignedAttributes](#unsignedAttributes)(int index, int location) | Возвращает неподписанный атрибут по индексу index |
| Handle<[Attribute](#Attribute)> [unsignedAttributes](#unsignedAttributes)(Handle<OID> oid) | Возвращает неподписанный атрибут по идентификатору oid |
| Handle<[Attribute](#Attribute)> [unsignedAttributes](#unsignedAttributes)(Handle<OID> oid, int location) | Возвращает неподписанный атрибут по идентификатору oid |

### Методы:

| Метод | Описание |
|---|---|
| void [setCertificate](#setCertificate)(Handle<[Certificate](#Certificate)> cert) | Установка сертификата подписчика |
| Handle<[Certificate](#Certificate)> [getCertificate](#getCertificate)() | Получение сертификата подписчика |
| Handle<std::string> [getSignature](#getSignature)() | Получение подписи из CMS-пакета |
| Handle<Algorithm> [getSignatureAlgorithm](#getSignatureAlgorithm)() | Получение алгоритма подписи |
| Handle<Algorithm> [getDigestAlgorithm](#getDigestAlgorithm)() | Получение алгоритма операции хэширования |
| void [sign](#sign)() | Создание подписи | 
| bool [verify](#verify)() | Проверка подписи |
| bool [verify](#verify)(Handle<Bio> content) | Проверка подписи контента из буфера content |
| Handle<[CertificateId](#CertificateId)> [getCertificateId](#getCertificateId)() | Получение серийного номера сертификата подписчика |

## signedAttributes1[()]

возвращает коллекцию подписанных атрибутов

```
Handle<SignerAttributeCollection> signedAttributes()
```

__Результат:__

Коллекция атрибутов [SignerAttributeCollection](SignerAttributeCollection (C plus plus))

## signedAttributes2[(int index)]

возвращает коллекцию подписанных атрибутов

```
Handle<SignerAttributeCollection> signedAttributes()
```

__Результат:__

Коллекция атрибутов [SignerAttributeCollection](SignerAttributeCollection (C plus plus))





## unsignedAttributes

возвращает коллекцию неподписанных атрибутов

```
unsignedAttributes(): SignerAttributeCollection
```

__Результат:__

Коллекция атрибутов [SignerAttributeCollection](SignerAttributeCollection)