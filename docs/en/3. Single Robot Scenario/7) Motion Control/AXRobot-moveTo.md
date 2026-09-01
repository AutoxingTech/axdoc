# Fixed-Point Motion

## `moveTo(pose) -> {void}`

The robot moves to the specified position

### Parameters

| Name | Data Type | Description |
| ------ | --------------------- | ---- |
| `pose` | [Pose](../../8.%20Data%20Definitions/Define-Pose.md) | pose |

### Return Value

none

### Example

```javascript
...
axRobot.moveTo({
   x: 0,
   y: 0,
   yaw: 0
});
...
```
