## Interface

```typescript
interface ArraySchema {
    type: "boolean"
    required?: boolean | SchemaVariable
    use$?: boolean
    $?: string
    match?: (TypeSchema | TypeSchema[])[]
    matchOneOf?: (TypeSchema | TypeSchema[])[][]
    contains?: (TypeSchema & {
       required: true
       amount?:
          | "all"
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
    })[]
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
