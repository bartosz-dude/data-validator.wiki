I think this one is kinda pointless, if you have a use case for this I would like to see it.

## Properties

* `type` which type of value this schema is. In this case it must be `"undefined"`.
* `required` when `true` target can only be `undefined`, but when `false` it can be any type.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `customValidator` calls a function defined in the `validate()` options under `customVariables`. [[Schema variable|Dynamic-Schema#Schema-variables]] must be a [[CustomValidator|Dynamic-Schema#Custom-validator]].

## Interface

```typescript
interface UndefinedSchema {
  type: "undefined"
  required?: boolean | SchemaVariable
  use$?: boolean
  customValidator?: SchemaVariable | SchemaVariable[]
}
```
