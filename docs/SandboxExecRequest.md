
# SandboxExecRequest

Give exactly one of command, shell and code.

## Properties

Name | Type
------------ | -------------
`command` | Array&lt;string&gt;
`shell` | string
`code` | string
`cwd` | string
`env` | { [key: string]: string; }
`timeout` | number
`wait` | number

## Example

```typescript
import type { SandboxExecRequest } from '@gpuai/sdk'

// TODO: Update the object below with actual values
const example = {
  "command": [nvidia-smi, -L],
  "shell": nvidia-smi | head -20,
  "code": import torch; print(torch.cuda.is_available()),
  "cwd": null,
  "env": null,
  "timeout": null,
  "wait": null,
} satisfies SandboxExecRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SandboxExecRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


