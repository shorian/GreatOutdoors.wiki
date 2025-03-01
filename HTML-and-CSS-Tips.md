- For general reference, the [MDN Web Docs](https://developer.mozilla.org/en-US/) are comprehensive and precise. The [CSS-Tricks Almanac](https://css-tricks.com/almanac/) is sometimes better at helping you figure out what you *want* to do and why.
  - When learning new concepts, the [MDN Tutorials](https://developer.mozilla.org/en-US/docs/Learn_web_development) are a great place to start. [The MDN guide to CSS grid](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Grids) is a good example.
  - I refer constantly to this [Flexbox guide from CSS-Tricks](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

## Increase the clickable area of interactive elements

A link (`<a>` tag) normally looks and behaves [like this:]() the clickable area is the link text, or any child element you may have inside the `<a>`.

However, there are a lot of situations where we want the whole parent element to be clickable, like in a typical nav: your list items are styled to look like buttons, so they should behave like buttons too. You've probably encountered websites with buttons that wouldn't do anything unless you clicked the *text* inside the button - that's annoying, especially on mobile devices!

This is easy to fix with CSS. [Here's a great guide covering a number of common scenarios.](https://ishadeed.com/article/clickable-area/)

For example, to fix this in a nav item:
```css
nav li > a {
  display: block;
  padding: 1rem;
  /* or whatever padding value you want */
}
```

- Apply padding to the `a` inside a `nav li`
  - Padding, not margin - padding adds space inside an element, making it bigger. Margin adds space around it.
  - Apply padding to the `a`, not the `li`, because the `a` defines the clickable area.
- `display: block;` helps us two ways here:
  - It lets us add padding - an `a` is normally inline, and inline elements are unaffected by padding and margin.
  - Without this rule, our `a` is only as wide as its content. A block element defaults to the width of its parent, which makes the full width of the button clickable.

See the linked article for more examples.