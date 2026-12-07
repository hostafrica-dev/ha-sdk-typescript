
# HostingFilemanagerUploadRequestContent


## Properties

Name | Type
------------ | -------------
`serviceId` | string
`dir` | string
`name` | string
`content` | string
`contentBase64` | string

## Example

```typescript
import type { HostingFilemanagerUploadRequestContent } from '@hostafrica/ha-sdk-typescript'

// TODO: Update the object below with actual values
const example = {
  "serviceId": null,
  "dir": null,
  "name": null,
  "content": null,
  "contentBase64": null,
} satisfies HostingFilemanagerUploadRequestContent

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HostingFilemanagerUploadRequestContent
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


