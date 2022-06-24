# Class: Color

## Table of contents

### Constructors

- [constructor](default.md#constructor)

### Methods

- [cmykToRgb](default.md#cmyktorgb)
- [determineTransparency](default.md#determinetransparency)
- [generateRandomCmyk](default.md#generaterandomcmyk)
- [generateRandomHex](default.md#generaterandomhex)
- [generateRandomHsl](default.md#generaterandomhsl)
- [generateRandomHsla](default.md#generaterandomhsla)
- [generateRandomRgb](default.md#generaterandomrgb)
- [generateRandomRgba](default.md#generaterandomrgba)
- [hexIsValid](default.md#hexisvalid)
- [hexToRgb](default.md#hextorgb)
- [hslToHex](default.md#hsltohex)
- [hslaToHex](default.md#hslatohex)
- [isDark](default.md#isdark)
- [isLight](default.md#islight)
- [isOpaque](default.md#isopaque)
- [isTransparent](default.md#istransparent)
- [rgbToCmyk](default.md#rgbtocmyk)
- [rgbToHex](default.md#rgbtohex)
- [rgbaToCmyk](default.md#rgbatocmyk)
- [rgbaToHex](default.md#rgbatohex)

## Constructors

### constructor

• **new default**()

## Methods

### cmykToRgb

▸ **cmykToRgb**(`c`, `m`, `y`, `k`): `Object`

Cmyks to rgb

**`example`**
```
cmykToRgb(0, 0, 0, 1)
// => { r: 255, g: 255, b: 255 }
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `c` | `number` |
| `m` | `number` |
| `y` | `number` |
| `k` | `number` |

#### Returns

`Object`

to rgb

| Name | Type |
| :------ | :------ |
| `b` | `number` |
| `g` | `number` |
| `r` | `number` |

#### Defined in

[color.ts:264](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L264)

___

### determineTransparency

▸ **determineTransparency**(`hex`): `number`

Determines transparency

**`example`**
```
determineTransparency('#ffffff')
// => 1
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

`number`

transparency

#### Defined in

[color.ts:282](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L282)

___

### generateRandomCmyk

▸ **generateRandomCmyk**(): `string`

Generates random cmyk

#### Returns

`string`

random cmyk

#### Defined in

[color.ts:38](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L38)

___

### generateRandomHex

▸ **generateRandomHex**(): `string`

Generates random

#### Returns

`string`

random

#### Defined in

[color.ts:10](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L10)

___

### generateRandomHsl

▸ **generateRandomHsl**(): `string`

Generates random hsl

#### Returns

`string`

random hsl

#### Defined in

[color.ts:50](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L50)

___

### generateRandomHsla

▸ **generateRandomHsla**(): `string`

Generates random hsla

#### Returns

`string`

random hsla

#### Defined in

[color.ts:61](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L61)

___

### generateRandomRgb

▸ **generateRandomRgb**(): `string`

Generates random rgb

#### Returns

`string`

random rgb

#### Defined in

[color.ts:18](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L18)

___

### generateRandomRgba

▸ **generateRandomRgba**(): `string`

Generates random rgba

#### Returns

`string`

random rgba

#### Defined in

[color.ts:26](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L26)

___

### hexIsValid

▸ **hexIsValid**(`hex`): `boolean`

Determines whether color is valid

**`memberof`** ColorService

**`example`**

isValid('#ffffff'); // true
isValid('#fffffff'); // false
isValid('#ffffffff'); // false

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

`boolean`

true if valid

#### Defined in

[color.ts:353](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L353)

___

### hexToRgb

▸ **hexToRgb**(`hex`): ``null`` \| { `b`: `number` ; `g`: `number` ; `r`: `number`  }

Hexs to rgb

**`example`**
```
hexToRgb('#ffffff')
// => 'rgb(255, 255, 255)'
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

``null`` \| { `b`: `number` ; `g`: `number` ; `r`: `number`  }

#### Defined in

[color.ts:150](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L150)

___

### hslToHex

▸ **hslToHex**(`hsl`): `string`

Hsls to hex

**`example`**
```
hslToHex('hsl(0, 100%, 50%)')
// => '#ffffff'
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `hsl` | `string` |

#### Returns

`string`

to hex

#### Defined in

[color.ts:112](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L112)

___

### hslaToHex

▸ **hslaToHex**(`hsla`): `string`

Hslas to hex

**`example`**
```
hslaToHex('hsla(0, 100%, 50%, 1)')
// => '#ffffff'
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `hsla` | `string` |

#### Returns

`string`

to hex

#### Defined in

[color.ts:131](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L131)

___

### isDark

▸ **isDark**(`hex`): `boolean`

Determines whether color is dark

**`example`**
```
isDark('#ffffff')
// => false
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

`boolean`

true if dark

#### Defined in

[color.ts:170](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L170)

___

### isLight

▸ **isLight**(`hex`): `boolean`

Determines whether color is light

**`example`**
```
isLight('#ffffff')
// => true
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

`boolean`

true if light

#### Defined in

[color.ts:196](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L196)

___

### isOpaque

▸ **isOpaque**(`hex`): `boolean`

Determines whether color is opaque

**`memberof`** ColorService

**`example`**
```
isOpaque('#ffffff')
// => true
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

`boolean`

true if opaque

#### Defined in

[color.ts:336](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L336)

___

### isTransparent

▸ **isTransparent**(`hex`): `boolean`

Determines whether color is transparent

**`memberof`** ColorService

**`example`**
```
isTransparent('#ffffff')
// => false
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |

#### Returns

`boolean`

true if transparent

#### Defined in

[color.ts:319](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L319)

___

### rgbToCmyk

▸ **rgbToCmyk**(`r`, `g`, `b`): `Object`

Rgbs to cmyk

**`example`**
```
rgbToCmyk(255, 255, 255)
// => { c: 0, m: 0, y: 0, k: 0 }
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `r` | `number` |
| `g` | `number` |
| `b` | `number` |

#### Returns

`Object`

to cmyk

| Name | Type |
| :------ | :------ |
| `c` | `number` |
| `k` | `number` |
| `m` | `number` |
| `y` | `number` |

#### Defined in

[color.ts:213](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L213)

___

### rgbToHex

▸ **rgbToHex**(`rgb`): `string`

Rgbs to hex

#### Parameters

| Name | Type |
| :------ | :------ |
| `rgb` | `string` |

#### Returns

`string`

to hex

#### Defined in

[color.ts:74](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L74)

___

### rgbaToCmyk

▸ **rgbaToCmyk**(`r`, `g`, `b`, `a`): `Object`

Rgbas to cmyk

**`example`**
```
rgbaToCmyk(255, 255, 255, 1)
// => { c: 0, m: 0, y: 0, k: 0 }
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `r` | `number` |
| `g` | `number` |
| `b` | `number` |
| `a` | `number` |

#### Returns

`Object`

to cmyk

| Name | Type |
| :------ | :------ |
| `c` | `number` |
| `k` | `number` |
| `m` | `number` |
| `y` | `number` |

#### Defined in

[color.ts:238](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L238)

___

### rgbaToHex

▸ **rgbaToHex**(`rgba`): `string`

Rgbas to hex

**`example`**
```
rgbaToHex('rgba(255, 255, 255, 1)')
// => '#ffffff'
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `rgba` | `string` |

#### Returns

`string`

to hex

#### Defined in

[color.ts:93](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/color.ts#L93)
