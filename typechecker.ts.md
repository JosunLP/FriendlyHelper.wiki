# Class: Type checker

## Table of contents

### Constructors

- [constructor](#constructor)

### Methods

- [isArray](#isarray)
- [isBoolean](#isboolean)
- [isDate](#isdate)
- [isEmpty](#isempty)
- [isEnum](#isenum)
- [isFunction](#isfunction)
- [isNotEmpty](#isnotempty)
- [isNull](#isnull)
- [isNullOrUndefined](#isnullorundefined)
- [isNullOrUndefinedOrEmpty](#isnullorundefinedorempty)
- [isNumber](#isnumber)
- [isObject](#isobject)
- [isString](#isstring)
- [isUndefined](#isundefined)

## Constructors

### constructor

• **new TypeChecker**()

## Methods

### isArray

▸ **isArray**(`value`): `boolean`

Determines whether array is

**`example`**
```
isArray([])
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if array

#### Defined in

[typechecker.ts:58](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L58)

___

### isBoolean

▸ **isBoolean**(`value`): `boolean`

Determines whether boolean is

**`example`**
```
isBoolean(true)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if boolean

#### Defined in

[typechecker.ts:44](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L44)

___

### isDate

▸ **isDate**(`value`): `boolean`

Determines whether date is

**`example`**
```
isDate(new Date())
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `Date` |

#### Returns

`boolean`

true if date

#### Defined in

[typechecker.ts:198](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L198)

___

### isEmpty

▸ **isEmpty**(`value`): `boolean`

Determines whether empty is

**`example`**
```
isEmpty("")
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if empty

#### Defined in

[typechecker.ts:156](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L156)

___

### isEnum

▸ **isEnum**(`value`): `boolean`

Determines whether enum is

**`example`**
```
isEnum(Enum.A)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if enum

#### Defined in

[typechecker.ts:184](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L184)

___

### isFunction

▸ **isFunction**(`value`): `boolean`

Determines whether function is

**`example`**
```
isFunction(() => {})
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if function #

#### Defined in

[typechecker.ts:86](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L86)

___

### isNotEmpty

▸ **isNotEmpty**(`value`): `boolean`

Determines whether not empty is

**`example`**
```
isNotEmpty("")
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if not empty

#### Defined in

[typechecker.ts:170](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L170)

___

### isNull

▸ **isNull**(`value`): `boolean`

Determines whether null is

**`example`**
```
isNull(null)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if null

#### Defined in

[typechecker.ts:114](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L114)

___

### isNullOrUndefined

▸ **isNullOrUndefined**(`value`): `boolean`

Determines whether null or undefined is

**`example`**
```
isNullOrUndefined(null)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if null or undefined

#### Defined in

[typechecker.ts:128](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L128)

___

### isNullOrUndefinedOrEmpty

▸ **isNullOrUndefinedOrEmpty**(`value`): `boolean`

Determines whether null or undefined or empty is

**`example`**
```
isNullOrUndefinedOrEmpty(null)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if null or undefined or empty

#### Defined in

[typechecker.ts:142](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L142)

___

### isNumber

▸ **isNumber**(`value`): `boolean`

Determines whether number is

**`example`**
```
isNumber(1)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if number

#### Defined in

[typechecker.ts:30](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L30)

___

### isObject

▸ **isObject**(`value`): `boolean`

Determines whether object is

**`example`**
```
isObject({})
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `object` |

#### Returns

`boolean`

true if object

#### Defined in

[typechecker.ts:72](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L72)

___

### isString

▸ **isString**(`value`): `boolean`

Determines whether string is

**`example`**
```
isString("")
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if string

#### Defined in

[typechecker.ts:16](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L16)

___

### isUndefined

▸ **isUndefined**(`value`): `boolean`

Determines whether undefined is

**`example`**
```
isUndefined(undefined)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `value` | `undefined` |

#### Returns

`boolean`

true if undefined

#### Defined in

[typechecker.ts:100](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/typechecker.ts#L100)
