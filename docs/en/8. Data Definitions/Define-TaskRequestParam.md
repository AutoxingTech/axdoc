# TaskRequestParam

Request parameters

## Attributes

| Name | Data Type | Required | Description |
| -------- | -------- | -------- | -------- |
| `pageNum` | number | Yes | Current page number |
| `pageSize` | number | Yes | Number of data needed on the current page, max 200 records |
| `busiIds` | Array | Yes | Business ID list |
| `robotId` | number | No | Robot ID |
| `executeStatus` | number | No | 1 - waiting, 2 - running, 3 - historical task |
| `orderField` | number | No | 1 - creation time, 2 - sortNo; default is 1 |
| `orderType` | number | No | -1 - descending, 1 - ascending; default is -1 |
| `dataItems` | Array | No | Fields that the query result needs to output |
| `isTaskStatic` | Boolean | No | Whether to enable statistics query |
| `fields` | Array | No | Fields output by statistics |
