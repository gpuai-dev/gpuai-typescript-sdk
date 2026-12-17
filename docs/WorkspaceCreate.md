
# WorkspaceCreate


## Properties

Name | Type
------------ | -------------
`name` | string
`template` | string
`gpuType` | string
`gpuCount` | number
`idleTimeout` | number
`maxPricePerHour` | number
`offeringId` | string
`mounts` | [Array&lt;StorageMountSpec&gt;](StorageMountSpec.md)

## Example

```typescript
import type { WorkspaceCreate } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "template": null,
  "gpuType": rtx_4090,
  "gpuCount": null,
  "idleTimeout": null,
  "maxPricePerHour": null,
  "offeringId": null,
  "mounts": null,
} satisfies WorkspaceCreate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WorkspaceCreate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


