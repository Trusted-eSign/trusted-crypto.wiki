# Класс Oid

Представление `ASN1` `OBJECT_IDENTIFIER`

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| value | string | Возвращает текстовое представление значения OID |
| longName | string | Возвращает длинное имя OID |
| shortName | string | Возвращает короткое имя OID |

### Конструктор:

```
constructor(oid: string)
```

__Параметры:__

| Название | Тип | Описание |
|---|---|---|
| oid | string | текстовое значение OID |

_Пример:_

```
var oid = new trusted.Pki.Oid("2.5.4.3");
console.log(oid.longName);    // commonName
console.log(oid.shortName);   // CN
console.log(oid.value);       // 2.5.4.3
```