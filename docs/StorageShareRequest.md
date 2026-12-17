
# StorageShareRequest


## Properties

Name | Type
------------ | -------------
`key` | string
`expiresIn` | number

## Example

```typescript
import type { StorageShareRequest } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "key": results/run1.tar.gz,
  "expiresIn": null,
} satisfies StorageShareRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageShareRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


