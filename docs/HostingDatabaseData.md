
# HostingDatabaseData


## Properties

Name | Type
------------ | -------------
`database` | string
`defaultCharset` | string
`defaultCollation` | string
`sizeBytes` | number
`userCount` | number
`tableCount` | number
`viewCount` | number
`triggerCount` | number
`eventCount` | number
`routineCount` | number
`definerIssues` | number

## Example

```typescript
import type { HostingDatabaseData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "database": null,
  "defaultCharset": null,
  "defaultCollation": null,
  "sizeBytes": null,
  "userCount": null,
  "tableCount": null,
  "viewCount": null,
  "triggerCount": null,
  "eventCount": null,
  "routineCount": null,
  "definerIssues": null,
} satisfies HostingDatabaseData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingDatabaseData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


