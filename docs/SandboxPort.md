
# SandboxPort


## Properties

Name | Type
------------ | -------------
`port` | number
`url` | string
`status` | string
`error` | string
`createdAt` | Date

## Example

```typescript
import type { SandboxPort } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "port": null,
  "url": null,
  "status": null,
  "error": null,
  "createdAt": null,
} satisfies SandboxPort

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SandboxPort
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


