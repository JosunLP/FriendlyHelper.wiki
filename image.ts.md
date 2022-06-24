# Class: Image controller

Image controller

## Table of contents

### Constructors

- [constructor](#constructor)

### Methods

- [base64ToBlob](#base64toblob)
- [base64ToFile](#base64tofile)
- [dataURLtoBlob](#dataurltoblob)
- [imageFileConverter](#imagefileconverter)

## Constructors

### constructor

• **new ImageController**()

## Methods

### base64ToBlob

▸ **base64ToBlob**(`base64`): `Promise`<`Blob`\>

Base64s to blob

**`example`**
```
base64ToBlob(base64)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `base64` | `string` |

#### Returns

`Promise`<`Blob`\>

to blob

#### Defined in

[image.ts:19](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/image.ts#L19)

___

### base64ToFile

▸ **base64ToFile**(`base64`, `fileName`): `Promise`<`File`\>

Base64s to file

**`example`**
```
base64ToFile(base64, 'file.png')
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `base64` | `string` |
| `fileName` | `string` |

#### Returns

`Promise`<`File`\>

to file

#### Defined in

[image.ts:40](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/image.ts#L40)

___

### dataURLtoBlob

▸ **dataURLtoBlob**(`dataURL`): `Promise`<`Blob`\>

Datas urlto blob

**`example`**
```
dataURLtoBlob(dataURL)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `dataURL` | `string` |

#### Returns

`Promise`<`Blob`\>

urlto blob

#### Defined in

[image.ts:56](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/image.ts#L56)

___

### imageFileConverter

▸ **imageFileConverter**(`file`, `imageType`): `Promise`<`Blob`\>

Images file to png

**`example`**
```
imageFileToPng(file)
```

**`waring`**
```
can only be used in browser
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `file` | `File` |
| `imageType` | `imageType` |

#### Returns

`Promise`<`Blob`\>

file to png

#### Defined in

[image.ts:81](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/image.ts#L81)
