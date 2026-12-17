
# SandboxMount

A Storage bucket mounted as a folder in the sandbox. What the sandbox writes there is saved in the bucket. The access key behind it is made for this sandbox alone, reaches only this bucket, and is revoked when the sandbox ends. Storage bills the bucket as usual; the mount is free.

## Properties

Name | Type
------------ | -------------
`kind` | string
`name` | string
`path` | string
`readOnly` | boolean

## Example

```typescript
import type { SandboxMount } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "kind": null,
  "name": my-data,
  "path": /mnt/data,
  "readOnly": null,
} satisfies SandboxMount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SandboxMount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


