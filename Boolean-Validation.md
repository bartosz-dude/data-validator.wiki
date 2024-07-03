## Properties

* `type` which type of value this schema is. In this case it must be `"boolean"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `$` name for the [[schema variable|Dynamic-Schema#Schema-variables]] that will use target of this schema as a value.
* `match` value which the target boolean must match. [[Schema variable|Dynamic-Schema#Schema-variables]] can only be `boolean`.
* `customValidator` calls a function defined in the `validate()` options under `customVariables`. [[Schema variable|Dynamic-Schema#Schema-variables]] must be a [[CustomValidator|Dynamic-Schema#Custom-validator]].

## Interface

```typescript
interface BooleanSchema {
  type: "boolean"
  required?: boolean | SchemaVariable
  use$?: boolean
  $?: string
  match?: boolean | SchemaVariable
  customValidator?: SchemaVariable | SchemaVariable[]
}
```
