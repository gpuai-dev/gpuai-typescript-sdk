
# StorageUsage


## Properties

Name | Type
------------ | -------------
`periodStart` | Date
`periodEnd` | Date
`totalCost` | number
`storageCost` | number
`egressCost` | number
`egressBytes` | number
`writeRequests` | number
`readRequests` | number
`buckets` | [Array&lt;StorageUsageBucket&gt;](StorageUsageBucket.md)

## Example

```typescript
import type { StorageUsage } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "periodStart": null,
  "periodEnd": null,
  "totalCost": null,
  "storageCost": null,
  "egressCost": null,
  "egressBytes": null,
  "writeRequests": null,
  "readRequests": null,
  "buckets": null,
} satisfies StorageUsage

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageUsage
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


