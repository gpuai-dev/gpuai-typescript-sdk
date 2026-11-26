
# GPUStockType


## Properties

Name | Type
------------ | -------------
`gpuType` | string
`gpuCount` | number
`vramGb` | number
`inStock` | boolean
`pricePerHour` | number
`highestPricePerHour` | number
`regions` | Array&lt;string&gt;
`vmInStock` | boolean

## Example

```typescript
import type { GPUStockType } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "gpuType": rtx_a6000,
  "gpuCount": null,
  "vramGb": null,
  "inStock": null,
  "pricePerHour": null,
  "highestPricePerHour": null,
  "regions": null,
  "vmInStock": null,
} satisfies GPUStockType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as GPUStockType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


