
# StorageMountSpec

A bucket to mount as a shared folder on the machine being created. At most 8 per machine, none inside another.

## Properties

Name | Type
------------ | -------------
`bucket` | string
`path` | string
`readOnly` | boolean

## Example

```typescript
import type { StorageMountSpec } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "bucket": my-data,
  "path": /mnt/storage/my-data,
  "readOnly": null,
} satisfies StorageMountSpec

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageMountSpec
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


