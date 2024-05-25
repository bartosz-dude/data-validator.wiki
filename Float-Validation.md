## Interface

```typescript
interface FloatSchema {
    type: "float"
    required?: boolean | SchemaVariable
    use$?: boolean
    $?: string
    fractionRequired?: boolean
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
