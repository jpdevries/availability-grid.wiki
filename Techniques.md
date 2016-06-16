## Accessibly Hiding text
Elements are visually, but not not semantically, hidden using an `.a11y-hidden` class. This technique comes from the `spec/tacular` Sass&nbsp;include:
```bash
bower install spectacular --save-dev
```

```scss
@import spec/tacular;

.a11y-hidden {
 @extend %accessibly-hidden;
}
```

Which results in:

```css
.a11y-hidden {
  position: absolute;
  height: 1px; width: 1px; 
  overflow: hidden;
  top:0;
  clip: rect(1px 1px 1px 1px); /* IE6, IE7 */
  clip: rect(1px, 1px, 1px, 1px);
}
```

![](http://j4p.us/0E2f2Q0p323N/Screen%20Shot%202016-06-15%20at%201.18.58%20PM.png)

## Custom Styled Native `<input type="checkbox">`

![](http://j4p.us/380t1E302A0l/Screen%20Shot%202016-06-16%20at%204.55.12%20AM.png)  

Similarly to the [Toggle Visibility section](https://robots.thoughtbot.com/you-don-t-need-javascript-for-that#toggle-visibility) of the [You Don't Need JavaScript for That post](https://robots.thoughtbot.com/you-don-t-need-javascript-for-that), native `<input type="checkbox">` are used but cleverly hidden. 

```scss
$topMost:99999;
input[type="checkbox"] {
  appearance:none;
  background:transparent;
  position:absolute;
  z-index:$topMost;
  top:0;
  left:0;
  right:0;
  bottom:0;
  opacity:0;
  cursor:pointer;
}
```

This makes the `<input type="checkbox">` elements invisible but still clickable checkboxes that encompass their parent. 

Each `<input type="checkbox">` has an important sibling. A `<div>` that immediately precedes them to be selected using the adjacent ` + ` selector.

```html
<input type="checkbox" ...>
<div></div>
```

We can make the div "checkbox" look however we want while being styled through a native `<input type="checkbox">`. This is nice because it allows for custom design control while preserving the inherent accessibility of native inputs. 

```scss
input[type="checkbox"]:focus + div {
  background:darken(#F9FAFA,8%);
  box-shadow: 0 0 5px rgba(81, 203, 238, 1);
  border: 1px solid rgba(81, 203, 238, 1);
}

input[type="checkbox"]:checked + div {
  background: #64D481;
  border-color: #404853;
}

input[type="checkbox"]:checked:focus + div {
  background: lighten(#64D481,9%);
  border-color:rgba(81, 203, 238, 1);
}
```