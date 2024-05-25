## Interface

```typescript
interface BigintSchema {
    type: "bigint"
    required?: boolean | SchemaVariable
    use$?: boolean
    $?: string
    match?:
       | bigint
       | (bigint | SchemaVariable)[]
       | SchemaVariable
       | {
         min?: bigint | SchemaVariable
         max?: bigint | SchemaVariable
         }
       | {
         min?: bigint | SchemaVariable
         max?: bigint | SchemaVariable
         }[]
}
```
