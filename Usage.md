## Notify Service
Call notify service when needed. e.g. in your automations or scripts

```yaml
service: notify.line_bot
data:
  message: >-
    {"type": "text","text": "Hello, world"}
```

## Note
`message` must be a valid LINE Message Object.