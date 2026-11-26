
# ClusterMachine


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`role` | string
`status` | string
`instanceId` | string
`gpuType` | string
`gpuCount` | number
`pricePerHour` | number
`address` | string
`readyAt` | Date
`idleSince` | Date
`terminatedAt` | Date
`terminateReason` | string
`createdAt` | Date

## Example

```typescript
import type { ClusterMachine } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "role": null,
  "status": null,
  "instanceId": null,
  "gpuType": null,
  "gpuCount": null,
  "pricePerHour": null,
  "address": null,
  "readyAt": null,
  "idleSince": null,
  "terminatedAt": null,
  "terminateReason": null,
  "createdAt": null,
} satisfies ClusterMachine

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ClusterMachine
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


