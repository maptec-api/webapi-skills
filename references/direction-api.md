# 路线规划

## 1. 接口概述

**路线规划** 是一项企业级 HTTP 服务，面向驾车等场景：接收一个或多个坐标点（及可选途经点），返回可导航的路线方案。

## 2. 接口定义

| 属性 | 定义 |
| --- | --- |
| HTTP 方法 | `POST` |
| Endpoint URL | `https://api.maptec.com/routes/v1/directions` |
| 认证方式 | HTTP Header：`Authorization: Bearer <YOUR_API_KEY>` |
| 请求体格式 | `application/json` |
| 响应体格式 | `application/json` |

## 3. 请求参数

### 3.1 顶级对象

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| origin | `Location Object` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 路线的起点。 |
| destination | `Location Object` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 路线的终点。 |
| waypoints | `Location[](Array)` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 途经点列表，按顺序访问。 |
| mode | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 交通模式。V1.0支持：<br>· **`driving`**（标准驾车，默认）。 |
| departureTime | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | **ISO 8601** 格式的时间戳（如 `2025-10-31T10:00:00Z`）。 <br>• **提供此时间**：计算未来该时间的交通状况。<br>• **不提供此时间**：默认为 **now**，使用 **实时路况**。 |
| strategy | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 路线计算策略，默认 `fastest`。<br>• fastest: 时间最快路线（时间优先）。 <br>• shortest: 最短距离路线（距离优先）。<br>• balanced: 在时间和驾驶复杂度（如减少复杂转向）之间取得平衡。 |
| alternatives | `Boolean` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 是否返回备选路线，默认 `false`。 |
| language | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 导航指令(TBT)返回的语言。默认 `en-GB`。示例：`pt-BR`、`es-AR`。<br>V1.0支持：`en-GB`，`zh-CN`。 |
| units | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 距离单位.metric（米/公里）或 imperial（英尺/英里），默认 :metric。 |
| avoid | `Avoid Object` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | **[B2B核心]**<br>需要规避的区域或类型。需规避的区域或类型。 |


### 3.2 Location 对象

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| location | `LatLng Object` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span>（或 `placeId` ） | 经纬度坐标。 |
| placeId | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span>（或 `location` ） | 使用我们的地理编码或搜索接口获取的 `placeId`。 |
| bearing | `Integer` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 车辆的行驶航向 **0–359**，用于更精准的出发匹配。 |
| radius | `Integer` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 允许匹配的半径（米），用于纠正不精确的坐标。 |

#### LatLng 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| latitude | `Number` | 纬度值（以度为单位）, 取值`[-90.0, +90.0]` |
| longitude | `Number` | 经度值（以度为单位），取值 `[-180.0, +180.0]` |


### 3.3 Avoid 对象

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| criteria | `String[]` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 规避的常规类型。示例：`["highways"]`。<br>V1.0支持： highways: 避高速 |
| polygons | `GeoJSON Object` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 客户自定义的规避多边形区域（GeoJSON FeatureCollection）。 |


## 4. 返回值

### 4.1 顶级响应对象

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| status | `String` | 响应状态吗：`“OK”`：成功且有结果\|`“ERROR”`：请求失败\|`“NO_ROUTE_FOUND”`：成功但无结果 |
| routes | `Route[](Array)` | 路线方案列表。<br>如果 alternatives=true 且存在备选，则包含多条。 |
| error | `Error Object` | 当 `"status"` 为 `"ERROR"` 时返回，含 `code`、`message`. |


### 4.2 Route 对象

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| summary | `Summary Object` | 整条路线的概要信息。 |
| legs | `Leg[](Array)` | 路线分段的列表；一个 leg 代表两个途经点（或起终点）之间的一段。 |
| overviewPolyline | `String` | **(核心)** 整条路线的缩略图，使用Google Polyline 5编码。 |
| warnings | `String[]` | 导航的警告信息，示例： ["Route avoids high_crime_zones due to user request."]。 |


### 4.3 Summary 对象 (用于 Route 和 Leg)

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| distanceMeters | `Integer` | 距离（米）。 |
| durationSeconds | `Integer` | 基础通行时间（秒），不考虑实时路况。 |
| trafficDurationSeconds | `Integer` | 基于 `departureTime` 的预测性通行时间（秒）。 |


### 4.4 Leg 对象 (路段)

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| summary | `Summary Object` | 此路段的概要信息（距离、时间）。 |
| startAddress | `String` | 此路段起点的格式化地址。 |
| endAddress | `String` | 此路段终点的格式化地址。 |
| steps | `Step[]` | **（核心）** <br>Turn-by-Turn（TBT） 导航指令列表。 |


### 4.5 Step 对象 (TBT指令)

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| instruction | `String` | **(核心)** <br>人类可读的TBT文本。示例："Vire à direita na Av. Paulista."<br>“前方500米进入某某道路” |
| turnType | `String` | **(核心)** <br>TBT的类型，用于UI显示图标，如 `STRAIGHT`、`TURN_LEFT`、`KEEP_RIGHT`、`ENTER_ROUNDABOUT`。 |
| distanceMeters | `Integer` | 该步骤的距离（米）。 |
| durationSeconds | `Integer` | 该步骤的（动态）通行时间（秒）。 |
| startLocation | `LatLng Object` | 经纬度坐标。 |
| endLocation | `LatLng Object` | 经纬度坐标。 |
| polyline | `String` | 该步骤的 Polyline 编码。 |
| speedLimit | `Integer` | 该段最高限速（km/h）。前段可根据此数据做“您已超速”的闪烁提示。 |
| roadClass | `String` | 道路等级。例如 `motorway`、`primary`、`residential`。（前段可根据此渲染不同颜色的路） |


## 5. 示例

### 示例 1：简单驾车请求 (实时路况)

**Request:** POST /v1/directions?apiKey=...

JSON

```plain
{
  "origin": { "location": { "latitude": -23.5505, "longitude": -46.6333 } }, // São Paulo
  "destination": { "location": { "latitude": -23.5616, "longitude": -46.6562 } },
  "mode": "driving",
  "language": "pt-BR"
}
```

### 示例 2：核心返回值

**Response:** HTTP 200 OK

JSON

```plain
{
  "status": "OK",
  "routes": [
    {
      "summary": {
        "distanceMeters": 435100,
        "durationSeconds": 19800,
        "trafficDurationSeconds": 21600 // [AI结果] 考虑早高峰预测，耗时21600秒
      },
      "overviewPolyline": "_p~iF~ps|U_ulLnnqC_...",
      "legs": [
        {
          "summary": { "distanceMeters": 435100, ... },
          "startAddress": "Av. Pres. Vargas, Rio de Janeiro - RJ, Brazil",
          "endAddress": "Av. Paulista, São Paulo - SP, Brazil",
          "steps": [
            {
              "instruction": "Siga na Av. Pres. Vargas.",
              "turnType": "STRAIGHT",
              "distanceMeters": 500,
              "durationSeconds": 60,
              "startLocation": { "latitude": -22.9068, "longitude": -43.1729 },
              "endLocation": { "latitude": -22.9070, "longitude": -43.1735 }
            },
            {
              "instruction": "Vire à direita na Av. Rio Branco.",
              "turnType": "TURN_RIGHT",
              ...
            }
            // ... 更多 steps
          ]
        }
      ]
    }
  ]
}
```
