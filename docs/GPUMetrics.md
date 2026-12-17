
# GPUMetrics

GPU Observability for one job or cluster: one chart per metric, one series per GPU.

## Properties

Name | Type
------------ | -------------
`enabled` | boolean
`start` | Date
`end` | Date
`stepSeconds` | number
`charts` | [Array&lt;GPUMetricsChartsInner&gt;](GPUMetricsChartsInner.md)

## Example

```typescript
import type { GPUMetrics } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "enabled": null,
  "start": null,
  "end": null,
  "stepSeconds": null,
  "charts": null,
} satisfies GPUMetrics

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GPUMetrics
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


