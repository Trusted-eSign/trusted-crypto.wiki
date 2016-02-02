# Класс Cipher

Класс для выполнения операций шифрования/расшифрования.

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| [getInitializationVector](#getInitializationVector) | string | возвращает вектор инициализации |
| [getInitializationVectorLength](#getInitializationVectorLength) | number | возвращает размер вектора инициализации |
| [getState](#getState) | string | возвращает состояние инициализации |
| [getAlgorithm](#getAlgorithm) | string | возвращает алгоритм шифрования |



### Методы:

| Метод | Описание |
|---|---|
| [encrypt](#encrypt) | шифрование |
| [decrypt](#decrypt) | расшифрование |
| [setInitializationVector](#setInitializationVector) | устанавливает вектор инициализации |

### Конструктор:

```
cipher()
```

## setInitializationVector
```
setInitializationVector(iv : string) 
```
функция устанавливает вектор инициализации.

## getInitializationVector
```
getInitializationVector() : string
```
функция возвращает вектор инициализации.

## getInitializationVectorLength
```
getInitializationVectorLength() : number
```
функция возвращает размер вектора инициализации, устанавливаемый функцией  setInitializationVector или 0 если используется режим "ECB".

## getState
```
getState() : number
```
функция возвращает состояние инициализации: 0 - UNINITIALIZED, 1 - ENCRYPT, 2 - DECRYPT.

## getAlgorithm
```
getAlgorithm() : string
```
функция возвращает алгоритм шифрования. По умолчанию задан алгоритм "DES".

