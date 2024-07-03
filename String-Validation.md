## Properties

* `type` which type of value this schema is. In this case it must be `"string"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `$` name for the [[schema variable|Dynamic-Schema#Schema-variables]] that will use target of this schema as a value.
* `match` value which the target string must match. [[Schema variable|Dynamic-Schema#Schema-variables]] can be either `string` or `string[]`.
* `length` exact or a range number of the length of the target string. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `number` or `number[]`. In ranges it can only be `number`.
* `customValidator` calls a function defined in the `validate()` options under `customVariables`. [[Schema variable|Dynamic-Schema#Schema-variables]] must be a [[CustomValidator|Dynamic-Schema#Custom-validator]].

## Interface

```typescript
interface StringSchema {
  type: "string"
  required?: boolean | SchemaVariable
  use$?: boolean
  $?: string
  match?: RegExp | string | string[] | SchemaVariable
  length?:
    | number
    | (number | SchemaVariable)[]
    | SchemaVariable
    | {
        min?: number | SchemaVariable
        max?: number | SchemaVariable
      }
    | {
        min?: number | SchemaVariable
        max?: number | SchemaVariable
      }[]
  customValidator?: SchemaVariable | SchemaVariable[]
}
```
