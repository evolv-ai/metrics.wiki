
Page load events

```
{
  "source": "expression",
  "key": "window.location.pathname",
  "action": "event",
  "apply": [
    {
       "when": "/product",
       "tag": "pageload.product"
    },
    {
       "when": "/cart",
       "tag": "pageload.cart"
    }
  ]
}
```


