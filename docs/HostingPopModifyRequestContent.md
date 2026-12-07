
# HostingPopModifyRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`domain` | string
`user` | string
`quota` | string
`limit` | number

## Example

```typescript
import type { HostingPopModifyRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "domain": null,
  "user": null,
  "quota": null,
  "limit": null,
} satisfies HostingPopModifyRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingPopModifyRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


