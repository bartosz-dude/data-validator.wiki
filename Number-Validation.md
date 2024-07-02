## Properties

* `type` which type of value this schema is. In this case it must be `"number"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `$` name for the [[schema variable|Dynamic-Schema#Schema-variables]] that will use target of this schema as a value.
* `match` exact or a range number which the target number must match. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `number` or `number[]`. In ranges it can only be `number`.

## Interface

```typescript
interface NumberSchema {
  type: "number"
  required?: boolean | SchemaVariable
  use$?: boolean
  $?: string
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
}
```
