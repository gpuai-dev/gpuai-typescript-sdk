
# WorkspaceTemplateList


## Properties

Name | Type
------------ | -------------
`data` | [Array&lt;WorkspaceTemplate&gt;](WorkspaceTemplate.md)
`storagePriceGbMonth` | number
`storageLimitBytes` | number
`saveIntervalSeconds` | number

## Example

```typescript
import type { WorkspaceTemplateList } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "data": null,
  "storagePriceGbMonth": null,
  "storageLimitBytes": null,
  "saveIntervalSeconds": null,
} satisfies WorkspaceTemplateList

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WorkspaceTemplateList
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


