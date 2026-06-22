## Book.json
Your web book can be configured with a file named `book.json` in your mod's `assets/[mod name]/coleus` folder.

The following options are available:
- `css`: A list of identifiers pointing to css files to be included in each page.
- `themes`: A list of identifier -> location pairs pointing to theme .json files.
- `default_theme`: The identifier of a theme to set as the default theme for your book. The themes that come with Coleus are under the `coleus` namespace. The list of themes is available [here](https://github.com/Master-Bw3/Coleus/blob/main/src/main/resources/assets/coleus/base16theme/base16.json).
- `spoiler_advancements`: A list of advancement identifiers. Any entry with an advancement requirement in this list will have its entry blurred.

### Example
```json
{
  "css": [
    "lavender-flower:coleus/lavender-flower.css"
  ],
  "themes": [
    {
      "id": "lavender-flower:gruvbox",
      "location": "lavender-flower:coleus/gruvbox.json"
    }
  ],
  "default_theme": "lavender-flower:gruvbox",
  "spoiler_advancements": [
    "minecraft:adventure/adventuring_time"
  ]
}
```

## Custom Templates
By default, Coleus will expand your templates to an image of the rendered owo-ui component. If you would instead like to expand the template to custom html, register a template expander to the `HtmlTemplateRegistry`.