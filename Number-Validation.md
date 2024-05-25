## Interface
```typescript
interface NumberSchema {
    type: "number"
    required?: boolean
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