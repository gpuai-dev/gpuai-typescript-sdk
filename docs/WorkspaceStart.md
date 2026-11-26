
# WorkspaceStart


## Properties

Name | Type
------------ | -------------
`gpuType` | string
`gpuCount` | number
`offeringId` | string
`maxPricePerHour` | number

## Example

```typescript
import type { WorkspaceStart } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "gpuType": null,
  "gpuCount": null,
  "offeringId": null,
  "maxPricePerHour": null,
} satisfies WorkspaceStart

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WorkspaceStart
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


