# Class: String controller

## Table of contents

### Constructors

- [constructor](#constructor)

### Methods

- [capitalise](#capitalise)
- [clean](#clean)
- [decapitalise](#decapitalise)
- [getArrayFromString](#getarrayfromstring)
- [getStringFromArray](#getstringfromarray)
- [htmlRemoveComents](#htmlremovecoments)
- [htmlRemoveScript](#htmlremovescript)
- [htmlSanitize](#htmlsanitize)
- [purgeAll](#purgeall)
- [purgeDangerousCharacters](#purgedangerouscharacters)
- [purgeHtml](#purgehtml)
- [purgeJson](#purgejson)
- [purgeMarkdown](#purgemarkdown)
- [purgeSql](#purgesql)
- [purgeXmltags](#purgexmltags)
- [toCamelCase](#tocamelcase)
- [toKebabCase](#tokebabcase)
- [toLowercase](#tolowercase)
- [toSnakeCase](#tosnakecase)
- [toUppercase](#touppercase)
- [xmlRemoveCdata](#xmlremovecdata)
- [xmlRemoveComents](#xmlremovecoments)
- [xmlRemoveScript](#xmlremovescript)

## Constructors

### constructor

• **new StringController**()

## Methods

### capitalise

▸ **capitalise**(`str`): `string`

Capitalise string controller

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

Capitalise

#### Defined in

[string.ts:222](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L222)

___

### clean

▸ **clean**(`str`): `string`

Cleans string controller

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

clean

#### Defined in

[string.ts:152](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L152)

___

### decapitalise

▸ **decapitalise**(`str`): `string`

Decapitalise string controller

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

decapitalise

#### Defined in

[string.ts:231](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L231)

___

### getArrayFromString

▸ **getArrayFromString**(`str`): `string`[]

Gets array from string

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`[]

array from string

#### Defined in

[string.ts:213](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L213)

___

### getStringFromArray

▸ **getStringFromArray**(`array`): `string`

Gets string from array

#### Parameters

| Name | Type |
| :------ | :------ |
| `array` | `string`[] |

#### Returns

`string`

string from array

#### Defined in

[string.ts:204](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L204)

___

### htmlRemoveComents

▸ **htmlRemoveComents**(`str`): `string`

Htmls remove coments

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

remove coments

#### Defined in

[string.ts:79](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L79)

___

### htmlRemoveScript

▸ **htmlRemoveScript**(`str`): `string`

Htmls remove script

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

remove script

#### Defined in

[string.ts:88](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L88)

___

### htmlSanitize

▸ **htmlSanitize**(`str`): `string`

Htmls sanitize

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

sanitized string

#### Defined in

[string.ts:70](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L70)

___

### purgeAll

▸ **purgeAll**(`str`): `string`

Purges all

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

all

#### Defined in

[string.ts:195](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L195)

___

### purgeDangerousCharacters

▸ **purgeDangerousCharacters**(`str`): `string`

Purges dangerous characters

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

dangerous characters

#### Defined in

[string.ts:143](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L143)

___

### purgeHtml

▸ **purgeHtml**(`str`): `string`

Purges html

**`example`**
```
const str = '<p>Hello</p>';
const result = purgeHtml(str);
console.log(result);
// Hello

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

string

#### Defined in

[string.ts:61](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L61)

___

### purgeJson

▸ **purgeJson**(`str`): `string`

Purges json

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

json

#### Defined in

[string.ts:133](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L133)

___

### purgeMarkdown

▸ **purgeMarkdown**(`str`): `string`

Purges markdown

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

markdown

#### Defined in

[string.ts:161](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L161)

___

### purgeSql

▸ **purgeSql**(`str`): `string`

Purges sql

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

sql

#### Defined in

[string.ts:124](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L124)

___

### purgeXmltags

▸ **purgeXmltags**(`str`): `string`

Purges xmltags

**`example`**
```
const str = '<p>Hello</p>';
const result = purgeXmltags(str);
console.log(result);
// Hello

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

xmltags

#### Defined in

[string.ts:18](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L18)

___

### toCamelCase

▸ **toCamelCase**(`str`): `string`

To camel case

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

camel case

#### Defined in

[string.ts:97](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L97)

___

### toKebabCase

▸ **toKebabCase**(`str`): `string`

To kebab case

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

kebab case

#### Defined in

[string.ts:115](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L115)

___

### toLowercase

▸ **toLowercase**(`str`): `string`

To lowercase

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

lowercase

#### Defined in

[string.ts:249](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L249)

___

### toSnakeCase

▸ **toSnakeCase**(`str`): `string`

To snake case

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

snake case

#### Defined in

[string.ts:106](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L106)

___

### toUppercase

▸ **toUppercase**(`str`): `string`

To uppercase

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

uppercase

#### Defined in

[string.ts:240](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L240)

___

### xmlRemoveCdata

▸ **xmlRemoveCdata**(`str`): `string`

Xmls remove cdata

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

remove cdata

#### Defined in

[string.ts:45](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L45)

___

### xmlRemoveComents

▸ **xmlRemoveComents**(`str`): `string`

Xmls remove coments

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

remove coments

#### Defined in

[string.ts:27](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L27)

___

### xmlRemoveScript

▸ **xmlRemoveScript**(`str`): `string`

Xmls remove script

#### Parameters

| Name | Type |
| :------ | :------ |
| `str` | `string` |

#### Returns

`string`

remove script

#### Defined in

[string.ts:36](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/string.ts#L36)
