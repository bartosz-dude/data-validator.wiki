## About

Schema variables allow you to use values from the validation target as a part of the validation schema

## Usage

Any data type that has `$` property can be used as a schema variable. Setting string on `$` creates a new variable which can be used in any property that accepts `SchemaVariable`.

Variable must be declared before being used. It can't be used in the same data type schema as it's declared, because it is being assigned after the validation.

Schema variables can be overwritten.

Variable defined with `$: "example"` is accessible via `prop: "$example"`.

To be able to use schema variable as the value you need to to set `use$` to `true`. Otherwise it will throw a `SchemaError`.

## Errors

* `SchemaError` - when `use$` is `false`, but there is a property which uses a schema variable. Also when using mixed number and range values in a single array as a value
* `ReferenceError` - using a schema variable before assignment
* `VariableValueError` - using wrong value type of a schema variable as a value

## Example

Basic usage of schema variables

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

<br/>

This will ensure that a cell can't have position outside of defined rows and columns

```typescript
validate({
   rows: 6,
   columns: 6,
   cells: [
      {
         title: "example",
         row: 5,
         column: 5
      }
   ]
   }, {
   type: "object",
   matchProperties: {
      rows: {
         type: "number",
         required: true,
         $: "rows"
      },
         columns: {
         type: "number",
         required: true,
         $: "columns"
      },
      cells: {
         type: "array",
         required: true,
         contains: [{
            required: true,
            amount: "all",
            type: "object",
            matchProperties: {
               title: {
                  type: "string",
                  required: true
               },
               row: {
                  type: "number",
                  required: true,
                  match: {
                     min: 0,
                     max: "$rows"
                  },
                  use$: true
               },
               column: {
                  type: "number",
                  required: true,
                  match: {
                     min: 0,
                     max: "$columns"
                  },
                  use$: true
               }
            }
         }]
      }
   }
})
```
