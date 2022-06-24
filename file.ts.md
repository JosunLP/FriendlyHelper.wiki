# Class: File controller

## Table of contents

### Constructors

- [constructor](#constructor)

### Methods

- [arrayBufferToFile](#arraybuffertofile)
- [blobToFile](#blobtofile)
- [fileToArrayBuffer](#filetoarraybuffer)
- [fileToBlob](#filetoblob)
- [jsonToXmlRecursive](#jsontoxmlrecursive)
- [xmlToJsonRecursive](#xmltojsonrecursive)

## Constructors

### constructor

• **new FileController**()

## Methods

### arrayBufferToFile

▸ **arrayBufferToFile**(`arrayBuffer`, `fileName`): `File`

Arrays buffer to file

**`example`**
```
arrayBufferToFile(arrayBuffer, 'file.txt')
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `arrayBuffer` | `ArrayBuffer` |
| `fileName` | `string` |

#### Returns

`File`

buffer to file

#### Defined in

[file.ts:150](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/file.ts#L150)

___

### blobToFile

▸ **blobToFile**(`blob`, `fileName`): `File`

Blobs to file

**`example`**
```
blobToFile(blob, 'file.txt')
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `blob` | `Blob` |
| `fileName` | `string` |

#### Returns

`File`

to file

#### Defined in

[file.ts:111](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/file.ts#L111)

___

### fileToArrayBuffer

▸ **fileToArrayBuffer**(`file`): `Promise`<`ArrayBuffer`\>

Files to array buffer

**`example`**
```
fileToArrayBuffer(file)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `file` | `File` |

#### Returns

`Promise`<`ArrayBuffer`\>

to array buffer

#### Defined in

[file.ts:126](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/file.ts#L126)

___

### fileToBlob

▸ **fileToBlob**(`file`): `Promise`<`Blob`\>

Files to blob

**`example`**
```
fileToBlob(file)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `file` | `File` |

#### Returns

`Promise`<`Blob`\>

to blob

#### Defined in

[file.ts:87](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/file.ts#L87)

___

### jsonToXmlRecursive

▸ **jsonToXmlRecursive**(`json`, `root`): `string`

Jsons to xml recursive

**`example`**
```
jsonToXmlRecursive({
   name: 'John',
  age: 30,
 cars: [
  {
   model: 'Buick',
  year: '1970'
 },
{
  model: 'Cadillac',
year: '1979'
}
]
}, true)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `json` | [] |
| `root` | `boolean` |

#### Returns

`string`

to xml recursive

#### Defined in

[file.ts:33](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/file.ts#L33)

___

### xmlToJsonRecursive

▸ **xmlToJsonRecursive**(`xml`): `JSON`

Xmls to json recursive

**`example`**
```
xmlToJsonRecursive(xml)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `xml` | `string` |

#### Returns

`JSON`

to json recursive

#### Defined in

[file.ts:58](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/file.ts#L58)
