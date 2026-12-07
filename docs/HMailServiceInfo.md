
# HMailServiceInfo

HMailPlus / openxchange service row from filtered GET /api/v1/services

## Properties

Name | Type
------------ | -------------
`serviceId` | string
`domain` | string
`status` | string
`product` | string
`productGroup` | string
`productModule` | string
`billingCycle` | string
`nextDueDate` | string
`registrationDate` | string

## Example

```typescript
import type { HMailServiceInfo } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "domain": null,
  "status": null,
  "product": null,
  "productGroup": null,
  "productModule": null,
  "billingCycle": null,
  "nextDueDate": null,
  "registrationDate": null,
} satisfies HMailServiceInfo

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HMailServiceInfo
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


