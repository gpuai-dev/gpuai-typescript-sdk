
# StorageUsageBucket


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`deletedAt` | Date
`sizeBytes` | number
`storageCost` | number
`egressCost` | number
`egressBytes` | number
`writeRequests` | number
`readRequests` | number

## Example

```typescript
import type { StorageUsageBucket } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "deletedAt": null,
  "sizeBytes": null,
  "storageCost": null,
  "egressCost": null,
  "egressBytes": null,
  "writeRequests": null,
  "readRequests": null,
} satisfies StorageUsageBucket

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageUsageBucket
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


