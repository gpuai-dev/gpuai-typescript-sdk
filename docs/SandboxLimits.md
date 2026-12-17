
# SandboxLimits


## Properties

Name | Type
------------ | -------------
`defaultImage` | string
`defaultIdleTimeout` | number
`defaultMaxLifetime` | number
`maxLifetime` | number
`maxConcurrent` | number
`maxFileBytes` | number
`maxOutputBytes` | number
`minBilledSeconds` | number
`warmGpuTypes` | Array&lt;string&gt;
`mountsAvailable` | boolean
`portsAvailable` | boolean

## Example

```typescript
import type { SandboxLimits } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "defaultImage": null,
  "defaultIdleTimeout": null,
  "defaultMaxLifetime": null,
  "maxLifetime": null,
  "maxConcurrent": null,
  "maxFileBytes": null,
  "maxOutputBytes": null,
  "minBilledSeconds": null,
  "warmGpuTypes": null,
  "mountsAvailable": null,
  "portsAvailable": null,
} satisfies SandboxLimits

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SandboxLimits
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


