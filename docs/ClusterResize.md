
# ClusterResize


## Properties

Name | Type
------------ | -------------
`minNodes` | number
`maxNodes` | number
`idleTimeout` | number

## Example

```typescript
import type { ClusterResize } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "minNodes": null,
  "maxNodes": null,
  "idleTimeout": null,
} satisfies ClusterResize

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ClusterResize
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


