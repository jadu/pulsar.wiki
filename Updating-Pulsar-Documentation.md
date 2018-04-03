# Initial installation

Pulsar has a `gh-pages` grunt task to assist with publishing, and will then need Jekyll and the required gems installing from the docs directory, so...

```
cd ~/path/to/pulsar/
npm install
cd docs/
bundle install
```

# Run local Jekyll server
```
cd docs
bundle exec jekyll serve --config _config.yml,_config-local.yml
```

This will start serving the docs at [http://127.0.0.1:4000/](http://127.0.0.1:4000/), any edits you make to the files should automatically be available to the browser after a refresh.

Adding new categories will require the server to be restarted, documentation for that to follow.

# Pushing changes to GitHub pages

Because of the way we swap local config files, this works better if you just stop the local server before running this command, and starting it again afterwards.

```
bundle exec jekyll build && grunt gh-pages
```

This will ask you for your GitHub credentials, you will need write access to the Pulsar repository to be able to publish to the `gh-pages` branch. 

Once this is done you can restart your local server.

# Adding pages to existing collections

A collection is a group of pages within a common theme, like 'components', 'form helpers' and 'styleguides', categories are organised into specific directories in the `docs/` directory.

```
.
├── pulsar/
|   └── docs/
|       └── _components/
|       └── _form-helpers/
|       └── _layout/
|       └── _patterns/
|       └── _styleguides/
```

These are 'registered' with Jekyll from the `~/path/to/pulsar/docs/_config.yml` file, to add a new collection you just need to add the actual directory and its entry in the config file, choosing a suitable permalink name.

```
# Collections
collections:
  form-helpers:
    output: true
    permalink: /form-helpers/:path/
  components:
    output: true
    permalink: /components/:path/
  patterns:
    output: true
    permalink: /patterns/:path/
  styleguides:
    output: true
    permalink: /styleguides/:path/
  layout:
    output: true
    permalink: /layout/:path/
```

# Jekyll FrontMatter

All markdown pages need to use a frontmatter block at the start, this defines the page title, collection and the layout to use (of which there is only one for now).

For example, for the Buttons page in the Components collection, you would use the following file location:

```
~/path/to/pulsar/docs/_components/buttons.md
```

With the following frontmatter at the start of the file

```
---
layout: page
title: Buttons
category: Components
---

Rest of markdown goes here...
```

# Adding twig code examples

Because Jekyll uses Liquid, it will choke when trying to parse Twig tags in a markup example, to get around this, wrap Twig examples with the `raw` tag.

```
    {% raw %}
    ```twig
    {{ my_twig_example }}
    ```
    {% endraw %}
```

# Syntax highlighting code examples

Regular code examples can be highlighted using markdown's triple-backtick method, adding the language immediately after the opening backticks.

```
   ```html
   <html></html>
    ```
```

# Adding switchable code examples

We use a tweaked Jekyll gem to allow us to include a given code example in multiple languages (e.g.: twig & html). To add an example, create files in the following directories.

*Important:* Do not include a file extension in the files you create, if you need to create an example for modals for example, your files would simply be called `modal`

Syntax highlighting is done automatically.

```
.
├── path/to/pulsar/
|   └── docs/
|       └── assets/
|           └── code_examples/
|               └── form_helpers/
|               └── html_helpers/
|                   └── html/
|                       └── your-file
|                   └── twig/
|                       └── your-file
```

Then in your markdown file, include the code example plugin and point to your example:

```
{% code_example html_helpers/your-file %}
```