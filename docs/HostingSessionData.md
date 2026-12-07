
# HostingSessionData

Session info from api_session (experimental; nested blobs kept as Document).

## Properties

Name | Type
------------ | -------------
`effectiveUsername` | string
`effectiveRole` | string
`homeDir` | string
`selectedDomain` | string
`demo` | boolean
`ticketsEnabled` | boolean
`allowedCommands` | Array&lt;string&gt;
`configFeatures` | any
`directadminConfig` | any

## Example

```typescript
import type { HostingSessionData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "effectiveUsername": null,
  "effectiveRole": null,
  "homeDir": null,
  "selectedDomain": null,
  "demo": null,
  "ticketsEnabled": null,
  "allowedCommands": null,
  "configFeatures": null,
  "directadminConfig": null,
} satisfies HostingSessionData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingSessionData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


