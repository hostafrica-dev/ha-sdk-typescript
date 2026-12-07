
# HostingFileListData


## Properties

Name | Type
------------ | -------------
`canonicalPath` | string
`files` | [Array&lt;HostingFileEntry&gt;](HostingFileEntry.md)
`filesMatched` | number
`filesTotal` | number
`filesLimit` | number

## Example

```typescript
import type { HostingFileListData } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "canonicalPath": null,
  "files": null,
  "filesMatched": null,
  "filesTotal": null,
  "filesLimit": null,
} satisfies HostingFileListData

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingFileListData
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


