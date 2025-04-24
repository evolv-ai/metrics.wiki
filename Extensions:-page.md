The page extension provides mechanism/source to construct parameterized macro events on the page/window. This is useful when the events do not apply to specific dom elements, but instead are relevant to entire page/window.


Macro    | Description
-- | -- | --
scroll:<option>:<speed>     | parameter is delemeter for the join 
mouseexit:<area>:<distance> | parameter is index for the array
idle:<duration>             | for getting the sum of numeric values embedded in the array elements. Does not take parameter


An example of using three of these events:
```
{
  "apply":[
    {
      "source": "extension",
      "key": "page",
      "action": "bind",
      "type": "boolean",
      "apply": [
          {
              "on": "scroll:speed:-80",
              "default": false,
              "value": true,
              "tag": "exit.mobile"
          },
          {
              "on": "mouseexit:top:100",
              "default": false,
              "value": true,
              "tag": "exit.desktop"
          },
          {
              "on": "idle:60000",
              "default": false,
              "value": true,
              "tag": "exit.all"
          }
      ]
    }
  ]
}
```