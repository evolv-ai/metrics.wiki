The `extract` attribute provides a way of extracting values from the metric. This currently supports extracting values from dom elements and parameters from async events. 

Current attributes include:
 - `attribute` - for a dom element attribute to extract
 - `parse` - for a regexp that will be used to cull the attribute for the desired conversion
 - `expression` - for an expression to be used when evaluating an event's parameters

