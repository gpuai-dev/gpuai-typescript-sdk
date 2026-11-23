
# JobOutputs


## Properties

Name | Type
------------ | -------------
`status` | string
`message` | string
`outputsPath` | string
`filename` | string
`bytes` | number
`files` | [Array&lt;JobOutputFile&gt;](JobOutputFile.md)
`attempt` | number
`createdAt` | Date
`expiresAt` | Date
`url` | string
`urlExpiresAt` | Date
`maxBytes` | number

## Example

```typescript
import type { JobOutputs } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "status": null,
  "message": null,
  "outputsPath": null,
  "filename": null,
  "bytes": null,
  "files": null,
  "attempt": null,
  "createdAt": null,
  "expiresAt": null,
  "url": null,
  "urlExpiresAt": null,
  "maxBytes": null,
} satisfies JobOutputs

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JobOutputs
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


