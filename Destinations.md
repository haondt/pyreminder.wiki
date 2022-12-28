## Console
```yaml
checks:
  - console_destination:
      source:
        type: reminder
      destinations:
        - type: console
          template: "Hello Console!"
      period: 30s
```

Console will simply print the rendered template to the console.


## Discord
```yaml
checks:
  - discord_destination:
      source:
        type: reminder
      destinations:
        - type: discord
          webhookURL: ${PYREMINDER_DISCORD_WEBHOOK_URL}
          template: "Hello Discord!"
      period: 30s
```