
# CreateHmailAccountRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`mail` | string
`password` | string
`name` | string
`firstName` | string
`lastName` | string
`displayName` | string
`language` | string
`timezone` | string

## Example

```typescript
import type { CreateHmailAccountRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "mail": null,
  "password": null,
  "name": null,
  "firstName": null,
  "lastName": null,
  "displayName": null,
  "language": null,
  "timezone": null,
} satisfies CreateHmailAccountRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateHmailAccountRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


