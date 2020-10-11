## How come the Headers appear broken in my widget?

Headers in Accordions are styled with `display:flex` so if you have text nodes and "tags" (i.e. `<code>`) as direct children of the "headers" then things may appear very misaligned, whitespace may be missing, etc.

To easily fix this, you can simply wrap the content of your headers inside a `<span>`.

## How come the Tabs appear broken in my widget?

If your tabs look broken it is because there are some CSS rules in your document that are styling the headings in the widget.

The **TabPanelWidget** stylesheet tries to prevent such styling by increasing selector specificity and "resetting" common declarations (font-size and margins for example) but things will look broken if other styles target—and overwrite— the styles of the headings used as Tabs/Headers.
See below how you may fix such issues.

## How can I fix issues due to global styles?

An easy way to prevent your CSS rules from styling the widget's headings is to rely on the `:not()` pseudo-class. You'd need to attach `:not(.tpw-hx)` to the selector in which those headings are the target.
For example, a selector like this for your headings:

```css
section h3 {margin: 1rem 0;}
```

Would become this:

```css
section h3:not(.tpw-hx) {margin: 1rem 0;}
```

The above will style your level 3 headings inside `section` without styling the `h3` used as the widget's tabs/headers—even if the widget is inside a `section`.

Please keep in mind that using `:not()` will bump the specificity of your selector/rule.

## How come the widget does not become an accordion?

The **tabpanelwidget** script relies on [Resize Observer](https://caniuse.com/#feat=resizeobserver) and fallbacks on the [resize event](https://caniuse.com/#feat=mdn-api_window_resize_event). So in browsers that do not support Resize Observer it is the resizing of the viewport that triggers the script.

As suggested in the setup section above, you can — if you don't mind the extra payload — include this [polyfill](https://www.jsdelivr.com/package/npm/resize-observer-polyfill) along with **tabpanelwidget.min.js**.