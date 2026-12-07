
# HostingSubdomainCreateRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`domain` | string
`subdomain` | string

## Example

```typescript
import type { HostingSubdomainCreateRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "domain": null,
  "subdomain": null,
} satisfies HostingSubdomainCreateRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingSubdomainCreateRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


