
# ClusterReport


## Properties

Name | Type
------------ | -------------
`phase` | string
`rayReady` | boolean
`agentError` | string
`reportedAt` | Date

## Example

```typescript
import type { ClusterReport } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "phase": null,
  "rayReady": null,
  "agentError": null,
  "reportedAt": null,
} satisfies ClusterReport

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ClusterReport
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


