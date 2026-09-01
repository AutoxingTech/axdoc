# ActionType

Task Action Type

## Enum

| Value | Description                                                                                    |
| -------------------------------------- |------------------------------------------------------------------------------------------------|
| `ActionType.None` | 0:None                                                                                         |
| `ActionType.Changemap`     | 4:Switch map<br/>No parameters                                                                           |
| `ActionType.PlayAudio` | 5:Play sound<br/>[parameters](ActionData/Define-ActionData-PlayAudio.md)             |
| `ActionType.OpenDoor` | 6:OpenDoor<br/>[parameters](ActionData/Define-ActionData-OpenDoor.md)                |
| `ActionType.CallAutoDoor`  | 8:Automatic door<br/>No parameters                                                                       |
| `ActionType.CallGate`      | 8:fare gate  <br/>No parameters                                                                          |
| `ActionType.GoTo`          | 14:Head to the destination <br/>No parameters                                                            |
| `ActionType.Arrive`        | 16:arrive at the destination <br/>No parameters                                                          |
| `ActionType.Charge`        | 17:pile return charging <br/>No parameters                                                               |
| `ActionType.CloseDoor`     | 28:Close the box door<br/>[parameters](ActionData/Define-ActionData-CloseDoor.md)            |
| `ActionType.Pause` | 18:Action Pause<br/>[parameter](ActionData/Define-ActionData-Pause.md)               |
| `ActionType.GearOperation` | 32:sprayer action<br/>[parameters](ActionData/Define-ActionData-GearOperation.md)    |
| `ActionType.StopAudio` | 36:stop playing sound<br/>[parameter](ActionData/Define-ActionData-StopAudio.md)     |
| `ActionType.OpenLight` | 37:Open the light strip<br/>[parameters](ActionData/Define-ActionData-OpenLight.md)  |
| `ActionType.CloseLight` | 38:Close the light strip<br/>[parameter](ActionData/Define-ActionData-CloseLight.md) |
| `ActionType.InterAction`   | 40:Waiting for interaction<br/>[parameters](ActionData/Define-ActionData-InterAction.md)     |
| `ActionType.SetSpeed`      | 41:Set Speed<br/>[parameters](ActionData/Define-ActionData-SetSpeed.md)                      |
| `ActionType.Continue`      | 42:Continue<br/>No parameters                                                                            |
| `ActionType.JackingUp`     | 47:Jacking up<br/>No parameters                                                                          |
| `ActionType.JackingDown`   | 48:Jacking down<br/>No parameters                                                                        |
| `ActionType.RollerLoad`    | 54:Roller Load<br/>No parameters                                                                               |
| `ActionType.RollerUnLoad`  | 55:Roller Unload<br/>No parameters                                                                               
| `ActionType.TaskStart` | 1000:task start<br/>[parameters](ActionData/Define-ActionData-TaskStart.md)          |
| `ActionType.TaskEnd` | 1001:task end<br/>[parameter](ActionData/Define-ActionData-TaskEnd.md)               |
| `ActionType.WheelOverload` | 1002:Roller Overload<br/>No parameters                                                                              | 
