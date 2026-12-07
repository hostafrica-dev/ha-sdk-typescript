
# HMailAccount

Mailbox / account on an HMailPlus service

## Properties

Name | Type
------------ | -------------
`userId` | string
`email` | string
`displayName` | string
`firstName` | string
`lastName` | string
`quotaMb` | number
`usedQuotaMb` | number
`enabled` | boolean
`language` | string
`timezone` | string

## Example

```typescript
import type { HMailAccount } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "userId": null,
  "email": null,
  "displayName": null,
  "firstName": null,
  "lastName": null,
  "quotaMb": null,
  "usedQuotaMb": null,
  "enabled": null,
  "language": null,
  "timezone": null,
} satisfies HMailAccount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HMailAccount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


