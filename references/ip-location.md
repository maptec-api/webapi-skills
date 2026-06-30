---
title: IP 定位服务(IP Location)
source: https://www.yuque.com/zhishitairenxing/qp9bda/qg5hfpkpl2lvonwo/markdown?plain=true
---

# IP 定位服务(IP Location)

## 1. 接口设计定义

- **请求协议：** HTTP POST (Content-Type: application/json)
- **请求地址：** [https://test-api.maptec.com/location/v1/ip](https://test-api.maptec.com/location/v1/ip)
- **鉴权方式：** Header `Authorization: YOUR_API_KEY`

## 2. 接口参数定义 (Request)

| 参数名 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| ip | String | 是 | 待查询的 IPv4 或 IPv6 地址，如 `"114.114.114.114"`。 |
| output | String | 否 | 返回格式，默认 `json`。 |

### 请求示例

```json
{
  "ip": "223.5.5.5"
}
```

## 3. 返回值定义 (Response)

返回结构需包含业务状态码与地理信息实体。

| 字段名 | 类型 | 说明 |
| --- | --- | --- |
| status | String | 响应请求的状态码。`"OK"` 表示请求成功并至少返回一条结果；`"ZERO_RESULTS"` 表示请求成功但未返回结果；`"ERROR"` 表示请求失败。 |
| message | String | 状态说明。 |
| result | Object | 结果实体。 |
| result.country | String | 国家名称。 |
| result.countryCode | String | 国家简码，ISO 3166-1 alpha-2，如 `US`。 |
| result.province | String | 一级行政区名称，如省、州、直辖市等。 |
| result.provinceCode | String | 一级行政区简码，ISO 3166-2，如 `CA`。 |
| result.city | String | 城市名称。 |
| result.location | Object | 地理位置对象。 |
| result.location.lat | Double | 纬度。 |
| result.location.lng | Double | 经度。 |
| error | Error Object | 当 `status` 为 `"ERROR"` 或 `"ZERO_RESULTS"` 时返回，包含 `code` 和 `message`。 |

### 正常返回示例

```json
{
  "status": "OK",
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

### 空值返回示例

```json
{
  "status": "ZERO_RESULTS",
  "message": "NOT_FOUND_IP",
  "error": null
}
```

### 错误返回示例

```json
{
  "status": "ERROR",
  "error": {
    "code": "21400",
    "message": "INVALID_REQUEST_IP"
  }
}
```
