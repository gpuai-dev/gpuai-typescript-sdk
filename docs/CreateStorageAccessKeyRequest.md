
# CreateStorageAccessKeyRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`permission` | string
`buckets` | Array&lt;string&gt;
`allBuckets` | boolean
`expiresIn` | number

## Example

```typescript
import type { CreateStorageAccessKeyRequest } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": laptop,
  "permission": null,
  "buckets": null,
  "allBuckets": null,
  "expiresIn": null,
} satisfies CreateStorageAccessKeyRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateStorageAccessKeyRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


