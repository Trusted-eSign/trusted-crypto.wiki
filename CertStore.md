# Класс CertStore

Класс для организации стека хранилищ сертификатов и ключей. Организуется кэш (JSON) для формирования описателей объектов хранения.

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| [getCertStore](#getCertStore) | string | возвращает массив хранилищ в стеке |
| [serialNumber](#serialnumber) | string | возвращает серийный номер сертификата |

### Методы:

| Метод | Описание |
|---|---|
| [addCertStore](#addcertstore) | Добавление хранилища в стек |
| [removeСertStore](#removecertstore) | Удаление выбранного хранилища из стека |
| [createCache](#createcache) | Создание кэша стека хранилищ (JSON) |
| [reloadСertStoreByCaсhe](#reloadcertstorebycaсhe) | Создание стека хранилищ на основе кэша (JSON) |

### Конструктор:
```
CertStore() 
CertStore(pvdType : string) 
CertStore(pvdType : string, pvdURI : string) 
```
Конструктор создает стек хранилищ сертификатов и формирует или считывает кэш (JSON).

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| pvdType | string | тип провайдера хранилища ("pvdSystem" - системное (файловое) хранилище, "pvdMSCrypto" - хранилище Windows, "pvdCryptoPro" - хранилище КриптоПро, "pvdTCL" - хранилище TCL) |
| pvdURI | string | путь к месторасположению хранилища (опционально) |

## addCertStore
```
addCertStore(pvdType : string)
addCertStore(pvdType : string, pvdURI : string)
```
Функция добавляет хранилище нового типа в стек.

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| pvdType | string | тип провайдера хранилища |
| pvdURI | string | путь к месторасположению хранилища (опционально) |

## removeСertStore
```
removeСertStore(pvdType : string)
```
Функция удаляет хранилище указанного типа из стека.

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| pvdType | string | тип провайдера хранилища |

## createCache
```
createCache(cacheURI : string)
```
Функция создает пустую структуру кэша (JSON) по указанному пути.

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| cacheURI | string | путь к файлу кэша |

## reloadСertStoreByCaсhe
```
reloadСertStoreByCaсhe(cacheURI : string)
reloadСertStoreByCaсhe(cacheURI : string, pvdType : string,)
```
Функция воссоздает стек хранилищ на основе записей в кэше (JSON). Если указан pvdType, то происходит перечитывание кэша только в рамках хранилища указанного типа.

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| cacheURI | string | путь к файлу кэша |
| pvdType | string | тип провайдера хранилища |

## getCertStore
```
getCertStore()
```
Функция возвращает строковый массив хранили.




