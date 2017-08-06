This has to be completed

# Ordering

To ensure that all objects are correctly ordered across browsers, DD3 affects an ordering value to every watched object.
This value is unique and uses time information to ensure that appended items order will have a higher value than any previously appended object.

When an object is appended to a group, it receives an order property built as:
currentTime-sixDigitsNumber-browserId, for example `1502050178378_000000_49`

The currentTime, taken as `Date.now()`, ensure that the appended element will be always on the top of all other elements even if they are not in the current browsers. The six digits number allows to handle case when several elements from the same browser in the same group are created in the "same time" (same `Date.now()`). It is also sometimes used when reordering. Finally, the browserId allows to make a global ordering for objects that where created in the same time. It gives precedence to browsers with higher ids.


### To cover in further doc:
What happened to unwatched objects suddenly watched ?
How exactly are used the 3 properties mentionned earlier ?
How work functions like lower, raise, order, sort ?