
# CreateHmailAliasRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`mailboxUserId` | string
`alias` | string

## Example

```typescript
import type { CreateHmailAliasRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "mailboxUserId": null,
  "alias": null,
} satisfies CreateHmailAliasRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateHmailAliasRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


