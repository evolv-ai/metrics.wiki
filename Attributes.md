# Attributes
Attributes are used to define the metrics. A metric can be abstract or concrete. The main requirements for concrete metrics, are objects that contain tag, source and key.


## Possible attributes for a metric include:

* [source](https://github.com/evolv-ai/metrics/wiki/Attribute:-source) - specifies where to get the audience attribute or event critera
* [key](https://github.com/evolv-ai/metrics/wiki/Attribute:-key) - specifies where to get the value in the source 
* [tag](https://github.com/evolv-ai/metrics/wiki/Attribute:-tag) - specifies what the metric will be reported as (event id for action `event` and audience attribute for action `bind`)
* [when](https://github.com/evolv-ai/metrics/wiki/Attribute:-when) - is used to specify that the metric (or sub-metrics) have to meet the condition before they are to be applied
* [action](https://github.com/evolv-ai/metrics/wiki/Atribute:-action) - is either `event` or `bind` (`bind` is used if `action` is not specified)
* [on](https://github.com/evolv-ai/metrics/wiki/Attribute:-on) - Specifies that the metric should wait on an async event (typically used for DOM events).
* [apply](https://github.com/evolv-ai/metrics/wiki/Attribute:-apply) - indicates that the current metric is abstract and its content should be passed to the metrics in the `apply` array
* [map](https://github.com/evolv-ai/metrics/wiki/Attribute:-map) - specifies value options the value extracted needs further mapping
* [type](https://github.com/evolv-ai/metrics/wiki/Attribute:-type) - is used when action is `bind` to convert the type to
* [extract](https://github.com/evolv-ai/metrics/wiki/Attribute:-extract) - is used for extracting values from more complex sources like dom content and callback parameters.
* [value](https://github.com/evolv-ai/metrics/wiki/Attribute:-value) - Specifies an explicit value when using action `bind`
* [storage](https://github.com/evolv-ai/metrics/wiki/Attribute:-storage) - specifies that the value of a `bind` action should be cached for reference on downline pages
* [default](https://github.com/evolv-ai/metrics/wiki/Attribute:-default) - specifies the value to bind to a metric when it is unable to find the value indicated by `key`
* [poll](https://github.com/evolv-ai/metrics/wiki/Attribute:-poll) - allows the system to wait for some period of time and coninue trying to extract a value
* [macro](https://github.com/evolv-ai/metrics/wiki/Attribute:-macro) - 

## Other non metrics attributes include:
* [defmacros](defmacros) - 
* [_\<name\>](Integration-vs-Environment-Configurations) - 
