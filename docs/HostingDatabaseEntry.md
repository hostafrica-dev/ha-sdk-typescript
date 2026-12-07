
# HostingDatabaseEntry


## Properties

Name | Type
------------ | -------------
`database` | string
`sizeBytes` | number
`userCount` | number
`tableCount` | number
`definerIssues` | number

## Example

```typescript
import type { HostingDatabaseEntry } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "database": null,
  "sizeBytes": null,
  "userCount": null,
  "tableCount": null,
  "definerIssues": null,
} satisfies HostingDatabaseEntry

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingDatabaseEntry
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


