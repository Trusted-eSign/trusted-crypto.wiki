# Класс CertificationRequest

Класс для создания ASN.1 структуры CertificationRequest, которая представлена как:
CertificationRequest ::= SEQUENCE {
   certificationRequestInfo CertificationRequestInfo,
   signatureAlgorithm       AlgorithmIdentifier{{ SignatureAlgorithms }},
   signature                BIT STRING }

### Свойства:

| Свойство | Описание |
|---|---|
| [getPEMString](#getPEMString) | Получение запроса  на сертификат |

### Методы:

| Метод | Описание |
|---|---|
| [sign](#sign) | Подпись запроса |

### Конструктор:
```
CertificationRequest(csrinfo : CertificationRequestInfo)
```





