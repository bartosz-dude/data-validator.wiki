This is basically `instanceof`

## Properties

* `type` which type of value this schema is. In this case it must be `"instance"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `instanceOf` any class that can be instantiated

## Interface

```typescript
interface InstanceSchema {
    type: "instance"
    required?: boolean | SchemaVariable
    use$?: boolean
    instanceOf: any
}
```
