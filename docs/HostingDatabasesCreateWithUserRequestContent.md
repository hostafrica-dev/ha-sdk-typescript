
# HostingDatabasesCreateWithUserRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`database` | string
`dbuser` | string
`charset` | string
`collation` | string
`hostPatterns` | Array&lt;string&gt;
`privileges` | { [key: string]: boolean; }

## Example

```typescript
import type { HostingDatabasesCreateWithUserRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "database": null,
  "dbuser": null,
  "charset": null,
  "collation": null,
  "hostPatterns": null,
  "privileges": null,
} satisfies HostingDatabasesCreateWithUserRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingDatabasesCreateWithUserRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


