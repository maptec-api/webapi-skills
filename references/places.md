# 地点详情

**地点详情** 是根据地点ID，获取该地点的详细信息，包括完整地址、电话号码等全部相关信息。
<br>可以通过Search服务的 (`/text`, `/nearby`, `/suggest`)，Geocoding服务等多种方式获取地点ID。

## 1. 接口定义

- 接口请求方式为POST，在JSON请求 Body 或 Header 中传递所有参数，作为POST请求的一部分。
- **请求头包含**：

| **Header** | **描述** |
| --- | --- |
| Authorization: YOUR_API_KEY | 用于请求服务的API密钥。 |
| Content-Type：application/json | 声明客户端发送给服务器的数据格式（仅POST请求） |

**请求：** GET /search/{versionNumber}/places/{placeId}

**接口串 (Endpoint):** https://api.maptec.com/search/v1/places/{placeId}?parameters

*parameters 代表的参数包括必填参数和可选参数。所有查询参数使用 `&` 字符进行分隔。*

## 2. 请求参数

### 2.1 路径参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| versionNumber | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 调用的服务版本，如 `v1` |
| placeId | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 地点的唯一文本标识符，可通过 `/text`、`/nearby`、`/suggest` 获取 |

### 2.2 查询参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| apiKey | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 用于请求服务的 API 密钥（Header 优先，URL 备选) |
| language | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 返回结果中可本地化文本的首选语言。取值为符合 IETF BCP 47 / RFC 5646 的语言标签，且必须在本平台支持的语言列表内。例如：`en`、`en-US`。 <br>大小写不敏感，推荐使用规范大小写。若指定语言不可用、部分字段无对应翻译，或该地区数据仅有本地语言名称，则返回本地语言或平台默认语言。 <br>默认值：`en`。 |
| region | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 国家/地区代码，设置返回偏向特定地区的结果。该参数不会将结果严格限制在指定国家/地区内。<br>取值为 ISO 3166-1 alpha-2 / CLDR two-letter region code，大小写不敏感，推荐使用大写形式。例如：`BR`、`SG`。 |

## 3. 返回标准值

### 3.1 顶级响应对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| status | `String` | 响应请求的状态码。可能包含以下值：<br>`"OK"` 表示请求成功，并且至少返回了一条结果。<br>`"ZERO_RESULTS"` 表示请求成功，但未返回任何结果。<br>`"ERROR"` 表示请求失败。 |
| places | `Place Object` | 以 JSON 对象的形式返回响应。Place 对象包含有关地点的详细信息。  |
| error | `Error Object` | 当 `"status"` 为 `"ERROR"` 时返回，含 `code`、`message` |

### 3.2 Place 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | `String` | 地点的唯一标识符，可以与其他服务搭配使用。 |
| name | `String` | 地点的资源名称，如 `places/{placeId}`，可用于地点详情查询。 |
| displayName | `LocalizedText Object` | 地点的显示名称。 |
| types | `String[]` | 返回结果类型，详情参见[国际化通用POI分类定义](https://maptech.yuque.com/ak9qv5/slwxa2/lwr040btgea2gso9)。 |
| formattedAddress | `String` | 该位置的地址，包含了一个或多个地址组成部分。 |
| addressComponents | `AddressComponent[]` | 包含适用于该地址的各个组成部分。<br>注意事项：<br> 地址组成部分的数组包含的组成部分可能多于 `formattedAddress`。<br> 除了 `formattedAddress` 中包含的地点之外，数组不一定会纳入包含地址的所有地点，应使用反向地理编码，并将地址的纬度/经度作为参数传递给请求。 |
| phoneNumber | `String` | 地点的电话号码。多个电话号码之间用英文逗号分隔。 |
| location | `LatLng Object` | 地点的地理位置 |
| openingHours | `OpeningHours Object` | 地点营业时间 |
| viewport | `Viewport Object` | 返回结果的推荐视口，通过 `northeast` 和 `southwest` 定义的矩形范围。 |
| timeZone | `TimeZone Object` | [IANA 时区数据库](https://www.iana.org/time-zones)时区，如 `"America/New_York"` |
| summary | `LocalizedText Object` | 地点摘要信息 |

### 3.3 LocalizedText 对象

本地化语言文本
*用于 Place.displayName、Place.summary。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| text | `String` | 显示名称字符串，语言同 `languageCode` |
| languageCode | `String` | 符合 IETF BCP 47 / RFC 5646 的语言标签，如 `en-US` |

### 3.4 AddressComponent 对象

*用于 Place.addressComponents。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| longName | `String` | 地址组成部分的完整文本说明或名称。 |
| shortName | `String` | 地址组成部分的缩写名称（如有）。 |
| types | `String[]` | 一个数组，表示地址组成部分的类型。 |
| languageCode | `String` | 符合 IETF BCP 47 / RFC 5646 的语言标签，如 `en-US` |

### 3.5 LatLng 对象

*用于 Place.location、Viewport  中的坐标表示。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| latitude | `Number` | 纬度值（以度为单位），取值 `[-90.0, +90.0]` |
| longitude | `Number` | 经度值（以度为单位），取值 `[-180.0, +180.0]` |

### 3.6 Viewport 对象

*用于 Place.viewport。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| northeast | `LatLng Object` | 推荐视口矩形区域的东北角 |
| southwest | `LatLng Object` | 推荐视口矩形区域的西南角 |

### 3.7 OpeningHours 对象

*用于 Place.openingHours。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| openNow | `Boolean` | 当前时刻是否正在营业。根据 `timeZone` 和当前 UTC 时间实时计算的结果。`true` 表示正在营业，`false` 表示已打烊。 |
| periods | `Period[]` | 详细的周期性营业时间，包含 period Object <br> 包含一周 7 天的详细开门与关门时间。若地点 24 小时营业，则仅包含一组 `day: 0, time: "0000"` 且不含 `close`。 |
| weekdayText | `String[]` | 一个数组，包含格式化后的本地化文本描述，如 `"Monday: 09:00-19:00"` |
| nextStatusChange | `String` | 下一次状态变更时间。采用 ISO 8601 格式（UTC 时间）。例如：若当前营业，则为打烊时间；若当前打烊，则为下次开门时间。 |

### 3.8 Period 对象

*用于 OpeningHours.periods。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| open | `Point Object` | 开门时间 |
| close | `Point Object` | 打烊时间 |

### 3.9 Point 对象

*用于 Period.open、Period.close。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| day | `Integer` | 取值 0-6，分别代表星期日到星期六。 |
| time | `String` | 采用 **24 小时制固定 4 位数字格式**（hhmm）。例如 `"0900"` 代表上午 9 点，`"2130"` 代表晚上 9 点半。 |

### 3.10 TimeZone 对象

*用于 Place.timeZone。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | `String` | [IANA 时区数据库](https://www.iana.org/time-zones)时区。 |
| version | `String` | IANA 时区数据库版本号，如 `"2025b"` |

### 3.11 Error 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| code | `String` | 错误码 |
| message | `String` | 错误信息描述 |

## 4. JSON示例

```json
{
  "status": "OK",
  "places": {
    "id": "chij_eismieze_berlin_001",
    "name": "places/chij_eismieze_berlin_001",
    "displayName": {
      "text": "Eismieze",
      "languageCode": "de"
    },
    "types": ["ice_cream_shop", "food"],
    "formattedAddress": "Koloniestraße 30, 13359 Berlin, Deutschland",
    "addressComponents": [
      {
        "longName": "Koloniestraße 30",
        "shortName": "Koloniestr. 30",
        "types": ["street_address"],
        "languageCode": "de"
      },
      {
        "longName": "Berlin",
        "shortName": "Berlin",
        "types": ["locality"],
        "languageCode": "de"
      },
      {
        "longName": "Deutschland",
        "shortName": "DE",
        "types": ["country"],
        "languageCode": "de"
      }
    ],
    "phoneNumber": "+49-30-12345678",
    "location": {
      "latitude": 52.5512,
      "longitude": 13.3882
    },
    "openingHours": {
      "openNow": false,
      "periods": [
        {
          "open": { "day": 2, "time": "1200" },
          "close": { "day": 2, "time": "2000" }
        },
        {
          "open": { "day": 5, "time": "1200" },
          "close": { "day": 5, "time": "2100" }
        },
        {
          "open": { "day": 6, "time": "1100" },
          "close": { "day": 6, "time": "2100" }
        }
      ],
      "weekdayText": [
        "Monday: Closed",
        "Tuesday: 12:00 - 20:00",
        "Wednesday: 12:00 - 20:00",
        "Thursday: 12:00 - 20:00",
        "Friday: 12:00 - 21:00",
        "Saturday: 11:00 - 21:00",
        "Sunday: Closed"
      ],
      "nextStatusChange": "2026-03-05T11:00:00Z"
    },
    "viewport": {
      "northeast": { "latitude": 52.5525, "longitude": 13.3895 },
      "southwest": { "latitude": 52.5499, "longitude": 13.3869 },
      "low": { "latitude": 52.5499, "longitude": 13.3869 },
      "high": { "latitude": 52.5525, "longitude": 13.3895 }
    },
    "timeZone": {
      "id": "Europe/Berlin",
      "version": "2025b"
    },
    "photos": [
      {
        "name": "places/chij_eismieze_berlin_001/photos/AF16_photo010",
        "widthPx": 2048,
        "heightPx": 1536
      }
    ],
    "summary": {
      "text": "柏林知名冰淇淋店，主打手工制作，口味丰富，深受本地居民和游客喜爱。",
      "languageCode": "zh-CN"
    }
  }
}
```