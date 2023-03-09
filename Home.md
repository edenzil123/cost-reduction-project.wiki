Welcome to the cost-reduction-project wiki!

##  make prometheus to scrape node labels > makes kube-state-metrics to collect node labels 

in the chart kube-prometheus-stack there is a sub chart named : kube-prometheus-stack/charts/kube-state-metrics, 
if you look at the values.yaml file of kube-state-metrics you will see the  metricLabelsAllowlist argument. 
with him you can set the container to scrape pod, node and namespaces labels. by default it takes none.

so for best practice add this block to the main values.yaml:

```yaml
kube-state-metrics:
  metricLabelsAllowlist: 
     - nodes=[*]
```

you can also define specific labels to scrape and not all with * like i did.

