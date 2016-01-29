# Класс SignedData

Представление `CMS SignedData`

```
class SignedData extends object.BaseObject 
```

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| content | [ISignedDataContent](ISignedDataContent) | Возвращает или задает содержимое подписи |
| policies | Array\<string\> | Возвращает или задает политики подписи |


### Методы

| Метод | Описание |
|---|---|
| [isDetached](#isвetached)() | Возвращает true если подпись открепленная |
| [certificates](#certificates)() | Возвращает коллекцию сертификатов |
| [signers](#signers)() | Возвращает коллекцию подписчиков |
| [load](#load)(string, DataFormat) | чтение подписи из файла |
| [import](#import)(Buffer, DataFormat) | чтение подписи из памяти |
| [save](#save)(string, DataFormat) | сохранение подписи в файл |
| [export](#export)(DataFormat) | сохранение подписи в память |
| [createSigner](#createsigner)(Certificate, Key, string) | создает нового подписчика |
| [verify](#verify)(CertificateCollection) | проверяет подпись |