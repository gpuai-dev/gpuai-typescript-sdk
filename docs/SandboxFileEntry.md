
# SandboxFileEntry


## Properties

Name | Type
------------ | -------------
`name` | string
`type` | string
`size` | number
`modifiedAt` | number

## Example

```typescript
import type { SandboxFileEntry } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "type": null,
  "size": null,
  "modifiedAt": null,
} satisfies SandboxFileEntry

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SandboxFileEntry
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


