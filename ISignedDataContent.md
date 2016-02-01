# ISignedDataContent

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| type | [SignedDataContentType](#signeddatacontenttype) | Возвращает или задает содержимое подписи |
| data | [Buffer](https://nodejs.org/dist/latest-v5.x/docs/api/buffer.html) | string | Содержимое документа подписи  |

- тип `data` зависит от значения поля `type`. Если тип `url`, то `data` будет хранить путь к документу. Если тип `buffer`, то `data` будет хранить документу.

##SignedDataContentType

| Название | Значение | Описание |
|---|---|---|
| url | 0 | Содержимое подписи расположено по ссылке |
| buffer | 1 | Содержимое подписи находится в памяти |