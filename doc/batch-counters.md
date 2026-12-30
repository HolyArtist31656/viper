# Batch counters

In games where robots score many pieces at once, tapping a counter once for each piece is too slow. Add
`data-batch` to a season's counter input to get a button for each amount, and one to take it back:

```html
<input type=text class=num name=tele_fuel_score value=0 max=500 data-batch=1,5,10>
```

This shows `+1 +5 +10` and `-1 -5 -10` beside the input. The count stays between the input's `min` (0 unless
set) and `max`. Each tap calls the season's `window.onInputChanged` functions with the amount that was
added, so a timeline or an undo button works as it does for other counters.

An existing image or button counter can also add a fixed amount with `data-value`:

```html
<button class=count data-input=tele_fuel_score data-value=5>+5</button>
```
