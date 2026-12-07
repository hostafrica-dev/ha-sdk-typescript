
# HostingEmailQuotaData

Email quota breakdown (DirectAdmin returns many values as strings).

## Properties

Name | Type
------------ | -------------
`imap` | string
`imapBytes` | string
`inbox` | string
`inboxBytes` | string
`quota` | string
`spam` | string
`spamBytes` | string
`total` | string
`totalBytes` | string
`webmail` | string
`webmailBytes` | string

## Example

```typescript
import type { HostingEmailQuotaData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "imap": null,
  "imapBytes": null,
  "inbox": null,
  "inboxBytes": null,
  "quota": null,
  "spam": null,
  "spamBytes": null,
  "total": null,
  "totalBytes": null,
  "webmail": null,
  "webmailBytes": null,
} satisfies HostingEmailQuotaData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingEmailQuotaData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


