
# CardDeposit

A started card top-up.

## Properties

Name | Type
------------ | -------------
`depositId` | string
`method` | string
`status` | string
`amountCents` | number
`cardBrand` | string
`cardLast4` | string
`actionUrl` | string
`checkoutUrl` | string

## Example

```typescript
import type { CardDeposit } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "depositId": null,
  "method": null,
  "status": null,
  "amountCents": null,
  "cardBrand": null,
  "cardLast4": null,
  "actionUrl": null,
  "checkoutUrl": null,
} satisfies CardDeposit

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CardDeposit
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


