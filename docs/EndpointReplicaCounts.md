
# EndpointReplicaCounts


## Properties

Name | Type
------------ | -------------
`starting` | number
`ready` | number
`draining` | number
`desired` | number

## Example

```typescript
import type { EndpointReplicaCounts } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "starting": null,
  "ready": null,
  "draining": null,
  "desired": null,
} satisfies EndpointReplicaCounts

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as EndpointReplicaCounts
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


