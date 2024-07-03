## Schema variables

Some types allow you to use their target values as part of the schema. To do so you set `$` property to a name that you will use to access it. It would look like `$: "someName"`. You can then use it as `"$someName"` in properties that allow `schemaVariable` type when you set `use$` to true, the schema variable type and the property type must match. 

* Schema variables cannot be used in the same schema that they are defined, it's because they are set after validation of a schema. 
* They can also be overwritten if a schema variable with the same name is declared later.
* Schema variables are global inside the schema i.e. even when the variable is declared in a child schema, it will still be available in the next schema after the parent of the child schema. Though these variables are only available is schemas after declaration of the variable.

Given schema like this

```typescript
{
  type: "object",
  required: true,
  strict: true,
  matchProperties: {
    pos: {
      type: "object",
      required: true,
      strict: true,
      matchProperties: {
        x: {
          type: "number",
          required: true,
          $: "xPos"
        },
        y: {
          type: "number",
          required: true,
          $: "yPos"
        }
      }
    },
    cell: {
      type: "object",
      required: true,
      matchProperties: {
        xPos: {
          type: "number",
          required: true,
          use$: true,
          match: "$xPos"
        },
        yPos: {
          type: "number",
          required: true,
          use$: true,
          match: "$yPos"
        }
      }
    }
  }
}
```

It would pass an object like

```typescript
{
  pos: {
    x: 1,
    y: 2
  },
  cell: {
    xPos: 1,
    yPos: 2
  }
}
```

Where `xPos` is the same as `x` and `yPos` is the same as `y` properties.

Also note that `$yPos` would not be accessible in the `x` schema, because it was declared after it. If you were to switch order of `pos` and `cell` that `cell` is validated first, then the `$xPos` and `yPos` wouldn't be available and `DynamicSchemaError` would have been thrown.

## Custom validator

If you need special validation you can declare a custom validator function and use it in a schema. You do it by declaring a `CustomValidator` under `customVariables` in the `validate()` options. Then you can use it the same way as schema variable as in `customValidator` property available in schemas.

`CustomValidator` has two arguments, first being the target of a schema where it's used, second is the `DynamicSchema` object which you can use do read and write dynamic schema variables. By default the target type is any, but you can set it the type where you will be using it, because `customValidator` property is called as last (but before setting schema variable).

When a target doesn't pass your custom validator, it must throw `CustomValidatorError`. It will then be converted to `TypeValidationError` with the extra information about the error.