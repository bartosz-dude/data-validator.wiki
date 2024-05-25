# Number validation

## Interface
```typescript
interface NumberSchema {
    type: "string"
    required?: boolean
    use$?: boolean
    $?: string
    match?: RegExp | string | string[] | SchemaVariable
    length?:
        | number
        | SchemaVariable
        | (number | SchemaVariable)[]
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