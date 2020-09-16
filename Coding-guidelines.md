# Naming convention

## General

### Avoid abbreviations
Avoid abbreviations because they can be subjectively interpreted and unnecessarily increase cognitive overhead. There are some exceptions such as block indices.

### Booleans
Booleans should start with either `is` or `has` and should make english sense.

## Styling
- Casing: kebab-case
- Use [BEM](https://medium.com/@andrew_barnes/bem-and-sass-a-perfect-match-5e48d9bc3894) syntax for custom CSS classes.
- Use [Bootstrap](https://getbootstrap.com/docs/4.4/layout/overview/) utility classes mainly for layout and spacing, (see the [Layout](https://getbootstrap.com/docs/4.4/layout/overview/) and [Utilities](https://getbootstrap.com/docs/4.4/utilities/spacing/) sections of the documentation).
- Do not create custom utility classes (see custom [Bootstrap variables](https://github.com/mindarc/astro/blob/master/src/scss/vendor/bootstrap.scss) and what can be overwritten from [Bootstrap defaults](https://github.com/twbs/bootstrap/blob/master/scss/_variables.scss) for other options).
- Use CSS instead of utility classes for reused components. But this doesn't mean you can't use both, consider what will always be the same (CSS) and what may change e.g. spacing around the element (utility classes).

## JavaScript
- Casing: camelCase

***

Thanks for reading!

![](https://t.gyazo.com/teams/mindarc/34e50d178f61f40581bb024581e28878.jpg)