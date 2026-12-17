
# CreatedStorageMount


## Properties

Name | Type
------------ | -------------
`id` | string
`bucket` | string
`targetType` | string
`targetId` | string
`path` | string
`readOnly` | boolean
`createdAt` | Date
`installCommand` | string
`installExpiresAt` | Date

## Example

```typescript
import type { CreatedStorageMount } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "bucket": null,
  "targetType": null,
  "targetId": null,
  "path": null,
  "readOnly": null,
  "createdAt": null,
  "installCommand": null,
  "installExpiresAt": null,
} satisfies CreatedStorageMount

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreatedStorageMount
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


