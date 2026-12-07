
# HostingDbUserForDatabaseEntry


## Properties

Name | Type
------------ | -------------
`dbuser` | string
`hostPatterns` | Array&lt;string&gt;
`conflictingHosts` | boolean
`privileges` | any

## Example

```typescript
import type { HostingDbUserForDatabaseEntry } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "dbuser": null,
  "hostPatterns": null,
  "conflictingHosts": null,
  "privileges": null,
} satisfies HostingDbUserForDatabaseEntry

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingDbUserForDatabaseEntry
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


