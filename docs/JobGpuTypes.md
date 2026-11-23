
# JobGpuTypes


## Properties

Name | Type
------------ | -------------
`data` | [Array&lt;JobGpuTypesDataInner&gt;](JobGpuTypesDataInner.md)
`complete` | boolean
`capacityChecked` | boolean

## Example

```typescript
import type { JobGpuTypes } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "data": null,
  "complete": null,
  "capacityChecked": null,
} satisfies JobGpuTypes

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JobGpuTypes
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


