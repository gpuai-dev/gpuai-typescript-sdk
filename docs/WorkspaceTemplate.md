
# WorkspaceTemplate


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`python` | string
`packages` | Array&lt;string&gt;
`notebook` | string
`minVramGb` | number
`app` | [WorkspaceTemplateApp](WorkspaceTemplateApp.md)

## Example

```typescript
import type { WorkspaceTemplate } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "python": null,
  "packages": null,
  "notebook": null,
  "minVramGb": null,
  "app": null,
} satisfies WorkspaceTemplate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WorkspaceTemplate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


