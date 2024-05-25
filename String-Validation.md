## Errors

* `type` - `TypeValidationError`
* `required` - `RequiredError`
* `match` - `ValueError`
* `length` - `LengthError`

## Interface

```typescript
interface StringSchema {
    type: "string"
    required?: boolean | SchemaVariable
    use$?: boolean
    $?: string
    match?: RegExp | string | string[] | SchemaVariable
    length?:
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
