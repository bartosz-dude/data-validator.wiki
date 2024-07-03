

## Properties

* `type` which type of value this schema is. In this case it must be `"integer"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `$` name for the [[schema variable|Dynamic-Schema#Schema-variables]] that will use target of this schema as a value.
* `match` exact or a range number which the target number must match. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `number` or `number[]`. In ranges it can only be `number`. Using float number (`1.23`) will make the validation fail, though if using range it will match any integer between min and max. `{ min: 1.5, max: 2.5 }` can only match 2, `{ min: 1.1, max: 1.9 }` will match none.
* `customValidator` calls a function defined in the `validate()` options under `customVariables`. [[Schema variable|Dynamic-Schema#Schema-variables]] must be a [[CustomValidator|Dynamic-Schema#Custom-validator]].

## Interface

```typescript
interface IntegerSchema {
  type: "integer"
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
  customValidator?: SchemaVariable | SchemaVariable[]
}
```
