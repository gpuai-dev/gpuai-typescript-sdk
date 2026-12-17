
# StorageMount


## Properties

Name | Type
------------ | -------------
`id` | string
`bucket` | string
`targetType` | string
`targetId` | string
`path` | string
`readOnly` | boolean
`createdAt` | Date

## Example

```typescript
import type { StorageMount } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "bucket": null,
  "targetType": null,
  "targetId": null,
  "path": /mnt/storage/my-data,
  "readOnly": null,
  "createdAt": null,
} satisfies StorageMount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageMount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


