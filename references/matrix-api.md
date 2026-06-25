# 距离矩阵

**距离矩阵** 是一项全球兼容的企业级 HTTP 服务，提供从多个起点到多个终点的行程距离与时间批量计算能力。服务支持 **1×N** （单起点多终点）与 **M×N** （多起点多终点）两种矩阵模式，面向同城配送、网约车调度、长途货运规划等多样化业务需求。

## 1. 接口定义

| 属性 | 定义 |
| :--- | :--- |
| HTTP 方法 | `POST` |
| Endpoint URL | `https://api.maptec.com/matrix/v1/distance` |
| 认证方式 | HTTP Header：`Authorization: Bearer <YOUR_API_KEY>` |
| 请求体格式 | `application/json` |
| 响应体格式 | `application/json` |


### 矩阵模式支持：

| 模式 | 描述 | 典型场景 |
| :--- | :--- | :--- |
| **1×N** | 一个起点 → 多个终点 | 门店配送、就近查询 |
| **M×N** | 多个起点 → 多个终点 | 路由优化、物流调度 |


## 2. 请求参数

### 2.1 顶级对象

| 参数 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| origins | `Location[](Array)` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 起点数组。格式：`[{"lat": 39.9, "lng": 116.4}, ...]` 。<br>`origins` 数量 × `destinations` 数量 ≤ **25 × 25** 个元素。 |
| destinations | `Location[](Array)` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 终点数组。格式：`[{"lat": 39.9, "lng": 116.4}, ...]` 。 |
| mode | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 交通模式，默认 `driving` 。 |
| trafficEnabled | `boolean` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 是否启用实时路况，默认为 `false` 。 |
| departureTime | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 出发时间，**ISO 8601** 格式（如 `2025-10-31T10:00:00Z`)。 <br>· **提供此时间:** 预测性 ETA，按该时刻预测路况。<br>· **不提供此时间:** 视为 now，使用实时路况。 |
| strategy | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 路线策略，默认 `default` 。可选值：`fastest` （最快）、`shortest` （最短）等。 |


### 2.2 Location 对象（起终点坐标）

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| lat | `Number` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 纬度值（WGS-84），取值 `[-90.0, +90.0]` |
| lon | `Number` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 经度值（WGS-84），取值 `[-180.0, +180.0]` |


## 3. 返回值

### 3.1 同步模式响应（HTTP 200）

| 参数 | 类型 | 说明 |
| :--- | :--- | :--- |
| code | `String` | 业务状态码，`0` 表示成功，`-1` 表示失败 |
| message | `String` | 响应说明，`OK` 表示成功 |
| data | `Object` | 矩阵计算结果对象 |


### 3.2 data 对象

| 参数 | 类型 | 说明 |
| :--- | :--- | :--- |
| routes | `RouteResult[](Array)` | 路线结果列表，按 `sources × destinations` 展开 |


### 3.3 RouteResult 对象

| 参数 | 类型 | 说明 |
| :--- | :--- | :--- |
| status | `String` | 单条路线状态：`OK` / `FAILED` / `NO_ROUTE` |
| diatance | `number` | 路线距离，单位：米（m）。`status != OK` 时为 `-1` |
| duration | `number` | 路线时间，单位：秒（s）。`status != OK` 时为 `-1` |


## 4. 示例

### 4.1 请求（2 起点 × 2 终点）

```json
{
  "origins": [
    { "lon": 116.397428, "lat": 39.90923 },
    { "lon": 116.3221,   "lat": 39.9033  }
  ],
  "destinations": [
    { "lon": 116.4378, "lat": 39.9234 },
    { "lon": 116.4074, "lat": 39.9042 }
  ],
  "mode": "driving",
  "departure_time": "2025-10-31T09:00:00Z",
  "strategy": "fastest"
}
```

### 4.2 返回值

*Response: HTTP 200 OK*

```json
{
  "code": "OK",
  "message": "success",
  "data": {
    "routes": [
      { "status": "OK",       "distance": 8.5, "duration": 2  },
      { "status": "OK",       "distance": 6.2, "duration": 8  },
      { "status": "NO_ROUTE", "distance": -1,  "duration": -1 },
      { "status": "FAILED",   "distance": -1,  "duration": -1 }
    ]
  }
}
```

> **结果顺序说明：** `routes` 数组按 `origins × destinations` 顺序展开，即 `routes[i * len(destinations) + j]` 对应 `origins[i]` → `destinations[j]` 的路线结果。

## 6. 错误与状态

### 6.1 HTTP 状态码

| HTTP Code | 说明 |
|---|---|
| `200` | 同步请求成功（业务结果见 `code` 字段） |
| `202` | 异步任务已接受（仅异步接口） |
| `400` | 请求参数错误 |
| `401` | 认证失败，Token 无效或已过期 |
| `403` | 权限不足 |
| `429` | 请求过于频繁，触发限流 |
| `500` | 服务端内部错误 |
| `503` | 服务暂不可用（如引擎加载中） |


### 6.2 单条路线状态码（status 字段）

| 状态码 | 含义 | 说明 |
|---|---|---|
| `OK` | 成功 | 路线计算成功 |
| `FAILED` | 失败 | 路线计算失败 |
| `NO_ROUTE` | 无路线 | 起终点间不存在可用路线 |


## 7. 约束与限制

| 限制项 | 规则 | 超限处理方式 |
|---|---|---|
| 起点数量（同步） | ≤ 25 | 返回 `400`，错误信息：`sources count exceeds limit of 25` |
| 终点数量（同步） | ≤ 25 | 返回 `400`，错误信息：`destinations count exceeds limit of 25` |
| 路线总数（同步） | ≤ 625（25×25） | 由起点和终点数量乘积决定，超限返回 `400` |
| 起终点最大距离 | ≤ 400 km | 单条路线超限返回 `status: FAILED`，`status_code: 3003` |
| 实时路况路线数 | ≤ 100 | 启用 `traffic_enabled=true` 时，路线总数不得超过 100 |
| 坐标系 | WGS-84 | 非 WGS-84 坐标可能导致吸附偏差 |
| 坐标精度 | 建议保留 6 位小数 | 约 0.1 米精度 |
