
# SandboxCreate


## Properties

Name | Type
------------ | -------------
`name` | string
`gpuType` | string
`gpuCount` | number
`image` | string
`env` | { [key: string]: string; }
`idleTimeout` | number
`maxLifetime` | number
`maxPricePerHour` | number
`mounts` | [Array&lt;SandboxMount&gt;](SandboxMount.md)

## Example

```typescript
import type { SandboxCreate } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "gpuType": rtx_a6000,
  "gpuCount": null,
  "image": pytorch/pytorch:2.5.1-cuda12.4-cudnn9-runtime,
  "env": null,
  "idleTimeout": null,
  "maxLifetime": null,
  "maxPricePerHour": null,
  "mounts": null,
} satisfies SandboxCreate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SandboxCreate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


