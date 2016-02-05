# Класс CipherKeyManager

Класс для организации хранилища ключей под используемый алгоритм шифрования.

- Поддерживаемые имена симметричного шифрования: 'des', 'des-ede', 'des-ede3'.
- Поддерживаемые имена асимметричного шифрования: 

### Свойства:

| Название | Тип | Описание |
|---|---|---|
| [getDesKey](#getDesKey) | DES_key_schedule | возвращает ключ шифрования |
| [getNumberKeys](#getNumberKeys) | number | возвращает кол-во ключей в хранилище |

### Методы:

| Метод | Описание |
|---|---|
| [generateDesKey](#generateDesKey) | генерация ключа шифрования для алгоритма DES |
| [clearCipherKeyManager](#clearCipherKeyManager) | очистка хранилища ключей |

### Конструктор:

```
CipherKeyManager(сipherAlgName : string)
```
Конструктор класса для хранения ключей шифрования. В качестве параметра передается наименование алгоритма шифрования, например, 'des' или 'des-ede3'.

## generateDesKey
```
generateDesKey() 
generateDesKey(numKey : number) 
```
функция генерирует ключ для алгоритма DES (ключ имеет тип DES_key_schedule). В зависимости от используемого алгоритма хранилище может быть создано для одного или трех ключей.  Функция generateDesKey() генерирует ключ и заполняет массив (заполнение осуществляется циклически с замещением). Параметр функции numKey позволяет указать номер ключа. При внесении ключа в keyManager осуществляется его проверка на битность.

###Пример использования:
```
var km = new СipherKeyManager('des-ede3')
km.generateDesKey(1)
km.generateDesKey(2)
km.generateDesKey(3)
```
## getDesKey(numKey: number)
```
getDesKey() : DES_key_schedule
getDesKey(numKey : number) : DES_key_schedule
```
функция возвращает ключ в виде структуры DES_key_schedule из хранилища ключей. При отсутствии параметра возвращается первый найденный ключ и -1 в случае пустого массива. При указании номера ключа возвращается ключ или -1, если он не был сгенерирован.

## getNumberKeys()
```
getNumberKeys() : number
```
функция возвращает количество ключей из массива keyManager и 0 - в случае его пустоты.

## clearCipherKeyManager()
```
clearCipherKeyManager() 
```
функция выполняет очистку менеджера ключей.