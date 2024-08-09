# 🚀 Modelines

```lua
modelines = {
    enable = true,

    options = {
        nospell = {
            type = "boolean",

            key = "spell",
            value = "false"
        }
    },
    type_hl = {
        string = "@string"
    }
}
```

## 🔩 Configuration options

- enable, `boolean` or nil

  Used for disabling the rendering of modelines.

- options, `table` or nil

  A list of options containing configuration for various parts in the modeline.

- type_hl, `tableA` or nil

  A table containing various type names & their highlight groups.

## 🧭 Options configuration

```lua
bt = {
    type = "string",

    key = "buftype",
    value = nil
}
```

Used to configure how various options are shown.

- key, `string`

  The option name to show.

- value, `any`

  The value to show. If nil the original value is used.

