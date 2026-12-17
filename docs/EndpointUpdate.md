
# EndpointUpdate


## Properties

Name | Type
------------ | -------------
`minReplicas` | number
`maxReplicas` | number
`idleTimeout` | number
`targetConcurrency` | number
`maxPricePerHour` | number

## Example

```typescript
import type { EndpointUpdate } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "minReplicas": null,
  "maxReplicas": null,
  "idleTimeout": null,
  "targetConcurrency": null,
  "maxPricePerHour": null,
} satisfies EndpointUpdate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as EndpointUpdate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


