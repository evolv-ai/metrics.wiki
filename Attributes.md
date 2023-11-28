Possible attributes for a metric include:

* when - is used to specify that the metric (or sub-metrics) have to meet the condition before they are to be applied
* tag - specifies what the metric will be reported as (event id for action `event` and audience attribute for action `bind`)
* source - specifies where to get the audience attribute or event critera
* key - specifies where to get the value in the source 
* action - is either `event` or `bind`  (`bind` is used if `action` is not specified)
* type - is used when action is `bind` to convert the type to
* apply - indicates that the current metric is abstract and its content should be passed to the metrics in the `apply` array
* value - Specifies an explicit value when using action `bind`
* storage - specifies that the value of a `bind` action should be cached for reference on downline pages
* map - specifies value options the value extracted needs further mapping
* default - specifies the value to bind to a metric when it is unable to find the value indicated by `key`
* poll - allows the system to wait for some period of time and coninue trying to extract a value
