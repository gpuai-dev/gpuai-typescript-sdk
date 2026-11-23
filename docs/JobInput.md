
# JobInput


## Properties

Name | Type
------------ | -------------
`id` | string
`filename` | string
`bytes` | number
`uploadUrl` | string
`uploadExpiresAt` | Date
`expiresAt` | Date
`maxBytes` | number

## Example

```typescript
import type { JobInput } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "filename": null,
  "bytes": null,
  "uploadUrl": null,
  "uploadExpiresAt": null,
  "expiresAt": null,
  "maxBytes": null,
} satisfies JobInput

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JobInput
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


