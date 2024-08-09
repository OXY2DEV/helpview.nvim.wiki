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
    padding_left = " ",

    icon = "  ", hl = "@comment.error",

    padding_right = " "
}
```

Every note configuration table has the following options,

- padding_left, `string` or nil

  Text used as the left padding of the label.

- icon, `string` or nil

  Text used as the icon for the heading.

- hl, `string` or nil

  Highlight group for the `note`.

- padding_right, `string` or nil

  Text used as the right padding of the label.

