
# HostingResourceUsage

Per-resource usage counter from api_session_user_usage.

## Properties

Name | Type
------------ | -------------
`usage` | number
`limit` | number
`unlimited` | boolean

## Example

```typescript
import type { HostingResourceUsage } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "usage": null,
  "limit": null,
  "unlimited": null,
} satisfies HostingResourceUsage

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingResourceUsage
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


