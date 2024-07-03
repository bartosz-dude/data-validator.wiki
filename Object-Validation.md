
## Properties

* `type` which type of value this schema is. In this case it must be `"object"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `strict` when `true` target object can only have properties defined in `matchProperties`. By default it's true.
* `matchProperties` each property defined here matches properties in the target.
* `customValidator` calls a function defined in the `validate()` options under `customVariables`. [[Schema variable|Dynamic-Schema#Schema-variables]] must be a [[CustomValidator|Dynamic-Schema#Custom-validator]].

## Interface

```typescript
interface ObjectSchema {
    type: "object"
    required?: boolean | SchemaVariable
    use$?: boolean
    strict?: boolean | SchemaVariable
    matchProperties?: {
       [key: string]: TypeSchema | TypeSchema[]
    }
  customValidator?: SchemaVariable | SchemaVariable[]
}
```
