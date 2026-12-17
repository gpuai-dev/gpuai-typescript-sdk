
# SandboxFileList


## Properties

Name | Type
------------ | -------------
`path` | string
`data` | [Array&lt;SandboxFileEntry&gt;](SandboxFileEntry.md)
`truncated` | boolean

## Example

```typescript
import type { SandboxFileList } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "path": null,
  "data": null,
  "truncated": null,
} satisfies SandboxFileList

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SandboxFileList
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


