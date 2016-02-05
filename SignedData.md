# Класс SignedData

Представление `CMS SignedData`

```
class SignedData extends BaseObject 
```

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| content | [ISignedDataContent](ISignedDataContent) | Возвращает или задает содержимое подписи |
| policies | Array\<string\> | Возвращает или задает политики подписи |


### Методы

| Метод | Описание |
|---|---|
| [isDetached](#isdetached)() | Возвращает true если подпись открепленная |
| [certificates](#certificates)() | Возвращает коллекцию сертификатов |
| [signers](#signers)() | Возвращает коллекцию подписчиков |
| [load](#load)(string, [DataFormat](DataFormat)) | чтение подписи из файла |
| [import](#import)([Buffer](https://nodejs.org/dist/latest-v5.x/docs/api/buffer.html), [DataFormat](DataFormat)) | чтение подписи из памяти |
| [save](#save)(string, [DataFormat](DataFormat)) | сохранение подписи в файл |
| [export](#export)([DataFormat](DataFormat)) | сохранение подписи в память |
| [createSigner](#createsigner)([Certificate](Certificate), [Key](Key), string) | создает нового подписчика |
| [verify](#verify)([CertificateCollection](CertificateCollection)) | проверяет подпись |

## isDetached

Возвращает true если подпись открепленная

```
isDetached(): boolean
```

## certificates

Возвращает сертификат по индексу

```
certificates(index: number): Certificate
```

Возвращает коллекцию сертификатов

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| index | number | Индекс элемента в коллекции |

__Результат:__

Сертификат [Certificate](Certificate)

***

```
certificates(): CertificateCollection;
```

__Результат:__

Коллекция сертификатов [CertificateCollection](CertificateCollection)

## signers

Возвращает подписчика по индексу

```
signers(index: number): Signer
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| index | number | Индекс элемента в коллекции |

__Результат:__

Подписчик [Signer](Signer)

***

Возвращает коллекцию подписчиков

```
signers(): SignerCollection;
```

__Результат:__

Коллекция подписчиков [SignerCollection](SignerCollection)

__Пример:__

```
var trusted = require("trusted-crypto");

var cms = trusted.cms.SignedData.load("sigdoc.sig", trusted.DataFormat.PEM);
console.log(cms.isDetached()); // true
var signers = cms.signers();
for (var i = 0; i < signers.length; i++){           
    var signer = signers.items(i);
    console.log("Signer digest name:", signer.digestAlgorithm.name); // Signer digest name: sha1
}       
```

## load

Чтение подписи из файла

```
load(filename: string, format?: DataFormat): void
static load(filename: string, format?: DataFormat): SignedData
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| filename | string | Путь к файлу |
| format | [DataFormat](DataFormat) | Формат данных. Опционально. По умолчанию DER |

## import

Чтение подписи из памяти

```
import(buffer: Buffer, format?: DataFormat): void
static import(buffer: Buffer, format?: DataFormat): SignedData
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| filename | string | Путь к файлу |
| format | [DataFormat](DataFormat) | Формат данных. Опционально. По умолчанию DER |

## export

Сохранение подписи в память

```
export(format?: DataFormat): Buffer
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| format | [DataFormat](DataFormat) | Формат данных. Опционально. По умолчанию DER |

__Результат:__

Буфер памяти [Buffer](https://nodejs.org/dist/latest-v5.x/docs/api/buffer.html)

## save

Сохранение подписи в файл

```
save(filename: string, format?: DataFormat): void
```
__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| filename | string | Путь к файлу |
| format | [DataFormat](DataFormat) | Формат данных. Опционально. По умолчанию DER |

## createSigner

создает нового подписчика

```
createSigner(cert: Certificate, key: Key, digestName: string): Signer
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| cert | [Certificate](Certificate) | Сертификат подписчика |
| key | [Key](Key) | Формат данных. Опционально. По умолчанию DER |
| digestName | string | Имя хэш алгоритма |

__Результат:__

Новый экземпляр подписчика [Signer](Signer)

## verify

Проверяет подпись

```
verify(certs?: CertificateCollection): boolean
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| certs | [CertificateCollection](CertificateCollection) | Коллекция дополнительных сертификатов |

__Результат:__

Если подпись верна то результат будет `true`

## sign

Создает подпись

```
sign(): void
```