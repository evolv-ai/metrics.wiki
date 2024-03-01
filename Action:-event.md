When an action is specified as an `event`, an Evolv event will be created using [`tag`](https://github.com/evolv-ai/metrics/wiki/Attribute:-tag) value as the event id.

## Examples

### Creating an event when any button is clicked
```
{
  "source": "dom",
  "key": "button",
  "action": "event",
  "on": "click",
  "tag": "button.clicked"
}
```