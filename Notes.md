# 📒 Notes

```lua
notes = {
    default = {
        padding_right = " ",
        icon = "   ", hl = "@comment.note"
    },

    warning = {
        padding_right = " ",
        icon = "   ", hl = "@comment.warning"
    },

    deprecated = {
        padding_right = " ",
        icon = "  ", hl = "@comment.error"
    }
}
```

## 🔩 Configuration options

- default, `table`

  Default configuration for notes.

- (text), `table`

  The `note text` and the configuration table for it.

>[!Note]
> This is not case-sensitive.

## 📒 Note configuration

```lua
deprecated = {
    hl = "DiagnosticError",

    conceal_before = 0,
    conceal_after = 0,

    corner_left = nil,
    corner_left_hl = nil,

    padding_left = " ",
    padding_left_hl = nil,

    icon = "  ", hl = "@comment.error",

    padding_right = " ",
    padding_right_hl = nil,

    corner_right = nil,
    corner_right_hl = nil
}
```

Every note configuration table has the following options,

- conceal_before, `number` or nil

  Number of columns to conceal before the text. Used for hiding syntax(e.g. `{}`)

- conceal_after, `number` or nil

  Like `conceal_before` but works after the text.

- corner_left, `string` or nil

  Text used as the left corner of the label.

- corner_left_hl, `string` or nil

  Highlight group for `corner_left`.

- padding_left, `string` or nil

  Text used as the left padding of the label.

- padding_left_hl, `string` or nil

  Highlight group for `padding_left`.

- icon, `string` or nil

  Text used as the icon for the heading.

- icon_hl, `string` or nil

  Highlight group for `icon`.

- padding_right, `string` or nil

  Text used as the right padding of the label.

- padding_right_hl, `string` or nil

  Highlight group for `padding_right`.

- corner_right, `string` or nil

  Text used as the right corner of the label.

- corner_right_hl, `string` or nil

  Highlight group for `corner_right`.

