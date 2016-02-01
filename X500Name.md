# Класс X500Name

Класс для создания ASN.1 структуры X500Name.

### Методы:

| Метод | Описание |
|---|---|
| [setDNObject](#setdnobject) | Добавление DN в виде ассоциативного массива |
| [setDNString](#setdnstring) | Добавление публичного ключа |

### Конструктор:
```
X500Name() 
X500Name(dnparam : DNObject) 
X500Name(dnparam : string) 
```

## setDNObject
```
setDNObject(dnparam : DNObject)
```
Функция добавляет значение значение DN в виде ассоциативного массива.

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| dnparam | DNObject| ассоциативный массив параметров DN |

## setDNString
```
setDNString(dnparam : string)
```
Функция добавляет значение значение DN в виде ассоциативного массива.

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| dnparam | string | строка параметров DN |

### Примеры использования
```
var name1 = new trusted.pki.X500Name();
name1.setDNObject({
    C: "US", 
    O: "aaa", 
    CN: "http://example.com/"
});

var name2 = new trusted.pki.X500Name();
name2.setDNString("/C=US/O=aaa/OU=bbb/CN=foo@example.com");

```

