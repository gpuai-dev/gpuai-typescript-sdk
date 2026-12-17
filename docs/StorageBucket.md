
# StorageBucket


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`createdAt` | Date
`sizeBytes` | number
`objectCount` | number
`measuredAt` | Date
`costMonthToDate` | number
`status` | string

## Example

```typescript
import type { StorageBucket } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": my-data,
  "createdAt": null,
  "sizeBytes": null,
  "objectCount": null,
  "measuredAt": null,
  "costMonthToDate": null,
  "status": null,
} satisfies StorageBucket

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageBucket
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


