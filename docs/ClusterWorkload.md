
# ClusterWorkload


## Properties

Name | Type
------------ | -------------
`namespace` | string
`name` | string
`kind` | string
`owner` | string
`queue` | string
`status` | string
`gpus` | number
`node` | string
`reason` | string
`createdAt` | Date

## Example

```typescript
import type { ClusterWorkload } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "namespace": null,
  "name": null,
  "kind": null,
  "owner": null,
  "queue": null,
  "status": null,
  "gpus": null,
  "node": null,
  "reason": null,
  "createdAt": null,
} satisfies ClusterWorkload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ClusterWorkload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


