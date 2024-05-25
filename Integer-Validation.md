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
}
```
