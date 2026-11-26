
# ClusterK8sNode


## Properties

Name | Type
------------ | -------------
`name` | string
`ready` | boolean
`gpus` | number
`gpuPods` | number
`gpusInUse` | number

## Example

```typescript
import type { ClusterK8sNode } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "ready": null,
  "gpus": null,
  "gpuPods": null,
  "gpusInUse": null,
} satisfies ClusterK8sNode

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ClusterK8sNode
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


