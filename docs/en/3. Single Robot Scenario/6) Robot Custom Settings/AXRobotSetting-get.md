# Get robot custom settings

## `getRobotCustomSettings(robotId, {}, {onRobotSettingsStateChanged})`

Get robot custom settings

### response

| Name | Data Type | Description |
| ------ | --------------------------------- | -------- |
| `settingsData` | [SettingsData](../../8.%20Data%20Definitions/Define-SettingsData.md) | robot settingsData |

### example

```typescript
axRobot.getRobotCustomSettings(robotId, {}, {
        onRobotSettingsStateChanged:function(obj) {
          // obj：robot custom settings
          console.log('robotSettingsData', obj)
        }
      }
```

