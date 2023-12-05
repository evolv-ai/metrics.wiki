If a value is not immediately available when the integration is processed, a poll can be specified to periodically reevaluate the attribute until it is detected, or poll duration expires. 

An example of a poll to check on an expression `window.delayedObject.value` every 50ms for 2 seconds would be:
```
{
  "source": "expression",
  "key": "window.delayedObject.value",
  "action": "bind",
  "tag": "captured.value",
  "poll": {
    "duration": 2000,
    "interval": 50
  }
}

```
