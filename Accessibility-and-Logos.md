# Accessibility and Logos

LUX logos are made accessible by using the `title`, `title#id` and `aria-labeledBy` appropriately:

```html
<svg xmlns="http://www.w3.org/2000/svg"
  :width="width"
  :height="height"
  viewBox="0 0 263 71.84"
  aria-labelledby="logo-university"
  role="presentation"
>
  <title
    id="logo-university"
    lang="en"
  >Princeton University Logo</title>
 ... SVG path info goes here
```