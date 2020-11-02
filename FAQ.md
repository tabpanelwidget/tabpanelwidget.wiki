# Frequently Ask Questions

  * [What browsers does TPW (TabPanelWidget) support?](#what-browsers-does-TPW-support)
  * [How come the Headers appear broken in my Widget?](#how-come-the-headers-appear-broken-in-my-widget)
  * [How come the Tabs appear broken in my Widget?](#how-come-the-tabs-appear-broken-in-my-widget)
  * [How can I fix issues due to global styles?](#how-can-i-fix-issues-due-to-global-styles)
  * [How come the Widget does not become an Accordion?](#how-come-the-widget-does-not-become-an-accordion)
  * [How come the Widget does not show as a TabPanel?](#how-come-the-widget-does-not-show-as-a-tabpanel)
  * [Can we style Widgets differently on the same page?](#can-we-style-widgets-differently-on-the-same-page)
  * [How can I remove the focus ring from the Panels?](#how-can-i-remove-the-focus-ring-from-the-panels)
  * [How to prevent reflow below the TabPanel?](#how-to-prevent-reflow-below-the-tabpanel)
  * [Why can't I customize the Widget?](#why-cant-i-customize-the-widget)
  * [How come I cannot style the `dt`/`dd` in the Widget?](#how-come-i-cannot-style-the-dtdd-in-the-widget)
  * [How come the Widget does not show on the page?](#how-come-the-widget-does-not-show-on-the-page)
  * [How can I style the Widget when it is "inactive"?](#how-can-i-style-the-widget-when-it-is-inactive)
  * [How can I minimize a FOUC (Flash Of Unstyled Content)?](#how-can-i-minimize-a-fouc-flash-of-unstyled-content)
  * [How can I change the styling of the Tabs, Headers, etc.?](#how-can-i-change-the-styling-of-the-tabs-headers-etc)
  * [Can the Widget interfere with my page's stacking contexts?](#can-the-widget-interfere-with-my-pages-stacking-contexts)
  * [How can I "mount" a specific Widget on my page?](#how-can-i-mount-a-specific-widget-on-my-page)
  * [It's working! What should I do next?](#its-working-what-should-i-do-next)

## What browsers does TPW support?

This library relies on [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/ResizeObserver) but we have a polyfill for browsers that don't support it—as the table below shows.

<table><caption>Browser Support</caption><tbody><tr><td></td><th colspan="4">Sans Polyfill</th><th colspan="4">With Polyfill</th></tr><tr><td></td><th scope="col">Win</th><th scope="col">OSX</th><th scope="col">Android</th><th scope="col">iOS</th><th scope="col">Win</th><th scope="col">OSX</th><th scope="col">Android</th><th scope="col">iOS</th></tr><tr><th scope="row">Chrome</th><td>64</td><td>64</td><td>85</td><td>86</td><td>31</td><td>31</td><td>68</td><td>47</td></tr><tr><th scope="row">Edge</th><td>80</td><td>80</td><td></td><td></td><td>80</td><td>80</td><td></td><td></td></tr><tr><th scope="row">Firefox</th><td>69</td><td>69</td><td>79</td><td></td><td>42</td><td>42</td><td>65</td><td>7.2</td></tr><tr><th scope="row">Internet Explorer</th><td>x</td><td></td><td></td><td></td><td>10</td><td></td><td></td><td></td></tr><tr><th scope="row">Opera</th><td>52</td><td>52</td><td></td><td></td><td>17</td><td>17</td><td></td><td></td></tr><tr><th scope="row">Safari</th><td>x</td><td>13.1</td><td></td><td>13.1</td><td>6.2</td><td>6.2</td><td></td><td>7</td></tr><tr><th scope="row">Samsung</th><td></td><td></td><td>9.2</td><td></td><td></td><td></td><td>4.5</td><td></td></tr><tr><th scope="row">UC Browser</th><td></td><td></td><td>x</td><td></td><td></td><td></td><td>12.1</td><td>10.4</td></tr><tr><th scope="row">Yandex</th><td class="ns">x</td><td>x</td><td></td><td></td><td>14.12</td><td>14.12</td><td></td><td></td></tr></tbody></table>

Note that the polyfill works in Safari `5.1` but in that browser the resizing of the Widget is only triggered via `window.resize`.

## How come the Headers appear broken in my Widget?

Headers in Accordions are styled with `display:flex` so if you have text nodes and "tags" (i.e. `<code>`) as direct children of the "Headers" then things may appear very misaligned, whitespace may be missing, etc.

To easily fix this, you can simply wrap the content of your Headers inside a `<span>`, a `<b>`, or else.

## How come the Tabs appear broken in my Widget?

If your Tabs look broken it is because there are some CSS rules in your document that are styling the Headings in the Widget.

The *TabPanelWidget* stylesheet tries to prevent such styling by increasing selector specificity and "resetting" common styles (`font-size` and `margin` for example) but things will look broken if other styles target—-*and overwrite*-— the styles of the Headings used as Tabs/Headers.

See below how you may fix such issues.

## How can I fix issues due to global styles?

An easy way to prevent your CSS rules from styling the Widget's Headings is to rely on the `:not()` pseudo-class.<br>
You'd need to attach `:not(.tpw-hx)` to the selector in which those Headings are the target.
For example, a selector like this for your Headings:
```css
section h3 {margin: 1rem 0;}
```
Would become this:
```css
section h3:not(.tpw-hx) {margin: 1rem 0;}
```
The above will style your level 3 Headings inside `section` without styling the `h3` used as the Widget's Tabs/Headers—-*even if the Widget is inside a `section`*.

Please keep in mind that using `:not()` will bump the specificity of your selector/rule.

## How come the Widget does not become an Accordion?

The *TabPanelWidget* script relies on [`Resize Observer`](https://caniuse.com/#feat=resizeobserver) and fallbacks on the [`resize event`](https://caniuse.com/#feat=mdn-api_window_resize_event). So in browsers that do not support [`Resize Observer`](https://caniuse.com/#feat=resizeobserver) it is the resizing of the viewport that triggers the script.

As suggested in the setup section above, you can—*if you don't mind the extra payload*—include this [polyfill](https://www.jsdelivr.com/package/npm/resize-observer-polyfill) along with **tabpanelwidget.min.js**.

## How come the Widget does not show as a TabPanel?

The heuristic used to decide if the Widget should be displayed as a TabPanel rather than an Accordion is based on the vertical offset of the Tabs (their top and bottom offset). If all Tabs share the same offset *then* we can style the Widget as a TabPanel.

Because the Headings are styled with `display:inline-block` their vertical alignment may be different if you've overwritten their styling with `vertical-align:middle` for example, in which case the Widget will default to an Accordion.

If for any reason you need to change their vertical alignment and know that Tabs will always have room regardless of viewport dimension, then you can *force* a TabPanel by adding the class `tpw-tabpanel` onto the Widget wrapper (`tpw-widget`).

## Can we style Widgets differently on the same page?

Yes, each Widget can be "skinned" individually via various classes (check the [Wiki home page](https://github.com/tabpanelwidget/tabpanelwidget/wiki#tpw-classes) for a complete list).

## How can I remove the focus ring from the Panels?

This styling is meant to help keyboard users navigate through the Widget. If you need to remove that style you can do one of the following:
```css
:focus .tpw-panel {
  box-shadow: none !important;
  outline: none !important;
}
```
```css
:focus:not(:focus-visible),
:focus:not(:focus-visible) .tpw-panel {
  box-shadow: none !important;
  outline: none !important;
}
```
The former will remove the focus ring *for all users*, the latter will only remove the focus ring for mouse users (as long as the browser supports `:focus-visible`).

## How to prevent reflow below the TabPanel?

Depending on the content of the Panels in the Widget you can—*to some extent*—minimize the reflow (below the Widget) by styling the Widget with a `min-height`; like we do with the TabPanel in the [Demo section](https://tabpanelwidget.com/#demos) of tabpanelwidget.com.

## Why can't I customize the Widget?

You may be trying to style the Tabs and/or Headers via rules that do not carry enough *specificity*.

To give a decent "skin" to the Widget "out-of-the-box", we tried to find a balance between un-styling elements that would inherit styles from a document's stylesheets and also make sure to use selectors that would carry enough "weight" (i.e. the specificity of many of our rules is greater than *0,1,1,0* ).

For minor customization, we suggest you to use the SCSS file and edit its variables. For more serious changes, we suggest you to edit the rules or declarations directly in the tabpanelwidget.scss stylesheet rather than trying to overwrite styles by writing new rules.

## How come I cannot style the `dt`/`dd` in the Widget?

`dl`, `dt`, and `dd` as main elements of a Widget are transformed into `div`s. The reason for this is due to HTML structure. TabPanels need a `tablist` and it would be malformed HTML to insert an empty `div` as first-child of the Definition List.

Nonetheless, you can style the Tabs, Headers, and Tabpanels using these classes:

  * `tpw-tab`
  * `tpw-header`
  * `tpw-panel`

## How come the Widget does not show on the page?

If the Widget appears to be styled with `visibility:hidden` it is certainly because your markup is *malformed* (i.e. if you have a `p` as direct child of a `dl`).

To prevent this from happening, you can run the markup of your Widget through the [validator](https://validator.w3.org/#validate_by_input+with_options).

## How can I style the Widget when it is "inactive"?

You can use the selector in the following example to style a Widget (or its children) when it is not displayed as a TabPanel nor an Accordion (when the script has not transformed them):
```css
.tpw-widget:not(.tpw-js) {margin: 0;}
```

## How can I minimize a FOUC (Flash Of Unstyled Content)?

Obviously, there is a lot of changes in the markup and the styling once the script mounts the Widget(s), but it is possible to reduce the FOUC effect--*in modern browsers*--by including the following rule in your stylesheet:
```css
html:not(.no-js):not(.tpw-\!fouc) .tpw-widget {
  visibility: hidden;
}
```
The class `tpw-!fouc` is set by the script while the class `no-js` is used as a generic "hook" to style elements according to script support (if you use a different class to achieve this then use it in the selector above in-lieu of `no-js`).

Note that for the first Widget on [tabpanelwidget.com](https://tabpanelwidget.com), we also rely on a `min-height` to minimize the reflow.

## How can I change the styling of the Tabs, Headers, etc.?

You can either edit the value of the variables in the SCSS file (i.e. `$fontSize:1.5rem`) or write new rules. If you choose to do the latter, you can rely on these selectors:

  * `.tpw-hx` to target the Headings (mostly to reset their styling)
  * `.tpw-tab` to target the Tabs in the TabPanels
  * `.tpw-header` to target the Headers in the Accordions

To style the *active* Tab or Header, use these selectors:

  * `.tpw-selected .tpw-tab`
  * `.tpw-selected .tpw-header`

To target an *active* Panel (or multiple open Panels in the case of an Accordion), you can use the following:

  * `.tpw-selected + div > .tpw-panel`

Note that overriding the styling of Headings (`Hx`) will require more specificity than overriding the styling of Tabs/Headers via `.tpw-tab` and `.tpw-header`. This is because the styling of `.tpw-hx` is meant to overwrite global styles that could "leak" onto the Headings used in the Widget.

## Can the Widget interfere with my page's stacking contexts?

The Widget is *positioned* and styled with `z-index:0` which means the Widget and its children will not show over any other positioned elements in your page that have an explicit `z-index` value greater than `0`.

## How can I "mount" a specific Widget on my page?

To target a specific Widget, you can do the following:

```javascript
<script>
    // TabPanelWidget
    const uninstall = tpw.install(document.querySelector('#ThisWidgetOnly'));
    // ... later, if needed
    uninstall();
</script>
```

## It's working! What should I do next?

There is a good chance that your Widget(s) use(s) only a subset of the stylesheet (which includes many different styles for TabPanels and Accordions). So you should **trim** the stylesheet to keep only the styles the Widget is actually relying upon (to load a much smaller file).