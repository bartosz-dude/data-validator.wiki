## Properties

* `type` which type of value this schema is. In this case it must be `"array"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `$` name for the [[schema variable|Dynamic-Schema#Schema-variables]] that will use target of this schema as a value.
* `match` matches schema at specific index of a target array.
* `matchOneOf` matches one of the arrays with schemas at specific indexes.
* `strict` forces that all elements of a target array matched at least one schema in `contains`. By default it's `true`.
* `contains` checks if the target array contains (by default) at least one element matching given schema. It always must be required, if not it's skipped. if it were `false` it would kinda pointless.
  * `amount` exact or a range number of how many this schema must match in the target array. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `number` or `number[]`. In ranges it can only be `number`. If set to zero it will ensure that it doesn't appear in the target array.
* `length` exact or a range number of the length of the target array. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `number` or `number[]`. In ranges it can only be `number`.

## Interface

```typescript
interface ArraySchema {
  type: "array"
  required?: boolean | SchemaVariable
  use$?: boolean
  $?: string
  match?: (TypeSchema | TypeSchema[])[]
  matchOneOf?: (TypeSchema | TypeSchema[])[][]
  strict?: boolean | SchemaVariable
  contains?: (TypeSchema & {
    required: true
    amount?:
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

## `match`
If given `match` like this
```typescript
[
  [
    {
      type: "string",
      required: true,
      match: "a"
    },
    {
      type: "string",
      required: true,
      match: "b"
    }
  ],
  {
      type: "number",
      required: true,
      match: 1
  }
]
```

These arrays would be valid

```typescript
["a", 1]

["b", 1]
```
## `matchOneOf`

If given `matchOneOf` like this
```typescript
[
  [
    {
      type: "string",
      required: true,
      match: "a"
    },
    {
      type: "string",
      required: true,
      match: "b"
    }
  ],
  {
      type: "number",
      required: true,
      match: 1
  }
]
```
