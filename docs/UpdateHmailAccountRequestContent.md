
# UpdateHmailAccountRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`mailboxUserId` | string
`password` | string
`firstName` | string
`lastName` | string
`displayName` | string
`mail` | string
`language` | string
`timezone` | string

## Example

```typescript
import type { UpdateHmailAccountRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "mailboxUserId": null,
  "password": null,
  "firstName": null,
  "lastName": null,
  "displayName": null,
  "mail": null,
  "language": null,
  "timezone": null,
} satisfies UpdateHmailAccountRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateHmailAccountRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


