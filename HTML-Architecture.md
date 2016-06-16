```html
<table id="availability-grid" class="availability-grid">
  <thead>
    <tr>
      <th data-dow="sun" data-index="0">Sun<span class="a11y-hidden">day</span></th>
      <th data-dow="mon" data-index="1">Mon<span class="a11y-hidden">day</span></th>
      <th data-dow="tue" data-index="2">Tues<span class="a11y-hidden">day</span></th>
      <th data-dow="wed" data-index="3">Wed<span class="a11y-hidden">nesday</span></th>
      <th data-dow="thur" data-index="4">Thur<span class="a11y-hidden">sday</span></th>
      <th data-dow="fri" data-index="5">Fri<span class="a11y-hidden">day</span></th>
      <th data-dow="sat" data-index="6">Sat<span class="a11y-hidden">urday</span></th>
    </tr>
  </thead>
  <tbody>
    <tr data-time="0">
      <td data-dow="6" data-index="0">
        <label for="avail-sun-12am" id="avail-sun-12am-label"><span class="a11y-hidden" data-checked-time="You are available Sundays at &lt;time&gt;12am&lt;/time&gt;." data-unchecked-time="Are you available Sundays at &lt;time&gt;12am&lt;/time&gt;?">Are you available Sundays at <time>12am</time>?</span>
        </label>
          <input type="checkbox" name="avail-sun-12am" id="avail-sun-12am" aria-describedby="avail-sun-12am-label howto">
          <div></div>
       </td>
       <td data-dow="0" data-index="1">
         <label for="avail-mon-12am" id="avail-mon-12am-label"><span class="a11y-hidden" data-checked-time="You are available Mondays at &lt;time&gt;12am&lt;/time&gt;." data-unchecked-time="Are you available Mondays at &lt;time&gt;12am&lt;/time&gt;?">Are you available Mondays at <time>12 am</time>?</span>
         </label>
          <input type="checkbox" name="avail-mon-12am" id="avail-mon-12am" aria-describedby="avail-mon-12am-label howto">
          <div></div>
       </td>
       <!-- continue days of week as <td>... -->
     </tr>
    <!-- continue time increments (hours) of day as <tr>... -->
  </tbody>
</table>
```

### Checkbox
```html
<input
  type="checkbox"
  name="avail-sun-12am"
  id="avail-sun-12am"
  aria-describedby="avail-sun-12am-label howto"
>  

```

Each input has the following&nbsp;attributes:

 - type
 - name
 - id
 -aria-describedby

All inputs are `type="checkbox"`. `name` and `id` are used for `<form>` and `<label>` associations. `name` and `id` values should be unique to the `<input>` but may be the same value ex:`name="avail-sun-12am" id="avail-sun-12am"`. Use `aria-describedby` to allow the input to be described by multiple elements. This is helpful to use in conjunction with the accessibly hidden text&nbsp;technique.

### `<label>`
```html
<label for="avail-mon-12am" id="avail-mon-12am-label">
  <span class="a11y-hidden"
    data-checked-time="You are available Mondays at &lt;time&gt;12am&lt;/time&gt;."
    data-unchecked-time="Are you available Mondays at &lt;time&gt;12am&lt;/time&gt;?">
  Are you available Mondays at <time>12 am</time>?
  </span>
</label>
```
Each Checkbox has a corresponding label element which describes it. Each `<label>` element has the following&nbsp;attributes:

- for
- id

`for` is used to associated the label with a Checkbox input. `id` is used to associate the `<label>` with the `aria-describedby` or `aria-labeledby` attributes of other elements.

The `innerHTML` of each label is wrapped in `span.a11y-hidden`. This technique is used to hide text visually but not semantically. The hidden text should ask the user if they are available at the given time on the given day ex:`<span class="a11y-hidden">Are you available Sundays at <time>12am</time>?</span>`. Each `span.a11y-hidden` should also have the following&nbsp;attributes:

 - data-checked-time
 - data-unchecked-time

 `data-checked-time` is the text to read when the input is&nbsp;checked. `data-unchecked-time` is the text to read when the input is not&nbsp;checked.

### `<td>`
```html
<td data-dow="0" data-index="1">
  <label for="avail-mon-12am" id="avail-mon-12am-label"><span class="a11y-hidden" data-checked-time="You are available Mondays at &lt;time&gt;12am&lt;/time&gt;." data-unchecked-time="Are you available Mondays at &lt;time&gt;12am&lt;/time&gt;?">Are you available Mondays at <time>12 am</time>?</span>
  </label>
   <input type="checkbox" name="avail-mon-12am" id="avail-mon-12am" aria-describedby="avail-mon-12am-label howto">
   <div></div>
</td>
```
Each group of `<label>` and `<input>` are wrapped in a `<td>`. Each `<td>` has the following&nbsp;attributes:

- data-dow
- data-index

`data-dow` is the "day of the week" as represented 0-6 where 0 is Monday. `data-index` is the numeric index of the `<td>` within its parent `<tr>`. If displaying Sunday as the first day of the week then Sunday with be&nbsp;`data-index="0"`.

_Note: `data-dow` may be depreciated._

### `<tr>`
Each `<td>` is wrapped in a `<tr>` that represents an increment of time, such as hours, for the given days of the week. Each `<tr>` has the following&nbsp;attribute:

 - `data-time`

 `data-time` is the index of the `<tr>` within the `<tbody>`. For example, with 1 hour increments the row for 1pm would be&nbsp;`data-index="13"`.