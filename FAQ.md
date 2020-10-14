# Frequently Ask Questions

  * [What browsers does TPW (TabPanelWidget) support?](#what-browsers-does-TPW-support)
  * [What classes do we need to use?](#what-classes-do-we-need-to-use)
  * [What is the difference between a Tab, a Header, a Heading, etc.?](#what-is-the-difference-between-a-tab-a-header-a-heading-etc)
  * [What markup does the script generate?](#what-markup-does-the-script-generate)
  * [How come the Headers appear broken in my widget?](#how-come-the-headers-appear-broken-in-my-widget)
  * [How come the Tabs appear broken in my widget?](#how-come-the-tabs-appear-broken-in-my-widget)
  * [How can I fix issues due to global styles?](#how-can-i-fix-issues-due-to-global-styles)
  * [How come the widget does not become an accordion?](#how-come-the-widget-does-not-become-an-accordion)
  * [How come the widget does not show as a TabPanel?](#how-come-the-widget-does-not-show-as-a-tabpanel)
  * [Can we style widgets differently on the same page?](#can-we-style-widgets-differently-on-the-same-page)
  * [How can I remove the focus ring from the panels?](#how-can-i-remove-the-focus-ring-from-the-panels)
  * [How to prevent reflow below the TabPanel?](#how-to-prevent-reflow-below-the-tabpanel)
  * [Why can't I customize the widget?](#why-cant-i-customize-the-widget)
  * [How come I cannot style the `dt`/`dd` in the widget?](#how-come-i-cannot-style-the-dtdd-in-the-widget)
  * [How come the Widget does not show on the page?](#how-come-the-widget-does-not-show-on-the-page)
  * [How can I style the widget when it is "inactive"?](#how-can-i-style-the-widget-when-it-is-inactive)
  * [How can I minimize a FOUC (Flash Of Unstyled Content)?](#how-can-i-minimize-a-fouc-flash-of-unstyled-content)
  * [How can I change the styling of the Tabs, Headers, etc.?](#how-can-i-change-the-styling-of-the-tabs-headers-etc)
  * [Can the widget interfere with my page's stacking contexts?](#can-the-widget-interfere-with-my-pages-stacking-contexts)
  * [How can I "mount" a specific widget on my page?](#how-can-i-mount-a-specific-widget-on-my-page)
  * [It's working! What should I do next?](#its-working-what-should-i-do-next)

## What browsers does TPW support?

This library relies on [ResizeObserver](https://developer.mozilla.org/en-US/docs/Web/API/ResizeObserver/ResizeObserver) and fallbacks on the [resize event](https://developer.mozilla.org/en-US/docs/Web/API/Window/resize_event). The latter is supported by all browsers while the former is supported by the following browsers:

| Browser         | Version |
| --------------: | :-------|
| Chrome          | 64+     |
| Edge            | 79+     |
| Firefox         | 69+     |
| Opera           | 69+     |
| Opera Mobile    | 69+     |
| Safari          | 69+     |
| iOS Safari      | 69+     |
| Android Browser | 69+     |

You may want to use this [polyfill](https://www.jsdelivr.com/package/npm/resize-observer-polyfill) if the resizing of your Widget does not depend on the width of the viewport and if you need to support older browsers than the ones listed above.

## What classes do we need to use?

### Classes and modifiers for the Widget:

* **`tpw-widget`** (REQUIRED):
  * this will style the widget as a TabPanel as long as there is enough room for the tabs to be displayed side-by-side
  * this will style the widget as an Accordion if there is *not* enough room for the tabs to be displayed side-by-side

* Optional classes:

  * For TabPanel:
    * `tpw-tabpanel`: this will *force* the Widget to display as a TabPanel *no matter what*
    * `tpw-fancy`: this will style all the tabs (unlike the default styling that only styles the active heading as a tab)
    * `tpw-pills`: this will display the tabs as pills ("à la Bootstrap")
    * `tpw-bar`: this will not style the "tabs" as tabs. Instead, it will display a border below the text/headings
    * `tpw-centered`: this will center the tabs above the panel
    * `tpw-rounded`: this will add a border-radius to the tabs and panel

  * For Accordion:
    * `tpw-accordion`: this will force the widget to display as an Accordion (regardless of its width)
    * `tpw-disconnected`: this will create space between the headers and style them with rounded corners
    * `tpw-icons-at-the-end`: this will display the icons (chevrons, +/-, etc.) on the opposite side of the headers's text
    * `tpw-chevrons-east-south`: this will overwrite the default orientation of the chevrons (South/North) to make them point East/South (West/South in RTL scripts)
    * `tpw-plus-minus`: this will replace the "chevron" icons with "+" and "-" signs
    * `tpw-animate`: this will "animate" the "chevron" icons between their state

  * For the headings
    * `tpw-selected`: this class, once applied to a heading (or a `dt`), will open the panel associated with that heading
      - in case `tpw-selected` is not present on any heading then no panel is open in Accordions and the 1st panel is open in TabPanels
      - TabPanels can only have one instance of `tpw-selected`, but Accordions do not have that restriction (more than one panel can be open at once)

**Note**: some of the above classes can be mixed, for example:
```html
<div class="tpw-widget tpw-pills tpw-rounded tpw-centered">
```

**All rules are scoped to the Widget, its Tabs, its Headers, and its Panels via classes generated via JavaScript. So *no JavaScript -> no styling* from our end**.

### Classes to target the Widget's components:

  * `tpw-hx`: **should only be used** to overwrite global styles affecting the headings in the Widget (to style tabs and headers, use the classes below)
  * `tpw-tab`: use to style the tabs (in TabPanels)
  * `tpw-header`: use to style the tabs (in Accordion)
  * `tpw-selected`: 
    * use to target "active" Tabs or Headers via "`.tpw-selected .tpw-tab {...}`"
    * use to target "active" Panel(s) via "`.tpw-selected + div > .tpw-panel {...}`"
  * `tpw-panel`: use to style the panels (in both TabPanels and Accordions)
  * `tpw-skip`: **should not** be styled
  * `tpw-shim`: **should not** styled
  * `tpw-shadow`: **should not** be styled

### Classes to target various "states" of the Widget:

  * `tpw-js`: use as a contextual selector to style widgets, their tabs, headers, and panels
  * `tpw-tabpanel`:  use as a contextual selector to only style the tabpanel widget, its tabs, and its panels
  * `tpw-accordion`: use as a contextual selector to only style the accordion widget, its headers, and its panels

**IMPORTANT**:<br>
Avoid using `tpw-widget` to style the widget and its elements since without script support other styles (styles related to tabs for example) would not apply.

## What is the difference between a Tab, a Header, a Heading, etc.?

The following is meant to help users better understand the documentation, submit issues, etc.:

  * DYNAMIC Widget: this is a Widget that is not explicitly set to be an Accordion or a TabPanel (`tpw-widget` without `tpw-accordion` or `tpw-tabpanel`)
  * STATIC Widget: this is a Widget that is explicitly set to be an Accordion (`tpw-widget tpw-accordion`) or a TabPanel (`tpw-widget tpw-tabpanel`)

  * TABPANEL: this refers to the tabpanel widget
  * ACCORDION: this refers to the accordion widget
  * TAB(S): this refers to the TabPanel's "headings", it is a `Hx` (a `div` in the case of a Widget based on a `dl`) that contains a span (`tpw-tab`) which is generated via JavaScript
  * HEADER(S): this refers to the Accordion's "headings", it is a `Hx` (a `div` in the case of Widget based on a `dl`) that contains a span (`tpw-header`) which is generated via JavaScript
  * SHIM: this refers to the first wrapper (`tpw-shim`), the one that wraps all the content between headings, it is generated via JavaScript
  * PANELS: this refers to the 2nd wrapper (`tpw-panel`) associated with the Tabs/Headers (same term for both TabPanel & Accordion), it is generated via JavaScript
  * SHADOW div: this refers to the first child of DYNAMIC Widgets (`tpw-shadow`), it is generated via JavaScript and used by `ResizeObserver`
  * SKIP-LINK: this refers to the link used as a keyboard shortcut. It shows when the user hits the [esc] key, it allows the user to exit the widget or reach its first Tab/Header

## What markup does the script generate?

This is the CONSTRUCT:

* In "DYNAMIC Widgets":

  * a div is plugged as the 1st-child of the widget, it contains "clones" of the tabs and it is used by the ResizeObserver API
  * an empty `div` is plugged (only in TabPanels) as the 2nd-child of the widget (`<div role="tablist" aria-owns...>...</div>`)
  * a span is plugged inside each heading (so keep in mind that we are styling those spans, *not* the headings)
  * `dl` (Definition Lists) lose all their semantic as DL, DT, and DTS are **replaced** with `div`, `span`s are inserted inside what would be `dt`s
  * content in between "Tabs/Headers" is wrapped inside 2 `div`s (those are *necessary* for the styling to work)
  * a SKIP-LINK (`tpw-skip`) is appended to the widget (it is the last element in the widget)

* In "STATIC Widgets":

  * same as above with the exception of the first bullet point

## How come the Headers appear broken in my widget?

Headers in Accordions are styled with `display:flex` so if you have text nodes and "tags" (i.e. `<code>`) as direct children of the "Headers" then things may appear very misaligned, whitespace may be missing, etc.

To easily fix this, you can simply wrap the content of your headers inside a `<span>`, a `<b>`, or else.

## How come the Tabs appear broken in my widget?

If your tabs look broken it is because there are some CSS rules in your document that are styling the headings in the widget.

The *TabPanelWidget* stylesheet tries to prevent such styling by increasing selector specificity and "resetting" common declarations (`font-size` and `margin` for example) but things will look broken if other styles target—-*and overwrite*-— the styles of the headings used as Tabs/Headers.

See below how you may fix such issues.

## How can I fix issues due to global styles?

An easy way to prevent your CSS rules from styling the Widget's headings is to rely on the `:not()` pseudo-class.<br>
You'd need to attach `:not(.tpw-hx)` to the selector in which those headings are the target.
For example, a selector like this for your headings:
```css
section h3 {margin: 1rem 0;}
```
Would become this:
```css
section h3:not(.tpw-hx) {margin: 1rem 0;}
```
The above will style your level 3 headings inside section without styling the `h3` used as the Widget's tabs/headers—-*even if the widget is inside a section*.

Please keep in mind that using `:not()` will bump the specificity of your selector/rule.

## How come the widget does not become an accordion?

The *TabPanelWidget* script relies on `[Resize Observer](https://caniuse.com/#feat=resizeobserver)` and fallbacks on the `[resize event](https://caniuse.com/#feat=mdn-api_window_resize_event)`. So in browsers that do not support `[Resize Observer](https://caniuse.com/#feat=resizeobserver)` it is the resizing of the viewport that triggers the script.

As suggested in the setup section above, you can—*if you don't mind the extra payload*—include this [polyfill](https://www.jsdelivr.com/package/npm/resize-observer-polyfill) along with **tabpanelwidget.min.js**.

## How come the widget does not show as a TabPanel?

The heuristic used to decide if the Widget should be displayed as a tabpanel rather than an accordion is based on the vertical offset of the tabs (their top and bottom offset). If all tabs share the same offset then we can style the widget as a TabPanel.

Because the headings are styled with `display:inline-block` their vertical alignment may be different if you've overwritten their styling with `vertical-align:middle` for example, in which case the Widget will default to an accordion.

If for any reason you need to change their vertical alignment and know that tabs will always have room regardless of viewport dimension, then you can force a TabPanel by adding the class `tpw-tabpanel` onto the Widget wrapper (`tpw-widget`).

## Can we style widgets differently on the same page?

Yes, each widget can be "skinned" individually via various classes (see the [1st question](#what-classes-do-we-need-to-use) for a complete list).

## How can I remove the focus ring from the panels?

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

## Why can't I customize the widget?

You may be trying to style the Tabs and/or Headers via rules that do not carry enough *specificity*.

To give a decent "skin" to the Widget "out-of-the-box", we tried to find a balance between un-styling elements that would inherit styles from a document's stylesheets and also make sure to use selectors that would carry enough "weight" (i.e. the specificity of many of our rules is greater than *0,1,1,0* ).

For minor customization, we suggest you to use the Sass file and edit its variables. For more serious changes, we suggest you to edit the rules or declarations directly in the tabpanelwidget.scss stylesheet rather than trying to overwrite styles by writing new rules.

## How come I cannot style the `dt`/`dd` in the widget?

`dl`, `dt`, and `dd` as main elements of a Widget are transformed into `div`s. The reason for this is due to HTML structure. TabPanels need a `tablist` and it would be malformed HTML to insert an empty `div` as first-child of the Definition List.

Nonetheless, you can style the Tabs, Headers, and Tabpanels using these classes:

  * `tpw-tab`
  * `tpw-header`
  * `tpw-panel`

## How come the Widget does not show on the page?

If the Widget appears to be styled with `visibility:hidden` it is certainly because your markup is *malformed* (i.e. if you have a `p` as direct child of a `dl`).

To prevent this from happening, you can run the markup of your widget through the [validator](https://validator.w3.org/#validate_by_input+with_options).

## How can I style the widget when it is "inactive"?

You can use the selector in the following example to style a Widget (or its children) when it is not displayed as a TabPanel nor an Accordion (when the script has not transformed them):
```css
.tpw-widget:not(.tpw-js) {margin: 0;}
```

## How can I minimize a FOUC (Flash Of Unstyled Content)?

Obviously, there is a lot of changes in the markup and styling once the script mounts the Widget(s), but it is possible to reduce the FOUC effect by doing the following:
```css
html:not(.no-js):not(.tpw-\!fouc) .tpw-widget {
  visibility: hidden;
}
```
The class `tpw-!fouc` is set by the script while the class `no-js` is used as a generic "hook" to style elements according to script support (if you do not use such class then do not include it in the selector).

Note that for the first widget on [tabpanelwidget.com](https://tabpanelwidget.com), we also rely on a `min-height` to minimize the reflow.

## How can I change the styling of the Tabs, Headers, etc.?

You can either edit the value of the variables in the Sass file (i.e. `$fontSize:1.5rem`) or write new rules. If you choose to do the latter, you can rely on these selectors:

  * `.tpw-hx` to target the headings (mostly to reset their styling)
  * `.tpw-tab` to target the Tabs in the TabPanels
  * `.tpw-header` to target the Headers in the Accordions

To style the *active* Tab or Header, use these selectors:

  * `.tpw-selected .tpw-tab`
  * `.tpw-selected .tpw-header`

To target an *active* Panel (or multiple open Panels in the case of an Accordion), you can use the following:

  * `.tpw-selected + div > .tpw-panel`

Note that overriding the styling of headings (`Hx`) will require more specificity than overriding the styling of Tabs/Headers via `.tpw-tab` and `.tpw-header`. This is because the styling of `.tpw-hx` is meant to overwrite styles that could "leak" onto the headings used in the Widget.

## Can the widget interfere with my page's stacking contexts?

The Widget is *positioned* and styled with `z-index:0` which means the Widget and its children will not show over any other positioned elements in your page that have an explicit `z-index` value greater than `0`.

## How can I "mount" a specific widget on my page?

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

There is a good chance that your Widget uses only a subset of the stylesheet (which includes many different styles for TabPanels and Accordions). So you should **trim** the stylesheet to keep only the styles the Widget is actually relying upon (to load a much smaller file).