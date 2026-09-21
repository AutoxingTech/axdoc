# SDK Initialization Example

The SDK can be used normally after the initialization is completed. The following is an example of SDK initialization code:

``` javascript

import { AXRobot, AppMode } from "@autoxing/robot-js-sdk";

// create an instance of AXRobot
const axRobot = new AXRobot("<appId>", "<appSecret>", AppMode.WAN_APP);

// Initialize the AXRobot instance
const successed = await axRobot.init();
if (successed) {
   // initialization successful
} else {
   // initialization failed
}

```

### Parameter Description

| Name     | Type     | Description     |
| -------- | -------- | -------- |
| `appId` | string   | the application ID, which can be applied to relevant operators |
| `appSecret` | string   | data request key, which can be provided to relevant operators |
| [`AppMode`](../8.%20Data%20Definitions/Define-AppMode.md) | string   | AppMode |
| `serverUrl` | string   | Optional <br> If not provided, the service defaults to the China server endpoint<br> serverUrl: <br>China server endpoint: "https://api.autoxing.com/"<br>Global server endpoint: "https://apiglobal.autoxing.com/"<br> |
| `websocketUrl` | string   | Optional <br> If not provided, the service defaults to the China server endpoint<br>websocketUrl:<br>China server endpoint: "wss://service.autoxing.com/"<br>Global server endpoint: "wss://serviceglobal.autoxing.com/" |

[Example](https://service.autoxing.com/sdk/v1.0/example/#/)


