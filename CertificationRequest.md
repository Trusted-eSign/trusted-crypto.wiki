# Класс CertificationRequest

Класс для создания ASN.1 структуры CertificationRequest, которая представлена как:
CertificationRequest ::= SEQUENCE {
   certificationRequestInfo CertificationRequestInfo,
   signatureAlgorithm       AlgorithmIdentifier{{ SignatureAlgorithms }},
   signature                BIT STRING }


### Методы:

| Метод | Описание |
|---|---|
| [setSubject](#setsubject) | Добавление DN |
| [setSubjectPublicKey](#setsubjectpublickey) | Добавление публичного ключа |

### Конструктор:
```
CertificationRequest(csrinfo : CertificationRequestInfo)
```





