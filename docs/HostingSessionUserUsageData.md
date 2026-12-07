
# HostingSessionUserUsageData


## Properties

Name | Type
------------ | -------------
`dbQuotaBytes` | number
`emailDeliveries` | number
`emailDeliveriesIncoming` | number
`emailDeliveriesOutgoing` | number
`emailQuotaBytes` | number
`otherQuotaBytes` | number
`quotaWithoutSystemBytes` | number
`autoresponders` | [HostingResourceUsage](HostingResourceUsage.md)
`bandwidthBytes` | [HostingResourceUsage](HostingResourceUsage.md)
`domainPointers` | [HostingResourceUsage](HostingResourceUsage.md)
`domains` | [HostingResourceUsage](HostingResourceUsage.md)
`emailAccounts` | [HostingResourceUsage](HostingResourceUsage.md)
`emailForwarders` | [HostingResourceUsage](HostingResourceUsage.md)
`ftpAccounts` | [HostingResourceUsage](HostingResourceUsage.md)
`inode` | [HostingResourceUsage](HostingResourceUsage.md)
`mailingLists` | [HostingResourceUsage](HostingResourceUsage.md)
`mySqlDatabases` | [HostingResourceUsage](HostingResourceUsage.md)
`quotaBytes` | [HostingResourceUsage](HostingResourceUsage.md)
`subdomains` | [HostingResourceUsage](HostingResourceUsage.md)

## Example

```typescript
import type { HostingSessionUserUsageData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "dbQuotaBytes": null,
  "emailDeliveries": null,
  "emailDeliveriesIncoming": null,
  "emailDeliveriesOutgoing": null,
  "emailQuotaBytes": null,
  "otherQuotaBytes": null,
  "quotaWithoutSystemBytes": null,
  "autoresponders": null,
  "bandwidthBytes": null,
  "domainPointers": null,
  "domains": null,
  "emailAccounts": null,
  "emailForwarders": null,
  "ftpAccounts": null,
  "inode": null,
  "mailingLists": null,
  "mySqlDatabases": null,
  "quotaBytes": null,
  "subdomains": null,
} satisfies HostingSessionUserUsageData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingSessionUserUsageData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


