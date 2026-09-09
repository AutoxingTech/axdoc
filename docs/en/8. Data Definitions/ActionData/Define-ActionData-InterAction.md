# ActionData - InterAction

Waiting for interactive action parameters

## Attributes

| Name | Data Type | Description |
| ----------- | -------- | ---------------------------------- |
| `pauseTime` | number   | Pause time, unit: seconds<br/>0 indicates no waiting |

## Example

```typescript
{
  "type": ActionType.InterAction,
  "data": {
    "pauseTime": 20 // -1: Waiting for interaction, always waiting for <br/> 0:leaving immediately <br/>  If no parameters are passed, it defaults to using the locomotive configuration   <br/>  If parameters are passed, it enters a countdown."
  }
}
```

