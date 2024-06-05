# Welcome to the metrics wiki!

The Metrics integration will allow you to define how events are fired and how values are assigned to audience attributes within Evolv. To select whether a metric is intended as an event or audience attribute, use the [Attribute: action](https://github.com/evolv-ai/metrics/wiki/Atribute:-action)

## Metric configuration Structure
The configuration json supports the creation of metrics through a hierarchical structure that serves multiple purposes. Each level in this hierarchy may either represent a value/availability of data or a mechanism to support inheritance. 

The minimal requirements for any metric are to specify how and where a value 

### Hierarchical Structure Evaluation
The main mechanism for structuring metrics is through the [apply](https://github.com/evolv-ai/metrics/wiki/Attribute:-apply) attribute. Each object inside the apply array represent children of the current metric. 

### [Hierarchical Evaluation]


### [Inheritance](Inheritance)
Inheritance is the idea of passing down common information (defined as attributes) to descendants of the current metric. The descendants can override the inherited attributes (and this is needed if you want to use Conditions). The mechanism of a metric passing inherited values is through the use of the apply attribute. When apply is present, the current metric is classified as an Abstract Metric.

### [Conditions](https://github.com/evolv-ai/metrics/wiki/Attribute:-when)
If a metric and all of its descendants should only be applied when a condition is met, you can use the [`when`](https://github.com/evolv-ai/metrics/wiki/Attribute:-when) attribute.


## Helpful links on metric configurations
- [Attributes](Attributes)
- [Sources](https://github.com/evolv-ai/metrics/wiki/Attribute:-source)
- [Cookbook Examples](Cookbook-Examples)
- [Macros](Macros)
- [Integration vs Environment Configuration](Integration-vs-Environment-Configurations)
- [Diagnosing](Diagnosing)
- [Setting up Evolv event](Setup-event)
- [Setting up Evolv audience](Setup-audience)




