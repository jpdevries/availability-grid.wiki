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

![](http://j4p.us/0E2f2Q0p323N/Screen%20Shot%202016-06-15%20at%201.18.58%20PM.png)