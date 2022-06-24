# Class: Random

## Table of contents

### Constructors

- [constructor](#constructor)

### Methods

- [Class: Random](#class-random)
  - [Table of contents](#table-of-contents)
    - [Constructors](#constructors)
    - [Methods](#methods)
  - [Constructors](#constructors-1)
    - [constructor](#constructor)
  - [Methods](#methods-1)
    - [generateAge](#generateage)
      - [Returns](#returns)
      - [Defined in](#defined-in)
    - [generateArray](#generatearray)
      - [Parameters](#parameters)
      - [Returns](#returns-1)
      - [Defined in](#defined-in-1)
    - [generateBoolean](#generateboolean)
      - [Returns](#returns-2)
      - [Defined in](#defined-in-2)
    - [generateBooleanArray](#generatebooleanarray)
      - [Parameters](#parameters-1)
      - [Returns](#returns-3)
      - [Defined in](#defined-in-3)
    - [generateCity](#generatecity)
      - [Returns](#returns-4)
      - [Defined in](#defined-in-4)
    - [generateCompanyName](#generatecompanyname)
      - [Returns](#returns-5)
      - [Defined in](#defined-in-5)
    - [generateCountry](#generatecountry)
      - [Returns](#returns-6)
      - [Defined in](#defined-in-6)
    - [generateCurrency](#generatecurrency)
      - [Returns](#returns-7)
      - [Defined in](#defined-in-7)
    - [generateDate](#generatedate)
      - [Parameters](#parameters-2)
      - [Returns](#returns-8)
      - [Defined in](#defined-in-8)
    - [generateDateArray](#generatedatearray)
      - [Parameters](#parameters-3)
      - [Returns](#returns-9)
      - [Defined in](#defined-in-9)
    - [generateEmail](#generateemail)
      - [Parameters](#parameters-4)
      - [Returns](#returns-10)
      - [Defined in](#defined-in-10)
    - [generateEmailArray](#generateemailarray)
      - [Parameters](#parameters-5)
      - [Returns](#returns-11)
      - [Defined in](#defined-in-11)
    - [generateEnum](#generateenum)
      - [Parameters](#parameters-6)
      - [Returns](#returns-12)
      - [Defined in](#defined-in-12)
    - [generateEnumArray](#generateenumarray)
      - [Parameters](#parameters-7)
      - [Returns](#returns-13)
      - [Defined in](#defined-in-13)
    - [generateFirstName](#generatefirstname)
      - [Returns](#returns-14)
      - [Defined in](#defined-in-14)
    - [generateFullName](#generatefullname)
      - [Returns](#returns-15)
      - [Defined in](#defined-in-15)
    - [generateGamerName](#generategamername)
      - [Returns](#returns-16)
      - [Defined in](#defined-in-16)
    - [generateGamerNameArray](#generategamernamearray)
      - [Parameters](#parameters-8)
      - [Returns](#returns-17)
      - [Defined in](#defined-in-17)
    - [generateGamerTag](#generategamertag)
      - [Returns](#returns-18)
      - [Defined in](#defined-in-18)
    - [generateGamerTagArray](#generategamertagarray)
      - [Parameters](#parameters-9)
      - [Returns](#returns-19)
      - [Defined in](#defined-in-19)
    - [generateJobTitle](#generatejobtitle)
      - [Returns](#returns-20)
      - [Defined in](#defined-in-20)
    - [generateLanguage](#generatelanguage)
      - [Returns](#returns-21)
      - [Defined in](#defined-in-21)
    - [generateLastName](#generatelastname)
      - [Returns](#returns-22)
      - [Defined in](#defined-in-22)
    - [generateNameArray](#generatenamearray)
      - [Parameters](#parameters-10)
      - [Returns](#returns-23)
      - [Defined in](#defined-in-23)
    - [generateNumber](#generatenumber)
      - [Parameters](#parameters-11)
      - [Returns](#returns-24)
      - [Defined in](#defined-in-24)
    - [generateNumberArray](#generatenumberarray)
      - [Parameters](#parameters-12)
      - [Returns](#returns-25)
      - [Defined in](#defined-in-25)
    - [generateObject](#generateobject)
      - [Returns](#returns-26)
      - [Defined in](#defined-in-26)
    - [generateObjectArray](#generateobjectarray)
      - [Parameters](#parameters-13)
      - [Returns](#returns-27)
      - [Defined in](#defined-in-27)
    - [generateObjectArrayByJsonTemplate](#generateobjectarraybyjsontemplate)
      - [Parameters](#parameters-14)
      - [Returns](#returns-28)
      - [Defined in](#defined-in-28)
    - [generateObjectByJsonTemplate](#generateobjectbyjsontemplate)
      - [Parameters](#parameters-15)
      - [Returns](#returns-29)
      - [Defined in](#defined-in-29)
    - [generatePerson](#generateperson)
      - [Parameters](#parameters-16)
      - [Returns](#returns-30)
      - [Defined in](#defined-in-30)
    - [generatePersonArray](#generatepersonarray)
      - [Parameters](#parameters-17)
      - [Returns](#returns-31)
      - [Defined in](#defined-in-31)
    - [generatePhoneNumber](#generatephonenumber)
      - [Returns](#returns-32)
      - [Defined in](#defined-in-32)
    - [generateState](#generatestate)
      - [Returns](#returns-33)
      - [Defined in](#defined-in-33)
    - [generateStreet](#generatestreet)
      - [Returns](#returns-34)
      - [Defined in](#defined-in-34)
    - [generateStreetName](#generatestreetname)
      - [Returns](#returns-35)
      - [Defined in](#defined-in-35)
    - [generateStreetNumber](#generatestreetnumber)
      - [Returns](#returns-36)
      - [Defined in](#defined-in-36)
    - [generateString](#generatestring)
      - [Parameters](#parameters-18)
      - [Returns](#returns-37)
      - [Defined in](#defined-in-37)
    - [generateStringArray](#generatestringarray)
      - [Parameters](#parameters-19)
      - [Returns](#returns-38)
      - [Defined in](#defined-in-38)
    - [generateStringArrayObejct](#generatestringarrayobejct)
      - [Parameters](#parameters-20)
      - [Returns](#returns-39)
      - [Defined in](#defined-in-39)
    - [generateText](#generatetext)
      - [Parameters](#parameters-21)
      - [Returns](#returns-40)
      - [Defined in](#defined-in-40)
    - [generateTextArray](#generatetextarray)
      - [Parameters](#parameters-22)
      - [Returns](#returns-41)
      - [Defined in](#defined-in-41)
    - [generateWords](#generatewords)
      - [Parameters](#parameters-23)
      - [Returns](#returns-42)
      - [Defined in](#defined-in-42)
    - [generateWordsArray](#generatewordsarray)
      - [Parameters](#parameters-24)
      - [Returns](#returns-43)
      - [Defined in](#defined-in-43)
    - [generateZipCode](#generatezipcode)
      - [Returns](#returns-44)
      - [Defined in](#defined-in-44)

## Constructors

### constructor

• **new Random**()

## Methods

### generateAge

▸ **generateAge**(): `number`

Generates age

#### Returns

`number`

age

#### Defined in

[random.ts:171](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L171)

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

[random.ts:396](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L396)

___

### generateBoolean

▸ **generateBoolean**(): `boolean`

Generates boolean

#### Returns

`boolean`

true if boolean

#### Defined in

[random.ts:43](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L43)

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

[random.ts:435](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L435)

___

### generateCity

▸ **generateCity**(): `string`

Generates city name

#### Returns

`string`

city name

#### Defined in

[random.ts:187](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L187)

___

### generateCompanyName

▸ **generateCompanyName**(): `string`

Generates company name

#### Returns

`string`

company name

#### Defined in

[random.ts:251](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L251)

___

### generateCountry

▸ **generateCountry**(): `string`

Generates country

#### Returns

`string`

country

#### Defined in

[random.ts:227](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L227)

___

### generateCurrency

▸ **generateCurrency**(): `string`

Generates currency

#### Returns

`string`

currency

#### Defined in

[random.ts:243](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L243)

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

[random.ts:53](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L53)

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

[random.ts:448](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L448)

___

### generateEmail

▸ **generateEmail**(`lastName?`, `firstName?`): `string`

Generates email

**`example`**

generateEmail(); // random.Name@somedomain.lol

generateEmail('Mustermann', 'Max'); // Mustermann.Max@somedomain.lol (with first name and last name)

#### Parameters

| Name | Type |
| :------ | :------ |
| `lastName?` | `string` |
| `firstName?` | `string` |

#### Returns

`string`

email

#### Defined in

[random.ts:93](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L93)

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

[random.ts:535](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L535)

___

### generateEnum

▸ **generateEnum**(`enumeration`): `Enumerator`<`any`\>

Generates enum

**`example`**

		const enumeration = {
			'A': 'A',
			'B': 'B',
			'C': 'C'
		};
		const result = generateEnum(enumeration);

#### Parameters

| Name | Type |
| :------ | :------ |
| `enumeration` | `any` |

#### Returns

`Enumerator`<`any`\>

enum

#### Defined in

[random.ts:321](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L321)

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

[random.ts:462](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L462)

___

### generateFirstName

▸ **generateFirstName**(): `string`

Generates first name

#### Returns

`string`

first name

#### Defined in

[random.ts:62](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L62)

___

### generateFullName

▸ **generateFullName**(): `string`

Generates full name

#### Returns

`string`

full name

#### Defined in

[random.ts:78](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L78)

___

### generateGamerName

▸ **generateGamerName**(): `string`

Generates gamer name

#### Returns

`string`

gamer name

#### Defined in

[random.ts:155](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L155)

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

[random.ts:370](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L370)

___

### generateGamerTag

▸ **generateGamerTag**(): `string`

Generates gamer tag

#### Returns

`string`

gamer tag

#### Defined in

[random.ts:163](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L163)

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

[random.ts:357](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L357)

___

### generateJobTitle

▸ **generateJobTitle**(): `string`

Generates job title

#### Returns

`string`

job title

#### Defined in

[random.ts:259](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L259)

___

### generateLanguage

▸ **generateLanguage**(): `string`

Generates language

#### Returns

`string`

language

#### Defined in

[random.ts:235](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L235)

___

### generateLastName

▸ **generateLastName**(): `string`

Generates last name

#### Returns

`string`

last name

#### Defined in

[random.ts:70](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L70)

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

[random.ts:383](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L383)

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

[random.ts:35](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L35)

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

[random.ts:422](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L422)

___

### generateObject

▸ **generateObject**(): `default`

Generates object

#### Returns

`default`

object

#### Defined in

[random.ts:580](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L580)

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

[random.ts:475](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L475)

___

### generateObjectArrayByJsonTemplate

▸ **generateObjectArrayByJsonTemplate**(`length`, `jsonTemplate`): `undefined`[]

Generates object array by json template

**`example`**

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

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |
| `jsonTemplate` | `string` |

#### Returns

`undefined`[]

object array by json template

#### Defined in

[random.ts:677](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L677)

___

### generateObjectByJsonTemplate

▸ **generateObjectByJsonTemplate**(`jsonTemplate`): `object`

Generates object by json template

**`example`**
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

#### Parameters

| Name | Type |
| :------ | :------ |
| `jsonTemplate` | `string` |

#### Returns

`object`

object by json template

#### Defined in

[random.ts:615](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L615)

___

### generatePerson

▸ **generatePerson**(`properties?`): `default`

Generates person

**`example`**
generatePerson(); // generates random person with all available properties

generatePerson(['firstName', 'lastName', 'email']); // generates random person with only firstName, lastName and email

#### Parameters

| Name | Type |
| :------ | :------ |
| `properties?` | `string`[] |

#### Returns

`default`

person

#### Defined in

[random.ts:280](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L280)

___

### generatePersonArray

▸ **generatePersonArray**(`length`, `properties?`): `default`[]

Generates person array

**`example`**

generatePersonArray(5);
// returns 3 persons with all available properties^

generatePersonArray(5, ['firstName', 'lastName', 'age']);
// returns 3 persons with only firstName, lastName and age properties^

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |
| `properties?` | `string`[] |

#### Returns

`default`[]

person array

#### Defined in

[random.ts:522](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L522)

___

### generatePhoneNumber

▸ **generatePhoneNumber**(): `string`

Generates phone number

#### Returns

`string`

phone number

#### Defined in

[random.ts:267](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L267)

___

### generateState

▸ **generateState**(): `string`

Generates state

#### Returns

`string`

state

#### Defined in

[random.ts:219](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L219)

___

### generateStreet

▸ **generateStreet**(): `string`

Generates street

#### Returns

`string`

street

#### Defined in

[random.ts:211](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L211)

___

### generateStreetName

▸ **generateStreetName**(): `string`

Generates street name

#### Returns

`string`

street name

#### Defined in

[random.ts:195](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L195)

___

### generateStreetNumber

▸ **generateStreetNumber**(): `string`

Generates street number

#### Returns

`string`

street number

#### Defined in

[random.ts:203](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L203)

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

[random.ts:19](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L19)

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

[random.ts:409](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L409)

___

### generateStringArrayObejct

▸ **generateStringArrayObejct**(`length`): `Object`

Generates string array obejct

**`example`**

		const result = generateStringArrayObject(5);
		console.log(result);
		// {
		// 	'0': 'string',
		// 	'1': 'string',
		// 	'2': 'string',
		// 	'3': 'string',
		// 	'4': 'string'
		// }

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`Object`

string array obejct

#### Defined in

[random.ts:564](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L564)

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

[random.ts:343](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L343)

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

[random.ts:501](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L501)

___

### generateWords

▸ **generateWords**(`length`): `string`

Generates words

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`

words

#### Defined in

[random.ts:331](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L331)

___

### generateWordsArray

▸ **generateWordsArray**(`length`): `string`[]

Generates words array

#### Parameters

| Name | Type |
| :------ | :------ |
| `length` | `number` |

#### Returns

`string`[]

words array

#### Defined in

[random.ts:488](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L488)

___

### generateZipCode

▸ **generateZipCode**(): `string`

Generates zip code

#### Returns

`string`

zip code

#### Defined in

[random.ts:179](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/random.ts#L179)
