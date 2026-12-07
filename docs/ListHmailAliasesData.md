
# ListHmailAliasesData


## Properties

Name | Type
------------ | -------------
`message` | string
`aliases` | [Array&lt;HMailAlias&gt;](HMailAlias.md)

## Example

```typescript
import type { ListHmailAliasesData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "message": null,
  "aliases": null,
} satisfies ListHmailAliasesData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListHmailAliasesData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


