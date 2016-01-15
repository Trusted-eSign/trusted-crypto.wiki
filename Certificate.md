# Класс Certificate

Представление `X509` сертификата

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| [version](#version) | number | возвращает версию сертификата |
| [serialNumber](#serialnumber) | string | возвращает серийный номер сертификата |
| notBefore | Date | возвращает время с которого сертификат считается действительным |
| notAfter | Date | возвращает время до которого сертификат считается действительным |
| issuerName | string | возвращает полное имя издателя сертификата |
| issuerFriendlyName | string | возвращает пользовательское имя издателя сертификата |
| subjectName | string | возвращает полное имя владельца сертификата |
| subjectFriendlyName | string | возвращает время с которого сертификат считается действительным |
| [thumbprint](#thumbprint) | string | возвращает отпечаток сертификата SHA-1 |
| [keyUsage](#keyusage) | number | возвращает набор флагов [KeyUsageFlags](KeyUsageFlags), задающих назначение ключа сертификата |
| [type](#keyusage) | number | возвращает тип сертификата |

### Методы:

| Метод | Описание |
|---|---|
| [compare](#compare)([Certificate](Certificate)) | сравнение сертификатов |
| [equals](#equals)([Certificate](Certificate)) | сравнение сертификатов |
| [duplicate](#duplicate)() | создает копию [Certificate](Certificate) |
| [hash](#hash)(string) | вычисление значения хэша сертификата |
| [load](#load)(string, DataFormat) | чтение сертификата из файла |
| [import](#import)(Buffer, DataFormat) | чтение сертификата из памяти |
| [save](#save)(string, DataFormat) | сохранение сертификата в файл |
| [export](#export)(DataFormat) | сохранение сертификата в память |

### Конструктор:

```
constructor()
```

## version

возвращает версию сертификата

- результат 2 для Сертификата версии v3 ([RFC 5280](http://rfc2.ru/5280.rfc/12#p4.1.2.1))

## serialNumber

возвращает серийный номер сертификата

- результат представляется в HEX формате

## thumbprint

возвращает отпечаток сертификата SHA-1

- результат представляется в HEX формате

## keyUsage

возвращает набор флагов [KeyUsageFlags](KeyUsageFlags), задающих назначение ключа сертификата

