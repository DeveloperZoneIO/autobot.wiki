Welcome to the autobot wiki!

# Commands
## run
### inputs

A input definition *must* have the following fields:
- `key`: The key the input value will be associated with
- `prompt`: The message which will prompt the user to enter a value.

### outputs

A output definition *must* have the following fields:
- `path`: The path where autobot should write the `content` in.
- `content`: The content which should be written.

A output definition may have the following fields:
- `write`: The boolean or text value whether the associated output should be created or not.
   The value can be a boolean like `true`/`false` or a text value like `y`/`n`, `yes`/`no` or `true`,`false`.

