# Class: Email controller

## Table of contents

### Constructors

- [constructor](#constructor)

### Methods

- [generateEmailByTemplate](#generateemailbytemplate)

## Constructors

### constructor

• **new EmailController**()

## Methods

### generateEmailByTemplate

▸ **generateEmailByTemplate**(`subject`, `body`, `logoUrl`, `domain`): `string`

Generates email by template

**`example`**

		const subject = 'Hello';

		const body = '<h1>Hello</h1>';

		const logoUrl = 'https://www.google.com/images/branding/googlelogo/2x/googlelogo_color_272x92dp.png';

		const domain = 'google.com';

		const result = generateEmailByTemplate(subject, body, logoUrl, domain);

		console.log(result);

#### Parameters

| Name | Type |
| :------ | :------ |
| `subject` | `string` |
| `body` | `string` |
| `logoUrl` | `string` |
| `domain` | `string` |

#### Returns

`string`

email by template

#### Defined in

[emailController.ts:31](https://github.com/JosunLP/FriendlyHelper/blob/041d0e7/src/controller/emailController.ts#L31)
