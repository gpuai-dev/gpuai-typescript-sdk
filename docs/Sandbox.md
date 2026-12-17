
# Sandbox


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`gpuType` | string
`gpuCount` | number
`image` | string
`status` | string
`statusMessage` | string
`endReason` | string
`idleTimeout` | number
`maxLifetime` | number
`maxPricePerHour` | number
`warmStart` | boolean
`pricePerHour` | number
`costUsd` | number
`billedSeconds` | number
`instanceId` | string
`workDir` | string
`env` | { [key: string]: string; }
`mounts` | [Array&lt;SandboxMount&gt;](SandboxMount.md)
`createdAt` | Date
`billingStartedAt` | Date
`startedAt` | Date
`lastActivityAt` | Date
`endedAt` | Date
`expiresAt` | Date
`trial` | boolean

## Example

```typescript
import type { Sandbox } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "gpuType": null,
  "gpuCount": null,
  "image": null,
  "status": null,
  "statusMessage": null,
  "endReason": null,
  "idleTimeout": null,
  "maxLifetime": null,
  "maxPricePerHour": null,
  "warmStart": null,
  "pricePerHour": null,
  "costUsd": null,
  "billedSeconds": null,
  "instanceId": null,
  "workDir": null,
  "env": null,
  "mounts": null,
  "createdAt": null,
  "billingStartedAt": null,
  "startedAt": null,
  "lastActivityAt": null,
  "endedAt": null,
  "expiresAt": null,
  "trial": null,
} satisfies Sandbox

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Sandbox
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


