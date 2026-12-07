
# HostingSiteBackupCreateRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`domain` | string
`items` | Array&lt;string&gt;

## Example

```typescript
import type { HostingSiteBackupCreateRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "domain": null,
  "items": null,
} satisfies HostingSiteBackupCreateRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingSiteBackupCreateRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


