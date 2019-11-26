------

## 1 增加
- **请求方式** 

> **POST**

### 1.1 增加一个结点

- **说明**
> 增加一个结点

- **请求URL**

> [/soilNode/addSoilNode.do](#)

- **请求参数**

| 请求参数 | 必选 | 参数类型             | 说明                                      |
| :------- | :--- | :------------------- | :---------------------------------------- |
| node  | true | <mark>Integer</mark> |  结点号 |
| location | true | <mark>String</mark>  | 位置（121.6615266,31.268207）                                   |
                                    |
> response

success
```json
{
    "status": 0,
    "msg": "插入成功",
    "data": [
        {
            "node": 4,
            "state": "00",
            "interval_s": 0,
            "location": "121.6615266,31.268207",
            "last_update": "2019-11-20 06:22:55"
        }
    ]
}

```

