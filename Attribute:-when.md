The `when` attribute contains a regular expression as a string and the parent metric's value must pass the regular expression before the current metric or any of its decendants are applied.


### Example

#### In apply
```
{
    "source": "expression",
    "key": "window.location.pathname",
    "action": "event",
    "apply": [
        {
            "when": "^(/product)$",
            "tag": "page-load.product"
        },        
        {
            "when": "^(/purchase)$",
            "tag": "page-load.purchase"
        }
    ]
}
```

#### In map
```
{
    "source": "expression",
    "key": "document.referrer",
    "type": "string",
    "tag": "referrer.searchEngine",
    "map": [
        {"when": "google.com",     "value": "google"},
        {"when": "bing.com",       "value": "bing"},
        {"when": "search.yahoo",   "value": "yahoo"},
        {"when": "yandex.com",     "value": "yandex"},
        {"when": "duckduckgo.com", "value": "duckduckgo"}
    ]
}
```

#### For numeric
```

```

