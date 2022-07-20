# Class: FriendlyHelper

## Description

This main class is the central endpoint of the Library.

## Table of contents

### References

- [H](h)

### Classes

- [Helper](classes/Helper.md)
- [Person](classes/Person.md)
- [XmlElement](classes/XmlElement.md)

### Type Aliases

- [PersonProperties](personproperties)
- [imageType](imagetype)

### Variables

- [default](default)

## References

### H

Renames and re-exports [Helper](classes/Helper.md)

## Type Aliases

### PersonProperties

Ƭ **PersonProperties**: `Object`

Type for the person properties.

**`Export`**

**`Interface`**

PersonProperties

#### Type declaration

| Name | Type |
| :------ | :------ |
| `about` | `boolean` \| `undefined` |
| `address` | `boolean` \| `undefined` |
| `age` | `boolean` \| `undefined` |
| `city` | `boolean` \| `undefined` |
| `company` | `boolean` \| `undefined` |
| `country` | `boolean` \| `undefined` |
| `email` | `boolean` \| `undefined` |
| `firstName` | `boolean` \| `undefined` |
| `fullName` | `boolean` \| `undefined` |
| `id` | `boolean` \| `undefined` |
| `jobTitle` | `boolean` \| `undefined` |
| `lastName` | `boolean` \| `undefined` |
| `phone` | `boolean` \| `undefined` |
| `state` | `boolean` \| `undefined` |
| `zip` | `boolean` \| `undefined` |

#### Defined in

[types/personProperties.type.ts:7](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/types/personProperties.type.ts#L7)

___

### imageType

Ƭ **imageType**: ``"image/png"`` \| ``"image/jpeg"`` \| ``"image/gif"`` \| ``"image/bmp"`` \| ``"image/webp"`` \| ``"image/svg+xml"`` \| ``"image/tiff"`` \| ``"image/x-icon"`` \| ``"image/avif"``

#### Defined in

[types/image.type.ts:1](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/types/image.type.ts#L1)

## Variables

### default

• **default**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `FriendlyHelper` | typeof [`Helper`](classes/Helper.md) |

#### Defined in

[FriendlyHelper.ts:119](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/FriendlyHelper.ts#L119)
