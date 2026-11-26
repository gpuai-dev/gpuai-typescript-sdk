
# ClusterQueue


## Properties

Name | Type
------------ | -------------
`name` | string
`priority` | number
`gpuQuota` | number
`gpuLimit` | number
`allocatedGpus` | number
`pendingGpus` | number

## Example

```typescript
import type { ClusterQueue } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "priority": null,
  "gpuQuota": null,
  "gpuLimit": null,
  "allocatedGpus": null,
  "pendingGpus": null,
} satisfies ClusterQueue

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ClusterQueue
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


