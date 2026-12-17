
# GPUMetricsChartsInner


## Properties

Name | Type
------------ | -------------
`name` | string
`title` | string
`unit` | string
`series` | [Array&lt;GPUMetricsChartsInnerSeriesInner&gt;](GPUMetricsChartsInnerSeriesInner.md)

## Example

```typescript
import type { GPUMetricsChartsInner } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "title": null,
  "unit": null,
  "series": null,
} satisfies GPUMetricsChartsInner

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GPUMetricsChartsInner
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


