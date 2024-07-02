## Basic validation

To validate a value you call `validate()` where first value is the target you want to validate, second is the validation schema and third are optional settings. When the target satisfies the schema, `validate()` will return true and when it doesn't it will throw an error (or false, depending on settings).

## Error handling

`validate()` throws three types of errors `TypeValidationError`, `SchemaError` and `DynamicSchemaError`. Each of them contains a `cause` property which contains extra details showing where and the error happened. You would catch them more or less like this

```typescript
try {
  validate(/*your target and schema*/)

} catch (error) {
  if (error instanceof TypeValidationError) {
    /*your error handling*/
  }

  throw error
}
```

Alternatively if you don't need an explanation why validation failed you can disable error throwing. `validate()` in such case will return `false` instead of throwing an error.
```typescript
if (validate(/*your target and schema*/, { throwErrors: false })) {
  /*do something when target is valid*/
}
```

## Schema unions

Many properties in schema allow unions, similar to [typescript unions](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types). Schema unions are made with arrays in place of singular values. `validate()` allows a schema union instead of single schema as well.

```typescript
validate(
  "sample string",
  {
    type: "string",
    required: true,
    match: ["sample string", "example string", "some other string"]
  }
)
```

## Dynamic schema

You can some some types of values from the target as part of the schema. You create a schema variable by defining a name for the value in `$: <name>` property. Then you can use it in other properties with `$<name>`. To be able to use them you need to set `use$` to `true`.

When schema variable type is mismatched from expected schema type `DynamicSchemaError` will be thrown.

You can also use [[custom validators|Dynamic Schema#Custom validators]].

Read more detailed usage in the [[Dynamic Schema]] page.

## Examples

This will return true

```typescript
validate(
  "sample text",
  {
    type: "string",
    required: true,
    match: "sample text"
  }
)
```

This will throw an error
```typescript
validate(
  "sample text 2",
  {
    type: "string",
    required: true,
    match: "sample text"
  }
)
```

