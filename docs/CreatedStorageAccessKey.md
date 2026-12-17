
# CreatedStorageAccessKey


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`accessKeyId` | string
`permission` | string
`allBuckets` | boolean
`buckets` | Array&lt;string&gt;
`createdAt` | Date
`lastUsedAt` | Date
`expiresAt` | Date
`secretAccessKey` | string
`endpoint` | string
`region` | string

## Example

```typescript
import type { CreatedStorageAccessKey } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "accessKeyId": null,
  "permission": null,
  "allBuckets": null,
  "buckets": null,
  "createdAt": null,
  "lastUsedAt": null,
  "expiresAt": null,
  "secretAccessKey": null,
  "endpoint": null,
  "region": null,
} satisfies CreatedStorageAccessKey

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreatedStorageAccessKey
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


