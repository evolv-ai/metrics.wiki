The `apply` attribute is the mechanism to specify all descendant metrics that will inherit the current Abstract metric's attributes. 

It also allows those metrics to include a [`when`](https://github.com/evolv-ai/metrics/wiki/Attribute:-when) clause similar to [`map`](https://github.com/evolv-ai/metrics/wiki/Attribute:-map). However, the `when` clauses are not necessary (as they are for `map`) and `apply` can contain many levels of nested bind and event metrics.

### Examples

- [Inheritance](https://github.com/evolv-ai/metrics/wiki/Inheritance)
- [Funnel Pogression](https://github.com/evolv-ai/metrics/wiki/Example:-Progression)
- [Google UTM Campaigns](https://github.com/evolv-ai/metrics/wiki/Example:-UTM)
- [Complex Metrics](https://github.com/evolv-ai/metrics/wiki/Example:-Complex-Metrics)
