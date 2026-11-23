
# ListPaymentMethods200Response


## Properties

Name | Type
------------ | -------------
`paymentMethods` | [Array&lt;SavedCard&gt;](SavedCard.md)
`savedCardChargeAllowed` | boolean
`savedCardChargeEnabled` | boolean
`maxChargeCents` | number
`dailyCapCents` | number

## Example

```typescript
import type { ListPaymentMethods200Response } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "paymentMethods": null,
  "savedCardChargeAllowed": null,
  "savedCardChargeEnabled": null,
  "maxChargeCents": null,
  "dailyCapCents": null,
} satisfies ListPaymentMethods200Response

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListPaymentMethods200Response
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


