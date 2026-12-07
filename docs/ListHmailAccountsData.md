
# ListHmailAccountsData


## Properties

Name | Type
------------ | -------------
`message` | string
`accounts` | [Array&lt;HMailAccount&gt;](HMailAccount.md)

## Example

```typescript
import type { ListHmailAccountsData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "message": null,
  "accounts": null,
} satisfies ListHmailAccountsData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListHmailAccountsData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


