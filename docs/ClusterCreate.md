
# ClusterCreate


## Properties

Name | Type
------------ | -------------
`name` | string
`gpuType` | string
`gpusPerNode` | number
`minNodes` | number
`maxNodes` | number
`regions` | Array&lt;string&gt;
`placement` | string
`idleTimeout` | number
`maxPricePerHour` | number
`mounts` | [Array&lt;StorageMountSpec&gt;](StorageMountSpec.md)

## Example

```typescript
import type { ClusterCreate } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": train,
  "gpuType": h100_sxm,
  "gpusPerNode": null,
  "minNodes": null,
  "maxNodes": null,
  "regions": null,
  "placement": null,
  "idleTimeout": null,
  "maxPricePerHour": null,
  "mounts": null,
} satisfies ClusterCreate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ClusterCreate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


