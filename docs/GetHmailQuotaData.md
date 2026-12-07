
# GetHmailQuotaData


## Properties

Name | Type
------------ | -------------
`message` | string
`emailAccounts` | [HMailQuotaBucket](HMailQuotaBucket.md)
`emailAliases` | [HMailQuotaBucket](HMailQuotaBucket.md)
`emailForwarders` | [HMailQuotaBucket](HMailQuotaBucket.md)

## Example

```typescript
import type { GetHmailQuotaData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "message": null,
  "emailAccounts": null,
  "emailAliases": null,
  "emailForwarders": null,
} satisfies GetHmailQuotaData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetHmailQuotaData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


