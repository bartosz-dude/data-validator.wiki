## Interface

```typescript
interface ObjectSchema {
    type: "object"
    required?: boolean | SchemaVariable
    use$?: boolean
    matchProperties?: {
       [key: string]: TypeSchema | TypeSchema[]
    }
}
```
