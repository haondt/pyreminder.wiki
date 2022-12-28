Templates allow you to format the output of a source before it is sent to a destination. Enrichments allow you to add data sources for your templates. 


### Defining templates

A template can be specified in the description of a destination:

```yaml
checks:
  - console:
      source:
        type: reminder
      destinations:
        - type: console
          template: "Hello, World!"
      period: 30s
```

Templates can also be specified separately, to easily allow reuse of the same template in multiple destinations
```yaml
checks:
  - console:
      source:
        type: reminder
      destinations:
        - type: console
          template: my-template
      period: 30s

templates:
  my-template: |
    Hello, World!
```
