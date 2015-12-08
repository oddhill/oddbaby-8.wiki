# Breakpoints
In Drupal 8 we now have a `*.breakpoints.yml` file. Which is used by modules.
What if we want to use these breakpoints in our js or css? Because it would be nice to have all our breakpoints in one place.

## In SCSS
Just before our scss compiles into css we generate a file named `_breakpoints.scss` and is located in `scss/utils/`.
`_breakpoints.scss` contains sass variables which holds media queries. The vars is generated from the `breakpoints.yml` file.

So, this:
```yml
oddbaby.small:
  label: breakpoint-small
  mediaQuery: 'all and (max-width: 500px)'
  weight: 0
  multipliers:
    - 1x
```
becomes this:
```scss
$breakpoint-small: all and (max-width: 500px);
```

## In JavaScript
The breakpoints is available in the `drupalSettings` global variable.     
Access the media query value like this:
```javascript
console.log(drupalSettings.THEME_NAME.breakpoints['breakpoint-small']);
```