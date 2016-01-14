# Класс Certificate

Представление `X509` сертификата

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| version | number |  |
| serialNumber | string |  |
| notBefore | Date |  |
| notAfter | Date |  |
| issuerName | string |  |
| issuerFriendlyName | string |  |
| subjectName | string |  |
| subjectFriendlyName | string |  |
| thumbprint | string |  |
| keyUsage | number |  |
| type | number |  |

### Методы:

| Метод | Описание |
|---|---|
| [compare](#compare)([Certificate](Certificate)) | Сравнивает сертификаты |
| [equals](#equals)([Certificate](Certificate)) | Сравнивает сертификаты |
| [duplicate](#duplicate)() | Создает копию [Certificate](Certificate) |
| [hash](#hash)(string) |  |
| [load](#load)(string, DataFormat) |  |
| [import](#import)(Buffer, DataFormat) |  |
| [save](#save)(string, DataFormat) |  |
| [export](#export)(DataFormat) |  |

### Конструктор:

```
constructor()
```