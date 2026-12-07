
# HostingSessionStateData


## Properties

Name | Type
------------ | -------------
`newMessages` | number
`newTickets` | number
`effectiveUsername` | string
`selectedDomain` | string
`skinVersion` | string
`systemPackageUpdates` | number
`pluginUpdates` | number
`isUpdateAvailable` | boolean
`licenseExpired` | boolean

## Example

```typescript
import type { HostingSessionStateData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "newMessages": null,
  "newTickets": null,
  "effectiveUsername": null,
  "selectedDomain": null,
  "skinVersion": null,
  "systemPackageUpdates": null,
  "pluginUpdates": null,
  "isUpdateAvailable": null,
  "licenseExpired": null,
} satisfies HostingSessionStateData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingSessionStateData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


