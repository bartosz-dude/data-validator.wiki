## Properties

* `type` which type of value this schema is. In this case it must be `"array"`.
* `required` same as `?` in typescript interface. When not `true` target can be `undefined`.
* `use$` must be `true` to use [[schema variables|Dynamic-Schema#Schema-variables]] in this schema, otherwise `DynamicSchemaError` will be thrown.
* `$` name for the [[schema variable|Dynamic-Schema#Schema-variables]] that will use target of this schema as a value.
* `match` matches schema at specific index of a target array.
* `matchOneOf` matches one of the arrays with schemas at specific indexes.
* `strict` forces that all elements of a target array matched at least one schema in `contains`. By default it's `true`.
* `contains` checks if the target array contains (by default) at least one element matching given schema. It always must be required, if not it's skipped. if it were `false` it would kinda pointless.
  * `amount` exact or a range number of how many this schema must match in the target array. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `number` or `number[]`. In ranges it can only be `number`.
* `length` exact or a range number of the length of the target array. [[Schema variable|Dynamic-Schema#Schema-variables]] can be a `number` or `number[]`. In ranges it can only be `number`.
* `customValidator` calls a function defined in the `validate()` options under `customVariables`. [[Schema variable|Dynamic-Schema#Schema-variables]] must be a [[CustomValidator|Dynamic-Schema#Custom-validator]].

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
  contains?: Contains | Contains[]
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
  customValidator?: SchemaVariable | SchemaVariable[]
}

type Contains = TypeSchema & {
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
}
```

## `match`

Allows you to create [[schema union|Basic-Usage#schema-unions]] for a given index of an array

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

Only these arrays would be valid

```typescript
["a", 1]

["b", 1]
```

## `matchOneOf`

This is basically a [[schema union|Basic-Usage#schema-unions]] of `match` property. Doing this in separate properties makes it easier to code.

If given `matchOneOf` like this

```typescript
[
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
  ],
  [
    {
        type: "number",
        required: true,
        match: 2
    },
    {
        type: "number",
        required: true,
        match: 3
    }
  ]
]
```

Only these arrays would be valid

```typescript
["a", 1]

["b", 1]

[2, 3]
```
## Tricks
* Setting schema in `contains` with `amount` set to 0 will enforce for it to not exist in an array.
* Setting `length` to the same length of the `match` will make a tuple validator.
* You can use `AnySchema` in the `match` or `matchOneOf` as a filler to reach the index you need for your schema.