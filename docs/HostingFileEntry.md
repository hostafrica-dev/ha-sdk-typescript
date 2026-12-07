
# HostingFileEntry


## Properties

Name | Type
------------ | -------------
`name` | string
`entryType` | string
`symlink` | boolean
`symlinkResolved` | string
`sizeBytes` | number
`sizeOnDiskBytes` | number
`mode` | string
`user` | string
`modifyTime` | string

## Example

```typescript
import type { HostingFileEntry } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "entryType": null,
  "symlink": null,
  "symlinkResolved": null,
  "sizeBytes": null,
  "sizeOnDiskBytes": null,
  "mode": null,
  "user": null,
  "modifyTime": null,
} satisfies HostingFileEntry

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingFileEntry
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


