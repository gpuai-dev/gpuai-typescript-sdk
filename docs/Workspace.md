
# Workspace


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`template` | string
`gpuType` | string
`gpuCount` | number
`status` | string
`statusMessage` | string
`stopReason` | string
`idleTimeout` | number
`maxPricePerHour` | number
`url` | string
`pricePerHour` | number
`storageBytes` | number
`folderBytes` | number
`storageLimitBytes` | number
`storagePriceGbMonth` | number
`savedAt` | Date
`saveIntervalSeconds` | number
`gpuCost` | number
`storageCost` | number
`cost` | number
`ownerUserId` | string
`lastActiveAt` | Date
`createdAt` | Date
`machines` | [Array&lt;WorkspaceMachine&gt;](WorkspaceMachine.md)

## Example

```typescript
import type { Workspace } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "template": null,
  "gpuType": null,
  "gpuCount": null,
  "status": null,
  "statusMessage": null,
  "stopReason": null,
  "idleTimeout": null,
  "maxPricePerHour": null,
  "url": null,
  "pricePerHour": null,
  "storageBytes": null,
  "folderBytes": null,
  "storageLimitBytes": null,
  "storagePriceGbMonth": null,
  "savedAt": null,
  "saveIntervalSeconds": null,
  "gpuCost": null,
  "storageCost": null,
  "cost": null,
  "ownerUserId": null,
  "lastActiveAt": null,
  "createdAt": null,
  "machines": null,
} satisfies Workspace

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Workspace
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


