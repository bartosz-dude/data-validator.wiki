## Interface
```typescript
interface NumberSchema {
    type: "string"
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