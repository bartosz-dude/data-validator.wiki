## Properties

* `type` which type of value this schema is. In this case it must be `"any"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`, but when `true` it can be any type except `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.

## Interface

```typescript
interface AnySchema {
    type: "any"
    required?: boolean | SchemaVariable
    use$?: boolean
}
```
