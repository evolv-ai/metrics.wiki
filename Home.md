Welcome to the metrics wiki!

This integration will allow you to specify both events and to bind values to audience attributes within Evolv. To specify whether a metric is for and even or audience attribute, use the [Attribute: action](https://github.com/evolv-ai/metrics/wiki/Atribute:-action)

Main concepts
The main concepts for structuring metrics, in the config json, are inheritance and conditions (using [Attribute: when](https://github.com/evolv-ai/metrics/wiki/Attribute:-when))

Inheritance
Inheritance is the idea of passing down common information (defined as attributes) to decendants of the current metric. The decendants can override the inerited attributes (and this is needed if you want to use Conditions). The mechanism of a metric passing inherited values is through the use of the apply attribute. When apply is present, the current metric is classified as an Abstract Metric.
[Inheritance](Inheritance)

Conditions
If a metric and all of its decendents should only be applied when a condition is met, you can use the when attribute. If the value is a string, it will be treated as a regex that will need to match the parent metric before the current metric and it's decendents are applied. If the value is an object, it must contain an operator and a value that will be used to validate that the parent metric satisfies before the current metric and its scendents are applied. The options for operator current are for numeric and can be one of "<", ">", "<=", or ">=".
[Conditions](Conditions)


The following are helpful links in understanding the details of metric configurations:
- [Attributes](Attributes)
- [Sources](https://github.com/evolv-ai/metrics/wiki/Attribute:-source)

- [Cookbook Examples](Cookbook-Examples)
  - [Macro Integrations](Macro-Examples)
  - [Segment Integration](Segment-Examples)

- [Integration vs Environment Configuration](Integration-vs-Environment-Configurations)




