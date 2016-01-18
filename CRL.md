# Класс CRL

Представление `X509_CRL` списков отзыва сертификата

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| [getEncoded](#getencoded) | string | возвращает ASN.1 объект CRL в DER кодировке |
| [getThisUpdate](#getthisupdate) | string | возвращает дату выпуска текущего CRL |
| [getNextUpdate](#getNextUpdate) | string | возвращает дату выпуска следующей версии CRL |
| [getVersion](#getVersion) | number | возвращает версию CRL |
| [hashCode](#hashCode) | number | возвращает хэш-код текущей декодированной версии CRL |
| [getSignature](#getSignature) | string | возвращает значение подписи (бинарные данные) |
| [getSigAlgParams](#getSigAlgParams) | string | возвращает в DER кодировке параметры алгоритма подписи |
| [getSigAlgOID](#getSigAlgOID) | string | возвращает OID алгоритма подписи CRL |
| [getSigAlgName](#getSigAlgName) | string | возвращает имя алгоритма подписи CRL |
| [getRevokedCertificate](#getRevokedCertificate) | RevokedCertificate | возвращает список отозванных сертификатов |
| [getSigAlgName](#getSigAlgName) | string | возвращает имя алгоритма подписи CRL |

### Методы:

| Метод | Описание |
|---|---|
| [equals](#equals) | сравнение CRL |
| [read](#read) | чтение CRL |
| [write](#write) | сохранение CRL |
| [duplicate](#duplicate) | создание копии CRL |

### Конструктор:

```
constructor()
```

## getEncoded
возвращает ASN.1 объект CRL в DER кодировке

## getThisUpdate
Возвращает дату выпуска текущей версии CRL. В ASN.1 она определена как:
 thisUpdate   ChoiceOfTime
 ChoiceOfTime ::= CHOICE {
     utcTime        UTCTime,
     generalTime    GeneralizedTime }
 
## getNextUpdate
Возвращает дату выпуска следующей версии CRL.

## getVersion
Возвращает версию (числовое значение) CRL. В ASN.1 она определена как:
 version    Version OPTIONAL,
             -- if present, must be v2
 Version  ::=  INTEGER  {  v1(0), v2(1), v3(2)  }
             -- v3 does not apply to CRLs but appears for consistency
             -- with definition of Version for certs
 
## hashCode
Возвращает хэш-код текущей декодированной версии CRL.

## getSignature
Возвращает значение подписи CRL (битовый массив). В ASN.1 оно определено как:
 signature     BIT STRING
 
















