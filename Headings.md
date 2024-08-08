# 🔖 Headings

```lua
headings = {
    enable = true,

    heading_1 = {},
    heading_2 = {},
    heading_3 = {}
}
```

## 🔩 Configuration options

- enable, `boolean` or nil

  Used for disabling the rendering of headings.

- heading_1, `table` or nil

  Configuration table for H1s.

- heading_2, `table` or nil

  Configuration table for H2s.

- heading_3, `table` or nil

  Configuration table for H3s.

## ⭐ Heading configuration

Each of the heading level have the following configuration table.

```lua
heading_1 = {
    style = "simple",

    parts = nil,
    hl = "TabLineSel"
}
```

- style, `string`

  Name of the style to use. Currently available styles are,
  - simple
  - decorated
  - border

## ✨ Styles

Helpview comes with a few styles that can change how headings look.

### 🎨 Style: simple

```lua
heading_1 = {
    style = "simple",
    hl = "TabLineSel"
}
```

It has the following options,

- hl, `string` or nil

  Highlight group to add to the heading.

### 🎨 Style: decorated

```lua
heading_1 = {
    style = "simple",

    parts = {
        "╭", "─", "╮",
        "│", " ", "",
        "╰", "─", "╯"
    },

    hl = "h1",
}
```

It has the following options,

- parts, `table` or `string`

  Parts to create the border around the heading. You can see the above example to see where each parts go.

- hl, `table` or `string` or nil

  Highlight group for the borders. When the value is a table it's structure is the same as `parts`.

### 🎨 Style: border

```lua
heading_3 = {
    style = "border",

    parts = {
        "╾", "─", "╼"
    },

    hl = {
        "h3", "h3", "h3",
    },
}
```

Like `decorated` but only adds a bottom border. It has the following options,

- parts, `table` or `string`

  Parts to create the border around the heading. You can see the above example to see where each parts go.

- hl, `table` or `string` or nil

  Highlight group for the borders. When the value is a table it's structure is the same as `parts`.


