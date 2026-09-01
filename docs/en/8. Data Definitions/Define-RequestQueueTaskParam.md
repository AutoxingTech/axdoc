# RequestQueueTaskParam

Request parameters

## Attributes

| Name | Data Type | Description |
| -------- | -------- | -------- |
| `pageNum` | number | Current page number. Default is 1 |
| `pageSize` | number | Number of records per page |
| `businessId` | string | Business ID; if omitted, returns tasks of all businesses |
| `botSn` | string | Robot SN; if omitted, no filtering for a specific robot |
| `createTimeRange` | Array&lt;number&gt; | Task creation time range; format is millisecond-level UTC timestamp |
| `issueTimeRange` | Array&lt;number&gt; | Time range when tasks are issued to the robot; format is millisecond-level UTC timestamp |
| `startTimeRange` | Array&lt;number&gt; | Task start time range; format is millisecond-level UTC timestamp |
| `endTimeRange` | Array&lt;number&gt; | Task end time range; format is millisecond-level UTC timestamp |
| `endType` | string | Task end type identifier |
| `asc` | boolean | Whether the list is sorted by creation time ascending. Default is false, sorted by creation time descending |
