# Class: Random

## Table of contents

### Constructors

- [constructor](#constructor)

### Methods

- [generateAge](#generateage)
- [generateArray](#generatearray)
- [generateBoolean](#generateboolean)
- [generateBooleanArray](#generatebooleanarray)
- [generateByte](#generatebyte)
- [generateBytes](#generatebytes)
- [generateCity](#generatecity)
- [generateCompanyName](#generatecompanyname)
- [generateCountry](#generatecountry)
- [generateCurrency](#generatecurrency)
- [generateDate](#generatedate)
- [generateDateArray](#generatedatearray)
- [generateDouble](#generatedouble)
- [generateEmail](#generateemail)
- [generateEmailArray](#generateemailarray)
- [generateEnum](#generateenum)
- [generateEnumArray](#generateenumarray)
- [generateFirstName](#generatefirstname)
- [generateFloat](#generatefloat)
- [generateFullName](#generatefullname)
- [generateGamerName](#generategamername)
- [generateGamerNameArray](#generategamernamearray)
- [generateGamerTag](#generategamertag)
- [generateGamerTagArray](#generategamertagarray)
- [generateJobTitle](#generatejobtitle)
- [generateLanguage](#generatelanguage)
- [generateLastName](#generatelastname)
- [generateLong](#generatelong)
- [generateNameArray](#generatenamearray)
- [generateNumber](#generatenumber)
- [generateNumberArray](#generatenumberarray)
- [generateObject](#generateobject)
- [generateObjectArray](#generateobjectarray)
- [generateObjectArrayByJsonTemplate](#generateobjectarraybyjsontemplate)
- [generateObjectByJsonTemplate](#generateobjectbyjsontemplate)
- [generatePassword](#generatepassword)
- [generatePerson](#generateperson)
- [generatePersonArray](#generatepersonarray)
- [generatePhoneNumber](#generatephonenumber)
- [generateRandomPassword](#generaterandompassword)
- [generateShort](#generateshort)
- [generateState](#generatestate)
- [generateStreet](#generatestreet)
- [generateStreetName](#generatestreetname)
- [generateStreetNumber](#generatestreetnumber)
- [generateString](#generatestring)
- [generateStringArray](#generatestringarray)
- [generateStringArrayObejct](#generatestringarrayobejct)
- [generateText](#generatetext)
- [generateTextArray](#generatetextarray)
- [generateWord](#generateword)
- [generateWordArray](#generatewordarray)
- [generateZipCode](#generatezipcode)

## Constructors

### constructor

• **new default**()

## Methods

### generateAge

▸ **generateAge**(): `number`

Generates age

#### Returns

`number`

age

#### Defined in

[random.ts:225](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L225)

___

### generateArray

▸ **generateArray**(`length`): `string`[]

Generates array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

array

#### Defined in

[random.ts:491](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L491)

___

### generateBoolean

▸ **generateBoolean**(): `boolean`

Generates boolean

#### Returns

`boolean`

true if boolean

#### Defined in

[random.ts:44](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L44)

___

### generateBooleanArray

▸ **generateBooleanArray**(`length`): `boolean`[]

Generates boolean array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`boolean`[]

boolean array

#### Defined in

[random.ts:530](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L530)

___

### generateByte

▸ **generateByte**(): `number`

Generates byte

#### Returns

`number`

byte

#### Defined in

[random.ts:52](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L52)

___

### generateBytes

▸ **generateBytes**(`length`): `number`[]

Generates bytes

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`number`[]

bytes

#### Defined in

[random.ts:61](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L61)

___

### generateCity

▸ **generateCity**(): `string`

Generates city name

#### Returns

`string`

city name

#### Defined in

[random.ts:241](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L241)

___

### generateCompanyName

▸ **generateCompanyName**(): `string`

Generates company name

#### Returns

`string`

company name

#### Defined in

[random.ts:305](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L305)

___

### generateCountry

▸ **generateCountry**(): `string`

Generates country

#### Returns

`string`

country

#### Defined in

[random.ts:281](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L281)

___

### generateCurrency

▸ **generateCurrency**(): `string`

Generates currency

#### Returns

`string`

currency

#### Defined in

[random.ts:297](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L297)

___

### generateDate

▸ **generateDate**(`min`, `max`): `Date`

Generates date

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `Date` |
| `max` | `Date` |

#### Returns

`Date`

date of date

#### Defined in

[random.ts:107](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L107)

___

### generateDateArray

▸ **generateDateArray**(`length`): `Date`[]

Generates date array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`Date`[]

date array

#### Defined in

[random.ts:543](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L543)

___

### generateDouble

▸ **generateDouble**(): `number`

Generates double

#### Returns

`number`

double

#### Defined in

[random.ts:97](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L97)

___

### generateEmail

▸ **generateEmail**(`lastName?`, `firstName?`): `string`

Generates email

**`Example`**

```ts
generateEmail(); // random.Name@somedomain.lol

generateEmail('Mustermann', 'Max'); // Mustermann.Max@somedomain.lol (with first name and last name)
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `lastName?` | `string` |
| `firstName?` | `string` |

#### Returns

`string`

email

#### Defined in

[random.ts:147](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L147)

___

### generateEmailArray

▸ **generateEmailArray**(`length`): `string`[]

Generates email array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

email array

#### Defined in

[random.ts:630](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L630)

___

### generateEnum

▸ **generateEnum**(`enumeration`): `Enumerator`<`any`\>

Generates enum

**`Example`**

```ts
const enumeration = {
			'A': 'A',
			'B': 'B',
			'C': 'C'
		};
		const result = generateEnum(enumeration);
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `enumeration` | `any` |

#### Returns

`Enumerator`<`any`\>

enum

#### Defined in

[random.ts:416](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L416)

___

### generateEnumArray

▸ **generateEnumArray**(`length`, `enumeration`): `undefined`[]

Generates enum array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |
| `enumeration` | `undefined` |

#### Returns

`undefined`[]

enum array

#### Defined in

[random.ts:557](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L557)

___

### generateFirstName

▸ **generateFirstName**(): `string`

Generates first name

#### Returns

`string`

first name

#### Defined in

[random.ts:116](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L116)

___

### generateFloat

▸ **generateFloat**(): `number`

Generates float

#### Returns

`number`

float

#### Defined in

[random.ts:89](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L89)

___

### generateFullName

▸ **generateFullName**(): `string`

Generates full name

#### Returns

`string`

full name

#### Defined in

[random.ts:132](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L132)

___

### generateGamerName

▸ **generateGamerName**(): `string`

Generates gamer name

#### Returns

`string`

gamer name

#### Defined in

[random.ts:209](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L209)

___

### generateGamerNameArray

▸ **generateGamerNameArray**(`length`): `string`[]

Generates gamer name array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

gamer name array

#### Defined in

[random.ts:465](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L465)

___

### generateGamerTag

▸ **generateGamerTag**(): `string`

Generates gamer tag

#### Returns

`string`

gamer tag

#### Defined in

[random.ts:217](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L217)

___

### generateGamerTagArray

▸ **generateGamerTagArray**(`length`): `string`[]

Generates gamer tag array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

gamer tag array

#### Defined in

[random.ts:452](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L452)

___

### generateJobTitle

▸ **generateJobTitle**(): `string`

Generates job title

#### Returns

`string`

job title

#### Defined in

[random.ts:313](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L313)

___

### generateLanguage

▸ **generateLanguage**(): `string`

Generates language

#### Returns

`string`

language

#### Defined in

[random.ts:289](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L289)

___

### generateLastName

▸ **generateLastName**(): `string`

Generates last name

#### Returns

`string`

last name

#### Defined in

[random.ts:124](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L124)

___

### generateLong

▸ **generateLong**(): `number`

Generates long

#### Returns

`number`

long

#### Defined in

[random.ts:81](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L81)

___

### generateNameArray

▸ **generateNameArray**(`length`): `string`[]

Generates name array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

name array

#### Defined in

[random.ts:478](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L478)

___

### generateNumber

▸ **generateNumber**(`min`, `max`): `number`

Generates number

#### Parameters

| Name | Type |
| :------ | :------ |
| `min` | `number` |
| `max` | `number` |

#### Returns

`number`

number

#### Defined in

[random.ts:36](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L36)

___

### generateNumberArray

▸ **generateNumberArray**(`length`): `number`[]

Generates number array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`number`[]

number array

#### Defined in

[random.ts:517](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L517)

___

### generateObject

▸ **generateObject**(): `default`

Generates object

#### Returns

`default`

object

#### Defined in

[random.ts:675](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L675)

___

### generateObjectArray

▸ **generateObjectArray**(`length`): `undefined`[]

Generates object array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`undefined`[]

object array

#### Defined in

[random.ts:570](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L570)

___

### generateObjectArrayByJsonTemplate

▸ **generateObjectArrayByJsonTemplate**(`length`, `jsonTemplate`): `undefined`[]

Generates object array by json template

**`Example`**

```ts
const jsonTemplate = {
id: '{{guid}}
name: '{{fullName}}',
age: '{{age}}',
isActive: '{{boolean}}',
date: '{{date}}',
array: '{{array}}',
person: '{{person}}',
email: '{{email}}',
stringArray: '{{stringArray}}',
numberArray: '{{numberArray}}',
booleanArray: '{{booleanArray}}',
dateArray: '{{dateArray}}',
objectArray: '{{objectArray}}',
words: '{{words}}',
wordsArray: '{{wordsArray}}',
text: '{{text}}',
textArray: '{{textArray}}',
personArray: '{{personArray}}',
}

const randomModel = new RandomModel();
const objectArray = randomModel.generateObjectArrayByJsonTemplate(10, jsonTemplate);
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |
| `jsonTemplate` | `string` |

#### Returns

`undefined`[]

object array by json template

#### Defined in

[random.ts:772](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L772)

___

### generateObjectByJsonTemplate

▸ **generateObjectByJsonTemplate**(`jsonTemplate`): `object`

Generates object by json template

**`Example`**

```ts
const jsonTemplate = {
id: '{{guid}}
name: '{{fullName}}',
age: '{{age}}',
isActive: '{{boolean}}',
date: '{{date}}',
array: '{{array}}',
person: '{{person}}',
email: '{{email}}',
stringArray: '{{stringArray}}',
numberArray: '{{numberArray}}',
booleanArray: '{{booleanArray}}',
dateArray: '{{dateArray}}',
objectArray: '{{objectArray}}',
words: '{{words}}',
wordsArray: '{{wordsArray}}',
text: '{{text}}',
textArray: '{{textArray}}',
personArray: '{{personArray}}',
}

const randomModel = new RandomModel();
const result = randomModel.generateObjectByJsonTemplate(jsonTemplate);
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonTemplate` | `string` |

#### Returns

`object`

object by json template

#### Defined in

[random.ts:710](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L710)

___

### generatePassword

▸ **generatePassword**(`length`, `possibleCharacters`, `includeNumbers`, `allSpecialCharacters`): `string`

Generates password

**`Warning`**

This method is not secure. It should only be used for testing purposes.

**`Example`**

```ts
generatePassword(10, ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z'], false, false); // generates a password with 10 characters and only letters
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |
| `possibleCharacters` | `string`[] |
| `includeNumbers` | `boolean` |
| `allSpecialCharacters` | `boolean` |

#### Returns

`string`

password

#### Defined in

[random.ts:338](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L338)

___

### generatePerson

▸ **generatePerson**(`properties?`): `default`

Generates person

**`Example`**

```ts
generatePerson(); // generates random person with all available properties

generatePerson({ firstName:true, lastName:true, email:true }); // generates random person with only firstName, lastName and email
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `properties?` | `PersonProperties` |

#### Returns

`default`

person

#### Defined in

[random.ts:390](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L390)

___

### generatePersonArray

▸ **generatePersonArray**(`length`, `properties?`): `default`[]

Generates person array

**`Example`**

```ts
generatePersonArray(5);
// returns 3 persons with all available properties^

generatePersonArray(5, { firstName:true, lastName:true, email:true });
// returns 3 persons with only firstName, lastName and age properties^
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |
| `properties?` | `PersonProperties` |

#### Returns

`default`[]

person array

#### Defined in

[random.ts:617](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L617)

___

### generatePhoneNumber

▸ **generatePhoneNumber**(): `string`

Generates phone number

#### Returns

`string`

phone number

#### Defined in

[random.ts:321](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L321)

___

### generateRandomPassword

▸ **generateRandomPassword**(): `string`

Generates random password

**`Warning`**

This method is not secure. It should only be used for testing purposes.

**`Example`**

```ts
generateRandomPassword(); // generates a random password
```

#### Returns

`string`

password string

#### Defined in

[random.ts:376](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L376)

___

### generateShort

▸ **generateShort**(): `number`

Generates short

#### Returns

`number`

short

#### Defined in

[random.ts:73](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L73)

___

### generateState

▸ **generateState**(): `string`

Generates state

#### Returns

`string`

state

#### Defined in

[random.ts:273](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L273)

___

### generateStreet

▸ **generateStreet**(): `string`

Generates street

#### Returns

`string`

street

#### Defined in

[random.ts:265](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L265)

___

### generateStreetName

▸ **generateStreetName**(): `string`

Generates street name

#### Returns

`string`

street name

#### Defined in

[random.ts:249](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L249)

___

### generateStreetNumber

▸ **generateStreetNumber**(): `string`

Generates street number

#### Returns

`string`

street number

#### Defined in

[random.ts:257](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L257)

___

### generateString

▸ **generateString**(`length`): `string`

Generates string

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`

string

#### Defined in

[random.ts:20](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L20)

___

### generateStringArray

▸ **generateStringArray**(`length`): `string`[]

Generates string array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

string array

#### Defined in

[random.ts:504](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L504)

___

### generateStringArrayObejct

▸ **generateStringArrayObejct**(`length`): `object`

Generates string array obejct

**`Example`**

```ts
const result = generateStringArrayObject(5);
		console.log(result);
		// {
		// 	'0': 'string',
		// 	'1': 'string',
		// 	'2': 'string',
		// 	'3': 'string',
		// 	'4': 'string'
		// }
```

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`object`

string array obejct

#### Defined in

[random.ts:659](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L659)

___

### generateText

▸ **generateText**(`length`): `string`

Generates text

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`

text

#### Defined in

[random.ts:438](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L438)

___

### generateTextArray

▸ **generateTextArray**(`length`): `string`[]

Generates text array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

text array

#### Defined in

[random.ts:596](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L596)

___

### generateWord

▸ **generateWord**(`length`): `string`

Generates random word

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`

word

#### Defined in

[random.ts:426](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L426)

___

### generateWordArray

▸ **generateWordArray**(`length`): `string`[]

Generates word array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

word array

#### Defined in

[random.ts:583](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L583)

___

### generateZipCode

▸ **generateZipCode**(): `string`

Generates zip code

#### Returns

`string`

zip code

#### Defined in

[random.ts:233](https://github.com/JosunLP/FriendlyHelper/blob/6164bbb/src/controller/random.ts#L233)
