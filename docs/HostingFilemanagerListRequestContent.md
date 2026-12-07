
# HostingFilemanagerListRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`path` | string
`query` | string
`limit` | number
`offset` | number

## Example

```typescript
import type { HostingFilemanagerListRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "path": null,
  "query": null,
  "limit": null,
  "offset": null,
} satisfies HostingFilemanagerListRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingFilemanagerListRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


