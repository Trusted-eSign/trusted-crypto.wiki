# Класс Cipher

Класс для выполнения операций шифрования/расшифрования.
Алгоритмы шифрования разделены на категории:
- Симметричное шифрование.

  | Алгоритм | Наименование режима | Параметры |
  |---|---|---|
  | DES | des-ecb | inBuffer, outBuffer, lengthBlock, desKey |
  | DES | des-ede | inBuffer, outBuffer, lengthBlock, desKey, ivec |
  | DES | des-ede3 | inBuffer, outBuffer, lengthBlock, desKey1, desKey2, desKey3, ivec |
  | DES | des-ede-ecb | inBuffer, outBuffer, lengthBlock, desKey, ivec |
  | DES | des-ede3-ecb | inBuffer, outBuffer, lengthBlock, desKey1, desKey2, desKey3, ivec |
  | DES | des-cfb1 | inBuffer, outBuffer, lengthBlock, desKey, ivec, num |
  | DES | des-cfb8 | inBuffer, outBuffer, lengthBlock, desKey, ivec, num |
  | DES | des-cfb64 | inBuffer, outBuffer, lengthBlock, desKey, ivec, num |
  | DES | des-ede-cfb64 | inBuffer, outBuffer, lengthBlock, desKey, ivec, num |
  | DES | des-ede3-cfb1 | inBuffer, outBuffer, lengthBlock, desKey1 , desKey2, desKey2, ivec, num |
  | DES | des-ede3-cfb8 | inBuffer, outBuffer, lengthBlock, desKey1 , desKey2, desKey2, ivec, num |
  | DES | des-ede3-cfb64 | inBuffer, outBuffer, lengthBlock, desKey1 , desKey2, desKey2, ivec, num |
  | DES | des-ofb | inBuffer, outBuffer, lengthBlock, ivec, num |
  | DES | des-ede3-ofb | inBuffer, outBuffer, lengthBlock, desKey1, desKey2, desKey3, ivec, num |
  | DES | des-cbc | inBuffer, outBuffer, lengthBlock, desKey, ivec |
  | DES | des-ede-cbc | inBuffer, outBuffer, lengthBlock, desKey, ivec |
  | DES | des-ede3-cbc | inBuffer, outBuffer, lengthBlock, desKey1, desKey2, desKey3, ivec |

  Параметры:
      inBuffer : Buffer - входной буфер шифруемых данных,
      outBuffer : Buffer - выходной буфер с зашифрованными данными,
      lengthBlock : number - размер данных для шифрования,
      desKey (desKey1, desKey2, desKey3) : DES_key_schedule - ключи шифрования,
      ivec : DES_cblock - вектор инициализации,
      num : number - число используемых байт последнего блока для шифрования.

  Режимы:
      ECB - режим электронной шифровальной книги Electronic Codebook Mode.
      CBC - режим сцепления шифрованных блоков Cipher Block Chaining Mode.
      CFB - режим шифрованной обратной связи Cipher Feedback Mode.
      OFB - режим обратной связи по выходу Output Feedback Mode.

- Ассиметричное шифрование.


### Свойства:

| Название | Тип | Описание |
|---|---|---|
| [getInitializationVector](#getInitializationVector) | DES_cblock | возвращает вектор инициализации |
| [getInitializationVectorLength](#getInitializationVectorLength) | number | возвращает размер вектора инициализации |
| [getState](#getState) | string | возвращает состояние инициализации |
| [getAlgorithm](#getAlgorithm) | string | возвращает алгоритм шифрования |
| [getMode](#getMode) | string | возвращает режим шифрования |


### Методы:

| Метод | Описание |
|---|---|
| [generateDesKey](#generateDesKey) | генерация ключа шифрования |
| [checkDesKey](#checkDesKey) | проверка сложности ключа |
| [encrypt](#encrypt) | шифрование |
| [decrypt](#decrypt) | дешифрование |
| [setInitializationVector](#setInitializationVector) | устанавливает вектор инициализации |
| [setAlgorithm](#setAlgorithm) | устанавливает алгоритм шифрования |
| [setMode](#setMode) | устанавливает режим шифрования |
| [initCipher](#initCipher) | устанавливает режим шифрования |

### Конструктор:

```
cipher()
cipher(сipherSuite : string)
```
Конструктор класса шифрования/расшифрования. Если используется конструктор с параметром, то происходит инициализация контекста шифрования для указанного алгоритма.

###Пример использования:
```
var cr = new trusted.Pki.cipher('des-ede-ecb')
var alg = cr.getAlgorithm() //Возвращает 'DES'
var mode = cr.getMode() //Возвращает 'ECB'
```
## generateDesKey
```
generateDesKey() 
generateDesKey(numKey : number) 
```
функция генерирует ключ и заносит его в массив cipherKeyManager (массив имеет тип DES_key_schedule). В зависимости от используемого алгоритма в качестве параметра может использоваться один или три ключа.  Функция generateDesKey() генерирует ключ и заполняет массив (заполнение осуществляется циклически с замещением). Параметр функции numKey позволяет указать номер ключа. При внесении ключа в keyManager осуществляется его проверка на битность.

###Пример использования:
```
var cr = new trusted.Pki.cipher('des-ede-ecb')
var km = new cipherKeyManager('ede3')
km.generateDesKey(1)
km.generateDesKey(2)
km.generateDesKey(3)
```
## getKeyFromKeyManager(numKey: number)
```
getKeyFromKeyManager() : DES_key_schedule
getKeyFromKeyManager(numKey : number) : DES_key_schedule
```
функция возвращает ключ в виде структуры DES_key_schedule из массива менеджера ключей. При отсутствии параметра возвращается первый найденный ключ и -1 в случае пустого массива. При указании номера ключа возвращается ключ или -1, если он не был сгенерирован.

## getNumberKeys()
```
getNumberKeys() : number
```
функция возвращает количество ключей из массива keyManager и 0 - в случае его пустоты.

## clearKeyManager()
```
clearKeyManager() 
```
функция выполняет очистку менеджера ключей.

## setInitializationVector
```
setInitializationVector(iv : DES_cblock) 
```
функция устанавливает вектор инициализации в контекст алгоритма шифрования.

## getInitializationVector
```
getInitializationVector() : DES_cblock
```
функция возвращает вектор инициализации из контекста алгоритма шифрования.

## getInitializationVectorLength
```
getInitializationVectorLength() : number
```
функция возвращает размер вектора инициализации, устанавливаемый функцией  setInitializationVector.

## setCipherSuite
```
setCipherSuite(сipherSuite : string) 
```
функция производит инициализацию контекста шифрования для указанного алгоритма. сipherAlgorithm - наименование алгоритма и режима.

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

## encrypt
```
encrypt(inBuffer : Buffer, outBuffer: Buffer)  
```
функция выполняет шифрование данных.

###Пример использования:
```
var cr = new trusted.Pki.cipher('des-ede3-ecb')
var km = new keyManager('ede3')
km.generateDesKey(1)
km.generateDesKey(2)
km.generateDesKey(3)


```


## decrypt
```
decrypt(inBuffer : Buffer, outBuffer: Buffer) 
```
функция выполняет дешифрование данных.

