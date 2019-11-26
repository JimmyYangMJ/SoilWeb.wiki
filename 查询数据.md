------

## 1 查询
- **请求方式** 

> **GET**

### 1.1 查询某天的某节点水势信息

- **说明**
> appType=2&userName=demo&passWord=123456

- **请求URL**

> [/soil/selectSoilSet.do](#)

- **请求参数**

| 请求参数 | 必选 | 参数类型             | 说明                                      |
| :------- | :--- | :------------------- | :---------------------------------------- |
| node  | true | <mark>Integer</mark> |  结点号 |
| day | true | <mark>String</mark>  | 日期（2019-09-22）                                   |
                                    |
> response
success
```json
{
    "status": 0,
    "msg": "查询成功",
    "data": [
        {
            "node": 1,
            "humidity": 2.66,
            "times": "2019-09-22- 00:00:29"
        },
        {
            "node": 1,
            "humidity": 2.68,
            "times": "2019-09-22- 00:20:17"
        }
    ]
}
```
fail
```json
{
	"status": 1,
	"msg": "没有相应记录"
}
```

### 1.2 查询有数据的是哪几天

- **说明**
> （返回列举这一天有数据的 是哪几天 和 对应哪几个结点）
- **请求URL**

> [/soil/selectSoilWhichTime.do](#)

- **请求参数**
> null

> response
success
```json
{
	"status": 0,
	"msg": "查询成功",
	"data":[
		{
		"timeList": "2019-09-30",
		"node": 1
		},
		{
		"timeList": "2019-09-30",
		"node": 2
		},
		{
		"timeList": "2019-09-22",
		"node": 2
		},
		{
		"timeList": "2019-09-22",
		"node": 3
		}
	]
}
```
fail
```json
{
	"status": 1,
	"msg": "没有相应记录"
}
```

### 1.3 查询所有结点信息

- **说明**
> 每个结点的 编号，位置，状态
>
- **请求URL**

> [/soilNode/selectSoilNodeSet.do](#)

- **请求参数**
> null

> response

success
```json
{
    "status": 0,
    "msg": "查询成功",
    "data": [
        {
            "node": 1,
            "state": "02",
            "interval_s": 60,
            "location": "423.568",
            "last_update": "2019-11-06 19:39:04"
        },
        {
            "node": 2,
            "state": "01",
            "interval_s": 120,
            "location": "430.654",
            "last_update": "2019-11-07 19:39:35"
        },
        {
            "node": 3,
            "state": "01",
            "interval_s": 20,
            "location": "666",
            "last_update": "2019-11-06 20:43:32"
        }
    ]
}

```

### 1.4  某时间段的水势（所有结点）

- **说明**
> 开始时间到结束时间的所有结点的水势
>
- **请求URL**

> [/soil/selectSoilTimeRegionSet.do](#)
> /soil/selectSoilTimeRegionSet.do?startTime=2019-09-22&endTime=2019-09-23

- **请求参数**

| 请求参数 | 必选 | 参数类型             | 说明                                      |
| :------- | :--- | :------------------- | :---------------------------------------- |
| startTime  | true | <mark>String</mark> |  开始时间 |
| endTime | true | <mark>String</mark>  | 结束时间（2019-09-22）                                   |

> response
success
```json
{
	"status": 0,
	"msg": "查询成功",
	"data":[
		{
		"timeList": "2019-09-30",
		"node": 1
		},
		{
		"timeList": "2019-09-30",
		"node": 2
		},
		{
		"timeList": "2019-09-22",
		"node": 2
		},
		{
		"timeList": "2019-09-22",
		"node": 3
		}
	]
}
````