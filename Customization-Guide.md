## Book.json
You may create a file named `book.json` in your mod's `assets/[mod name]/coleus` folder.

The following options may be set:
- `default_theme`: the identifier of a theme to set as the default theme for your book. The themes that come with Coleus are under the `coleus` namespace. The list of themes is available [here](https://github.com/Master-Bw3/Coleus/blob/main/src/main/resources/assets/coleus/base16theme/base16.json).
- `css`: a list of identifiers pointing to css files to be included in each page.

### Example
```json
{
  "default_theme": "coleus:atelierforest"
  "css": ["mymod:coleus/mymod.css"],
}
```

## Custom Templates
By default, Coleus will expand your templates to an image of the rendered owo-ui component. If you would instead like to expand the template to custom html, you may register a template expander to the `HtmlTemplateRegistry`.