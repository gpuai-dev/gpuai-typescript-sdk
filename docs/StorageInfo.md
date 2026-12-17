
# StorageInfo


## Properties

Name | Type
------------ | -------------
`endpoint` | string
`region` | string
`priceGbMonth` | number
`egressPriceGb` | number
`writeRequestPrice1k` | number
`readRequestPrice1k` | number
`limitBytes` | number
`usedBytes` | number
`bucketCount` | number
`maxBuckets` | number
`balanceRule` | string
`restricted` | boolean
`restrictedReason` | string
`unpaidDeleteAt` | Date
`mountDefaultRoot` | string

## Example

```typescript
import type { StorageInfo } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "endpoint": https://s3.gpu.ai,
  "region": us-west-2,
  "priceGbMonth": 0.05,
  "egressPriceGb": 0.113,
  "writeRequestPrice1k": 0.00575,
  "readRequestPrice1k": 4.6E-4,
  "limitBytes": null,
  "usedBytes": null,
  "bucketCount": null,
  "maxBuckets": null,
  "balanceRule": null,
  "restricted": null,
  "restrictedReason": null,
  "unpaidDeleteAt": null,
  "mountDefaultRoot": /mnt/storage,
} satisfies StorageInfo

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StorageInfo
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


