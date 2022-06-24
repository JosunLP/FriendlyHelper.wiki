# Class: Encryption

Encryption

## Table of contents

### Constructors

- [constructor](#constructor)

### Methods

- [decryptAES](#decryptaes)
- [decryptSymmetric](#decryptsymmetric)
- [encryptAES](#encryptaes)
- [encryptSymmetric](#encryptsymmetric)
- [generateSymetricKey](#generatesymetrickey)

## Constructors

### constructor

• **new Encryption**()

## Methods

### decryptAES

▸ **decryptAES**(`val`, `key`): `string`

Decrypts aes

**`info`** This method implements the AES-JS library -> https://www.npmjs.com/package/aes-js

**`example`**
```
let encrypted = Encryption.encryptAES("Hello World", "password");
let decrypted = Encryption.decryptAES(encrypted, "password");
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `val` | `string` |
| `key` | `string` |

#### Returns

`string`

aes decrypted string

#### Defined in

[encryption.ts:110](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/encryption.ts#L110)

___

### decryptSymmetric

▸ **decryptSymmetric**(`a`, `key`): `string`

Decrypts symmetric

**`waring`** This method is not secure.

it is only used for testing purposes. It uses a simple XOR encryption.

**`example`**
```
let encrypted = Encryption.encryptSymmetric("Hello World", "password");
let decrypted = Encryption.decryptSymmetric(encrypted, "password");
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `string` |
| `key` | `string` |

#### Returns

`string`

decrypted string

#### Defined in

[encryption.ts:49](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/encryption.ts#L49)

___

### encryptAES

▸ **encryptAES**(`val`, `key`): `string`

Encrypts aes

**`info`** This method implements the AES-JS library -> https://www.npmjs.com/package/aes-js

**`example`**
```
let encrypted = Encryption.encryptAES("Hello World", "password");
let decrypted = Encryption.decryptAES(encrypted, "password");
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `val` | `string` |
| `key` | `string` |

#### Returns

`string`

aes encrypted string

#### Defined in

[encryption.ts:88](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/encryption.ts#L88)

___

### encryptSymmetric

▸ **encryptSymmetric**(`a`, `key`): `string`

Encrypts symmetric

**`waring`** This method is not secure.

it is only used for testing purposes. It uses a simple XOR encryption.

**`example`**
```
let encrypted = Encryption.encryptSymmetric("Hello World", "password");
let decrypted = Encryption.decryptSymmetric(encrypted, "password");
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `a` | `string` |
| `key` | `string` |

#### Returns

`string`

encrypted string

#### Defined in

[encryption.ts:25](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/encryption.ts#L25)

___

### generateSymetricKey

▸ **generateSymetricKey**(): `string`

Generates symetric key

**`example`**
```
let key = Encryption.generateSymetricKey();
```

#### Returns

`string`

symetric key

#### Defined in

[encryption.ts:66](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/encryption.ts#L66)
