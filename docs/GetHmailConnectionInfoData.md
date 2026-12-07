
# GetHmailConnectionInfoData


## Properties

Name | Type
------------ | -------------
`message` | string
`webmailUrl` | string
`imap` | [HMailMailServerEndpoint](HMailMailServerEndpoint.md)
`pop3` | [HMailMailServerEndpoint](HMailMailServerEndpoint.md)
`smtp` | [HMailMailServerEndpoint](HMailMailServerEndpoint.md)
`smtpAlt` | [HMailMailServerEndpoint](HMailMailServerEndpoint.md)
`usernameHint` | string
`serviceId` | string

## Example

```typescript
import type { GetHmailConnectionInfoData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "message": null,
  "webmailUrl": null,
  "imap": null,
  "pop3": null,
  "smtp": null,
  "smtpAlt": null,
  "usernameHint": null,
  "serviceId": null,
} satisfies GetHmailConnectionInfoData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GetHmailConnectionInfoData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


