Sources will check a value and trigger the rest of the workflow if the value has changed. If a source is added as an enrichment to a check, it will just make its variables available to the template renderer. See [enrichments and templates](./Enrichments-and-Templates) for more info.



## Datetime

```

- `datetime__date_short`: date in the format 2000/04/20
- `datetime__date_long`: date in the format April 4, 2000
- `datetime__date_full`: date in the format Tuesday, April 4, 2000
- `datetime__time_short`: time in the format 4:00 PM
- `datetime__time_long`: time in the format 4:00:00 PM
- `datetime__time_posix`: time in the format of a posix timestamp
- 'datetime__formatted': if `datetime` source is provided a value for `format`, it will render the datetime according to that format.



### Github
- `github__tag

