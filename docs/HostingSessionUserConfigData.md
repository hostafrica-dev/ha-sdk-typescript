
# HostingSessionUserConfigData


## Properties

Name | Type
------------ | -------------
`username` | string
`name` | string
`userType` | string
`domain` | string
`domains` | Array&lt;string&gt;
`dateCreated` | string
`suspended` | boolean
`account` | boolean
`aftp` | boolean
`catchAll` | boolean
`cgi` | boolean
`clamav` | boolean
`cron` | boolean
`dnsControl` | boolean
`git` | boolean
`loginKeys` | boolean
`nginxUnit` | boolean
`php` | boolean
`redis` | boolean
`spam` | boolean
`ssh` | boolean
`ssl` | boolean
`twoStepAuth` | boolean
`twoStepAuthReportFailures` | boolean
`wordpress` | boolean
`autorespondersLim` | number
`bandwidthLim` | number
`domainPointersLim` | number
`domainsLim` | number
`emailAccountsLim` | number
`emailForwardersLim` | number
`ftpAccountsLim` | number
`inodeLim` | number
`mailingListsLim` | number
`mySqlDatabasesLim` | number
`quotaLim` | number
`subdomainsLim` | number
`usersLim` | number
`usersManageDomains` | number

## Example

```typescript
import type { HostingSessionUserConfigData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "username": null,
  "name": null,
  "userType": null,
  "domain": null,
  "domains": null,
  "dateCreated": null,
  "suspended": null,
  "account": null,
  "aftp": null,
  "catchAll": null,
  "cgi": null,
  "clamav": null,
  "cron": null,
  "dnsControl": null,
  "git": null,
  "loginKeys": null,
  "nginxUnit": null,
  "php": null,
  "redis": null,
  "spam": null,
  "ssh": null,
  "ssl": null,
  "twoStepAuth": null,
  "twoStepAuthReportFailures": null,
  "wordpress": null,
  "autorespondersLim": null,
  "bandwidthLim": null,
  "domainPointersLim": null,
  "domainsLim": null,
  "emailAccountsLim": null,
  "emailForwardersLim": null,
  "ftpAccountsLim": null,
  "inodeLim": null,
  "mailingListsLim": null,
  "mySqlDatabasesLim": null,
  "quotaLim": null,
  "subdomainsLim": null,
  "usersLim": null,
  "usersManageDomains": null,
} satisfies HostingSessionUserConfigData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingSessionUserConfigData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


