# IP 定位服务

## 1. 接口设计定义

- **请求协议：** HTTP POST (Content-Type: application/json)
- **请求地址：** [https://api.maptec.com/v1/ip](https://api.maptec.com/location/v1/ip)
- **鉴权方式：** Header X-API-KEY: your_api_key

## 2. 接口参数定义

| 参数 | 类型 |必填 | 说明 |
| --- | --- | --- | --- |
| ip | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 待查询的 **IPv4** 或 **IPv6** 地址，（如 "114.114.114.114"）。 |
| output | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 返回格式；**`json`**（默认）。 |

### 2.1 JSON示例

```json
{
  "ip": "223.5.5.5"
}
```

## 3. 返回值定义

- 返回体需同时包含**业务状态码**与**地理信息实体**。

### 3.1 返回值定义表

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| status | `String` | 响应请求的状态码。可能包含以下值：<br>`"OK"` 表示请求成功，并且至少返回了一条结果。<br>`"ZERO_RESULTS"` 表示请求成功，但未返回任何结果。<br>`"ERROR"` 表示请求失败。 |
| info | `String` | 状态说明 |
| result | `Object` | 结果实体  |
| error | `Error Object` | 当 `"status"` 为 `"ERROR"` 时返回，包含 `code`、`message`。或者为`"ZERO_RESULTS"`时返回  |

### 3.2 result 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| country | `String` | 国家名称。 |
| countryCode | `String` | 国家简码（**ISO 3166-1 alpha-2**，如 US）。 |
| province | `String` | 一级行政区名称（省、州 State、直辖市等）。 |
| provinceCode | `String` | 一级行政区简码（**ISO 3166-2**，如 CA）。 |
| city | `String` | 城市名称。 |
| location | `Object` | 地理位置对象。 |

### 3.3 location 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| lat | `Double` | 纬度（Latitude） |
| lng | `Double` | 经度（Longitude） |

### 3.4 JSON示例

** 正常返回示例 **
```js
{
  "status": OK,
  "result": {
    "country": "United States",
    "countryCode": "US",
    "province": "California",
    "provinceCode": "CA",
    "city": "San Francisco",
    "location": {
      "lat": 37.7749,
      "lng": -122.4194
    }
  }
}
```

** 空值返回示例 **
```js
{
    "status": "ZERO_RESULTS",
    "message": NOT_FOUND_IP,
    "error": null
}
```

** 错误返回示例 **
```js
{
    "status": "ERROR",
    "error": {
        "code": "21400",
        "message": "INVALID_REQUEST_IP"
    }
}
```
