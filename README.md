# Midnight Slate

Deep navy background with cool slate text and bright teal, sky and amber accents. A dark VS Code colour theme, made for [rich-struct](https://github.com/wiertmir/rich-struct), where it is one of the built-in themes.

Markdown gets its own colours while editing: each heading level, bold, italic, inline code, links, list bullets and quotes.
With the themed-markdown-notebook-render extension the same colours show in notebook Markdown cells.

JSON, YAML and XML have muted punctuation, so keys, values and tags stand out. JSON and YAML keys are coloured by depth, in five blues that repeat from the sixth level on. Jinja templates (`{{ }}`, `{% %}`, `{# #}`) are highlighted in italic greens inside YAML, HTML, XML, JSON and Python strings, with no extra extension. f-strings are left alone, since `{{` there is an escaped brace. Only single-line tags are recognised.

![Markdown in a notebook with Midnight Slate: headings, inline styles, lists and quotes](images/markdown.png)

![Code blocks, a table and rules with Midnight Slate](images/code-and-tables.png)

## Install

```sh
npm run package                          # builds midnight-slate-theme-0.1.12.vsix
code --install-extension midnight-slate-theme-0.1.12.vsix
```

Then pick **Midnight Slate** with *Preferences: Color Theme*.
