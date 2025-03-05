# Templating Guide

Norgolith uses the [Tera](https://keats.github.io/tera/) templating engine to generate HTML from your Norg content. This guide will walk you through creating, customizing, and extending templates for your Norgolith site.

## Template Basics

Templates in Norgolith are written in HTML with Tera's templating syntax. They are stored in the `templates/` directory of your site or theme.

### Default Templates
- **`base.html`**: The base template that other templates extend.
- **`index.html`**: The homepage template.

### Example: Basic Template
```html
<!-- templates/post.html -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{{ metadata.title }}</title>
</head>
<body>
    <h1>{{ metadata.title }}</h1>
    <div class="content">{{ content }}</div>
</body>
</html>
```

## Template Variables
Norgolith provides several variables for use in your templates:
- `metadata`: Frontmatter data from the Norg file (includes an additional `permalink` field).
- `config`: Global site configuration from `norgolith.toml`
- `content`: The rendered HTML content.
- `posts`: All the posts metadata as an array.

> [!IMPORTANT]
> 
> 1. Right now `posts` will retrieve all of the content files from `posts/` directory in `content/`, including draft posts. You will have to filter it on your own in the templates by checking for the `draft` metadata field.
>
> 2. Additionally to the regular metadata from the posts, `posts` will also contain a `raw` metadata field, containing the HTML code for the post. This is useful if you are creating a recent posts section and you want to display part of the post content additional to the post description. See the picture below for an example.

![demo recent posts with post description](https://github.com/user-attachments/assets/a7b2fe09-bdc5-4a14-94e6-416484a3d7ab)

### Example
```html
<!-- templates/post.html -->
<h1>{{ metadata.title }}</h1>
<div class="content">{{ content }}</div>
```

## Template Inheritance
Use template inheritance to avoid duplicating code. For example:
```html
<!-- templates/base.html -->
<html>
  <head>
    <title>{{ site.title }}</title>
  </head>
  <body>
    {% block content %}{% endblock %}
  </body>
</html>

<!-- templates/post.html -->
{% extends "base.html" %}

{% block content %}
  <h1>{{ metadata.title }}</h1>
  <div class="content">{{ content }}</div>
{% endblock %}
```

## Filters and Functions
Tera comes with some built-in global [filters](https://keats.github.io/tera/docs/#built-in-filters) and [functions](https://keats.github.io/tera/docs/#built-in-functions) which you can use directly in your templates. Additionally, Norgolith also exposes custom Tera functions for use in templates:
- `now()`: Returns the current datetime.
```html
<!-- Usage examples -->
{{ now() }}       {# Basic version #}
{{ now(format="%Y-%m-%d") }}  {# Custom format version #}
```

## Advanced Templating Techniques
### Loops and Conditionals
Tera supports loops and conditionals for dynamic content.

#### Example: Looping Over Categories
```html
<ul>
    {% for category in metadata.categories %}
        <li>{{ category }}</li>
    {% endfor %}
</ul>
```

#### Example: Conditional Rendering
```html
{% if metadata.draft %}
    <div class="draft-notice">This post is a draft.</div>
{% endif %}
```

### Including Partial Templates
You can include other templates within a template.

#### Example: Including a Header
```html
{% include "header.html" %}
```

## Practical Examples
### Example 1: Blog Post Template
```html
<!-- templates/post.html -->
{% extends "base.html" %}

{% block content %}
    <article>
        <h1>{{ metadata.title }}</h1>
        <p class="meta">By {{ metadata.authors | join(sep=", ") }} on {{ metadata.created | date(format="%Y-%m-%d") }}</p>
        <div class="content">{{ content }}</div>
        <ul class="categories">
            {% for category in metadata.categories %}
                <li>{{ category }}</li>
            {% endfor %}
        </ul>
    </article>
{% endblock %}
```

### Example 2: Homepage Template
```html
<!-- templates/index.html -->
{% extends "base.html" %}

{% block content %}
    <section class="posts">
        {% for post in posts %}
            <article>
                <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
                <p class="meta">By {{ post.authors | join(sep=", ") }} on {{ post.created | date(format="%Y-%m-%d") }}</p>
                <span class="description">{{ post.description }}</span>
            </article>
        {% endfor %}
    </section>
{% endblock %}
```

## Troubleshooting Template Issues
### Common Issues and Fixes
#### Template Not Rendering
- Ensure the template file is in the correct directory (`templates/`).
- Check for syntax errors in your Tera templates.

#### Missing Variables
- Verify that the variable exists in the context (e.g., `metadata.title`).
- Check for typos in variable names.

#### Inheritance Errors
- Ensure the base template exists and is correctly referenced.
- Verify that `{% block %}` tags are correctly placed.

## Best Practices
### Organizing Templates
- Keep templates modular and reusable.
- Use template inheritance to avoid duplicating code.
- Organize partial templates into subdirectories (e.g. `templates/partials/`).