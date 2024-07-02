## Properties

* `type` which type of value this schema is. In this case it must be `"object"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `matchProperties` each property defined here matches properties in the target.

## Interface

```typescript
interface ObjectSchema {
    type: "object"
    required?: boolean | SchemaVariable
    use$?: boolean
    matchProperties?: {
       [key: string]: TypeSchema | TypeSchema[]
    }
}
```
