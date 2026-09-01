# Set Robot Custom Settings

## `axRobot.sendPyCommand('setCustomSettings', settingsData)`

### Parameters

| Name | Data Type | Description |
| ------ | --------------------------------- | -------- |
| `settingsData` | [SettingsData](../../8.%20Data%20Definitions/Define-SettingsData.md) | robot settingsData |

### response `Promise.<boolean>`

Set Result

* `true` - success
* `fales` - failed

### example

```typescript

const success = await axRobot.sendPyCommand('setCustomSettings', settingsData)
if (success) {
  // settings success
  ...
} else {
  // settings failed
  ...
}
```

