# 🔖 Titles

```lua
{
    enable = true,

    parts = {
        "╭", "─", "╮",
        "│", " ", "",
        "╰", "─", "╯"
    },
    hl = "H1",

    title_hl = "Title",
    description_hl = "Comment"
}
```

## 🔩 Configuration options

- enable, `boolean` or nil

  Used for toggling the rendering of titles.

- parts, `table` or `string`

  Parts for creating the border for the title. When the value is a string it is used for the entire border.

- hl, `table` or `string` or nil

  Highlight group for `parts`. If the value is a string it is applied to the entire border.

  When the value is a `table` the value's index is used to find the part to color.

- title_hl, `string` or nil

  Highlight group for the title.

- description_hl, `string` or nil

  Highlight group for the description.

