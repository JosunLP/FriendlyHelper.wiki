# Class: Xml builder

## Table of contents

### Constructors

- [constructor](#constructor)

### Properties

- [root](#root)
- [rootName](#rootname)
- [stack](#stack)

### Methods

- [att](#att)
- [ele](#ele)
- [end](#end)
- [toString](#tostring)

## Constructors

### constructor

• **new XmlBuilder**(`rootName`)

Creates an instance of xml builder.

#### Parameters

| Name | Type |
| :------ | :------ |
| `rootName` | `string` |

#### Defined in

[xmlBuilder.ts:12](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/xmlBuilder.ts#L12)

## Properties

### root

• **root**: `default`

Root  of xml builder

#### Defined in

[xmlBuilder.ts:26](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/xmlBuilder.ts#L26)

___

### rootName

• **rootName**: `string`

Root name of xml builder

#### Defined in

[xmlBuilder.ts:21](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/xmlBuilder.ts#L21)

___

### stack

• **stack**: `default`[]

Stack  of xml builder

#### Defined in

[xmlBuilder.ts:31](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/xmlBuilder.ts#L31)

## Methods

### att

▸ **att**(`name`, `value`): [`default`]()

Atts xml builder

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `value` | `undefined` |

#### Returns

[`default`]()

att

#### Defined in

[xmlBuilder.ts:52](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/xmlBuilder.ts#L52)

___

### ele

▸ **ele**(`name`, `content?`): [`default`]()

Eles xml builder

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |
| `content?` | `any` |

#### Returns

[`default`]()

ele

#### Defined in

[xmlBuilder.ts:39](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/xmlBuilder.ts#L39)

___

### end

▸ **end**(): `string`

Ends xml builder

#### Returns

`string`

end

#### Defined in

[xmlBuilder.ts:61](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/xmlBuilder.ts#L61)

___

### toString

▸ **toString**(): `string`

To string

#### Returns

`string`

string

#### Defined in

[xmlBuilder.ts:69](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/xmlBuilder.ts#L69)
