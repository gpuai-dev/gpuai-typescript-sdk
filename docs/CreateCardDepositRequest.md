
# CreateCardDepositRequest


## Properties

Name | Type
------------ | -------------
`amountCents` | number
`paymentMethodId` | string

## Example

```typescript
import type { CreateCardDepositRequest } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "amountCents": 5000,
  "paymentMethodId": null,
} satisfies CreateCardDepositRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreateCardDepositRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


