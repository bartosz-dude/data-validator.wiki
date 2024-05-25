## Interface

```typescript
interface ObjectSchema {
    type: "boolean"
    required?: boolean | SchemaVariable
    use$?: boolean
    matchProperties?: {
       [key: string]: TypeSchema | TypeSchema[]
    }
}
```
