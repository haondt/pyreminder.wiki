Sources will check a value and trigger the rest of the workflow if the value has changed. If a source is added as an enrichment to a check, it will just make its variables available to the template renderer. See [enrichments and templates](./Enrichments-and-Templates) for more info.


## Reminder
```yaml
checks:
  - reminder:
      source:
        type: reminder
      destinations:
        - type: console
          template: "Good morning!"
      period: 1d
```
- config: none
- fires: always
- variables: none

## Datetime

```yaml
checks:
  - reminder:
      source:
        type: reminder
      enrichments:
        - type: datetime
          tz: America/Edmonton
          format: d M y
      destinations:
        - type: console
          template: datetime
      period: 30s
```
- config:
  - `tz`: optional, timezone
  - `format`: optional, format for `datetime__formatted` variable
- fires: never (best used as an enrichment)
- variables:
  - `datetime__date_short`: date in the format 2000/04/20
  - `datetime__date_long`: date in the format April 4, 2000
  - `datetime__date_full`: date in the format Tuesday, April 4, 2000
  - `datetime__time_short`: time in the format 4:00 PM
  - `datetime__time_long`: time in the format 4:00:00 PM
  - `datetime__time_posix`: time in the format of a posix timestamp
  - `datetime__formatted`: datetime rendered in format specified by `format`



### Github
- `github__tag

