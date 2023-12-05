The `expression` source value allows for expressions to be specified in the `key` attribute to access data (dataLayer or other) that is bound to global `window` object.

## Simple
It can be used for simple expressions to extract window.location.pathname 
```
  "expression": "source",
  "key": "window.location.pathname"
```

## Array
Expressions can also include array processing/traversals. The operations for array processing are:
 - :join - parameter is delimeter for the join 
 - :at - arameter is index for the array
 - :sum - for getting the sum of numeric values embedded in the array elements. Does not take parameter



Here is an example for pulling the `event` attribute from each element in the dataLayer array. It will then join the event values into a string joined by the delimiter specified (default is :join(|)). If there is an element that does not contain an event value it will not included.

```
  "expression": "source",
  "key": "window.dataLayer:join.event"
```

Here is an example for pulling the `cartItem.amount` from each element in the dataLayer array. It will then sum the numeric values. It will ignore any element that does not contain `cartItem.amount`.

```
  "expression": "source",
  "key": "window.dataLayer:sum.cartItem.amount"
```


