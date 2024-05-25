## About

Schema variables allow you to use values from the validation target as a part of the validation schema

## Usage

Any data type that has `$` property can be used as a schema variable. Setting string on `$` creates a new variable which can be used in any property that accepts `SchemaVariable`.

Variable must be declared before being used. It can't be used in the same data type schema as it's declared, because it is being assigned after the validation.

Variable defined with `$: "example"` is accessible via `prop: "$example"`.

To be able to use schema variable as the value you need to to set `use$` to `true`. Otherwise it will throw a `SchemaError`.

## Example

```typescript
validate({
    requireExample: true,
    example: 1
}, {
    type: "object",
    matchProperties: {
       requireExample: {
          type: "boolean",
          $: "requireExample"
       },
       example: {
          type: "number",
          match: 1,
          require: "$requireExample",
          use$: true
     }
    }
})
```
