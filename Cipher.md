# Класс Cipher

Класс для выполнения операций шифрования/расшифрования.
Алгоритмы шифрования разделены на категории:
- Симметричное шифрование.
  | Алгоритм | Наименование режима | Параметры |
  |---|---|---|
  | DES | des-ecb | inBuffer, outBuffer, lengthBlock, desKey |
  | DES | des-ede |  |
  | DES | des-ede3 |  |
  | DES | des-ede-ecb |  |
  | DES | des-ede3-ecb |  |
  | DES | des-cfb1 |  |
  | DES | des-cfb8 |  |
  | DES | des-cfb64 |  |
  | DES | des-ede-cfb64 |  |
  | DES | des-ede3-cfb1 |  |
  | DES | des-ede3-cfb8 |  |
  | DES | des-ede3-cfb64 |  |
  | DES | des-ofb |  |
  | DES | des-ede3-ofb |  |
  | DES | des-cbc |  |
  | DES | des-ede-cbc |  |
  | DES | des-ede3-cbc | inBuffer, outBuffer, lengthBlock, desKey1 , desKey2, iv |
  | DES | desx-cbc |  |

- Ассиметричное шифрование.


### Свойства:

| Название | Тип | Описание |
|---|---|---|
| [getInitializationVector](#getInitializationVector) | string | возвращает вектор инициализации |
| [getInitializationVectorLength](#getInitializationVectorLength) | number | возвращает размер вектора инициализации |
| [getState](#getState) | string | возвращает состояние инициализации |
| [getAlgorithm](#getAlgorithm) | string | возвращает алгоритм шифрования |
| [getMode](#getMode) | string | возвращает режим шифрования |


### Методы:

| Метод | Описание |
|---|---|
| [encryptInit](#encryptInit) | обнуление структуры контекста и новая инициализация |
| [encryptUpdate](#encryptUpdate) | шифрование |
| [encryptFinal](#encryptFinal) | завершение процесса шифрования |
| [setInitializationVector](#setInitializationVector) | устанавливает вектор инициализации |
| [setAlgorithm](#setAlgorithm) | устанавливает алгоритм шифрования |
| [setMode](#setMode) | устанавливает режим шифрования |
| [initCipher](#initCipher) | устанавливает режим шифрования |

### Конструктор:

```
cipher()
cipher(CipherSuite : string)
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
функция возвращает алгоритм шифрования. Например, "DES".

## getMode
```
getMode() : string
```
функция возвращает режим шифрования. 

## setMode
```
setMode(chipherMode : string) 
```
функция возвращает режим шифрования. Например, "CBC".



