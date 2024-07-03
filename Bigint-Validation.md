## Properties

* `type` which type of value this schema is. In this case it must be `"bigint"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `$` name for the [[schema variable|Dynamic-Schema#Schema-variables]] that will use target of this schema as a value.
* `match` exact or a range bigint which the target bigint must match. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `bigint` or `bigint[]`. In ranges it can only be `bigint`.
* `customValidator` calls a function defined in the `validate()` options under `customVariables`. [[Schema variable|Dynamic-Schema#Schema-variables]] must be a [[CustomValidator|Dynamic-Schema#Custom-validator]].

## Interface

```typescript
interface BigintSchema {
  type: "bigint"
  required?: boolean | SchemaVariable
  use$?: boolean
  $?: string
  match?:
    | bigint
    | (bigint | SchemaVariable)[]
    | SchemaVariable
    | {
        min?: bigint | SchemaVariable
        max?: bigint | SchemaVariable
      }
    | {
        min?: bigint | SchemaVariable
        max?: bigint | SchemaVariable
      }[]
  customValidator?: SchemaVariable | SchemaVariable[]
}
```
