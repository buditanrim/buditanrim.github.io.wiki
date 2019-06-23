In Jekyll, the layout under `_layout` related to markdown.
In some cases, you might need to call a certain data from the markdown (.md) to layout (.html)

```
// To call the `description` from the Front-Matter into html
{{ page.description }}

```