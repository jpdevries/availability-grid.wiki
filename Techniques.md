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