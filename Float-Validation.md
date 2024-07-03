## Properties

* `type` which type of value this schema is. In this case it must be `"float"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `$` name for the [[schema variable|Dynamic-Schema#Schema-variables]] that will use target of this schema as a value.
* `fractionRequired` when `true` it forces the number to be a fraction i.e. `1` will fail, but `1.1` will be ok. When not `true` both cases will be ok.
* `match` exact or a range number which the target number must match. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `number` or `number[]`. In ranges it can only be `number`.
* `customValidator` calls a function defined in the `validate()` options under `customVariables`. [[Schema variable|Dynamic-Schema#Schema-variables]] must be a [[CustomValidator|Dynamic-Schema#Custom-validator]].

## Interface

```typescript
interface FloatSchema {
  type: "float"
  required?: boolean | SchemaVariable
  use$?: boolean
  $?: string
  fractionRequired?: boolean
  match?:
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
