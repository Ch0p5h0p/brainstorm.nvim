# Brainstorm.nvim

A stormy theme for the best terminal editor around

![Brainstorm color theme demo](demo.png)

## Installation
Only tested on Lazy since that's what I use.
```lua
{
    "Ch0p5h0p/brainstorm.nvim",
    dependencies = {
        "rktjmp/lush.nvim",
    },
}
```

In your `init.lua`, add this:
```lua
vim.g.brainstorm_flavor = "thunderstorm" -- or whatever flavor you want
vim.cmd.colorscheme "brainstorm"
```

## Included flavors
- Thunderstorm (`thunderstorm`): Deep, nearly black blue-charcoal with vivid syntax colors.
- Shower (`shower`): Softer blue-gray with brighter, aquatic undertones.
- Overcast (`overcast`): Neutral, muted gray with subtle natural hues.
