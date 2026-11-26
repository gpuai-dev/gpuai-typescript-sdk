
# ClusterNodeCounts


## Properties

Name | Type
------------ | -------------
`starting` | number
`joining` | number
`ready` | number
`draining` | number
`terminating` | number

## Example

```typescript
import type { ClusterNodeCounts } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "starting": null,
  "joining": null,
  "ready": null,
  "draining": null,
  "terminating": null,
} satisfies ClusterNodeCounts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ClusterNodeCounts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


