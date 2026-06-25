# 附近搜索

**附近搜索** 是通过设置区域实现指定地点附近区域搜索，以获取该区域内匹配一个或多个类型的地点的详细信息列表，包括位置、类型、详情、地点ID等信息。

## 1. 接口定义

- 接口请求方式为POST，在JSON请求 Body 或 Header 中传递所有参数，作为POST请求的一部分。
- **请求头包含**：

| **Header** | **描述** |
| --- | --- |
| Authorization: YOUR_API_KEY | 用于请求服务的API密钥。 |
| Content-Type：application/json | 声明客户端发送给服务器的数据格式（仅POST请求） |

**请求：** POST /search/{versionNumber}/nearby

**接口串 (Endpoint):** https://api.maptec.com/search/v1/nearby

## 2. 请求参数

### 2.1 顶级对象

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| locationLimit | `Circle Object` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 指定查询区域，返回指定区域内的结果。区域设置支持圆形，由中心点和半径（米）定义，半径取值 `[0, 50000]`，默认半径为 `0`。 |
| types | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 指定查询结果的类型，以获取匹配类型的地点，类别间通过逗号分隔，如 `"types=Food_Drink,Hotel"`。详细类型见[国际化通用POI分类定义](https://maptech.yuque.com/ak9qv5/slwxa2/lwr040btgea2gso9)。<br> 若未设置该参数，则服务将返回指定查询区域内的所有类型的地点。 |
| resultLimit | `Integer` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 指定返回地点结果数上限，取值范围 `[1, 20]`，默认 `20` |
| rank | `Enum` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 指定响应结果的排序方式。<br>取值：`RELEVANCE` （搜索相关性）\|`DISTANCE`（按距离排序）。 |
| language | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 返回结果中可本地化文本的首选语言。取值为符合 IETF BCP 47 / RFC 5646 的语言标签，且必须在本平台支持的语言列表内。例如：`en`、`en-US`。 <br>大小写不敏感，推荐使用规范大小写。若指定语言不可用、部分字段无对应翻译，或该地区数据仅有本地语言名称，则返回本地语言或平台默认语言。 <br>默认值：`en`。 |
| region | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 国家/地区代码，设置返回偏向特定地区的结果。该参数不会将结果严格限制在指定国家/地区内。<br>取值为 ISO 3166-1 alpha-2 / CLDR two-letter region code，大小写不敏感，推荐使用大写形式。例如：`BR`、`SG`。 |

### 2.2 Circle 对象

*用于 `locationLimit` 参数,附近搜索仅支持圆形区域。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| center | `LatLng Object` | 中心点 |
| radius | `Number` | 半径（米），取值 `[0, 50000]` ，默认 `0` |

### 2.3 LatLng 对象

*用于 Circle.center、Place.location、Viewport 中的坐标表示。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| latitude | `Number` | 纬度值（以度为单位），取值 `[-90.0, +90.0]` |
| longitude | `Number` | 经度值（以度为单位），取值 `[-180.0, +180.0]` |

## 3. 标准返回值

### 3.1 顶级响应对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| status | `String` | 响应请求的状态码。可能包含以下值：<br>`"OK"` 表示请求成功，并且至少返回了一条结果。<br>`"ZERO_RESULTS"` 表示请求成功，但未返回任何结果。<br>`"ERROR"` 表示请求失败。 |
| places | `Place[]` | 以 JSON 对象的形式返回响应。当服务返回结果时，会将结果放置在 places 数组中，数组包含所有匹配地点。<br> 数组中的每个地点都由一个 `Place` 对象表示。`Place` 对象包含单个地点的详细信息。 |
| error | `Error Object` | 当 `"status"` 为 `"ERROR"` 时返回，含 `code`、`message`。 |

### 3.2 Place 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | `String` | 地点的唯一标识符，可以与其他服务搭配使用。 |
| name | `String` | 地点的资源名称，如 `places/{placeId}`，可用于地点详情查询。 |
| displayName | `LocalizedText Object` | 地点的显示名称。 |
| types | `String[]` | 返回结果类型，参见[国际化通用POI分类定义](https://maptech.yuque.com/ak9qv5/slwxa2/lwr040btgea2gso9)。 |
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

### 3.5 Viewport 对象

*用于 Place.viewport。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| northeast | `LatLng Object` | 推荐视口矩形区域的东北角 |
| southwest | `LatLng Object` | 推荐视口矩形区域的西南角 |

### 3.6 OpeningHours 对象

*用于 Place.openingHours。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| openNow | `Boolean` | 当前时刻是否正在营业。根据 `timeZone` 和当前 UTC 时间实时计算的结果。`true` 表示正在营业，`false` 表示已打烊。 |
| periods | `Period[]` | 详细的周期性营业时间，包含 period Object <br> 包含一周 7 天的详细开门与关门时间。若地点 24 小时营业，则仅包含一组 `day: 0, time: "0000"` 且不含 `close`。 |
| weekdayText | `String[]` | 一个数组，包含格式化后的本地化文本描述，如 `"Monday: 09:00-19:00"` |
| nextStatusChange | `String` | 下一次状态变更时间。采用 ISO 8601 格式（UTC 时间）。例如：若当前营业，则为打烊时间；若当前打烊，则为下次开门时间。 |

### 3.7 Period 对象

*用于 OpeningHours.periods。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| open | `Point Object` | 开门时间 |
| close | `Point Object` | 打烊时间 |

### 3.8 Point 对象

*用于 Period.open、Period.close。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| day | `Integer` | 取值 0-6，分别代表星期日到星期六。 |
| time | `String` | 采用 **24 小时制固定 4 位数字格式**（hhmm）。例如 `"0900"` 代表上午 9 点，`"2130"` 代表晚上 9 点半。 |

### 3.9 TimeZone 对象

*用于 Place.timeZone。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | `String` | [IANA 时区数据库](https://www.iana.org/time-zones)时区。 |
| version | `String` | IANA 时区数据库版本号，如 `"2025b"` |

### 3.10 Error 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| code | `String` | 错误码 |
| message | `String` | 错误信息描述 |

## 4. JSON示例

```json
{
  "status": "OK",
  "places": [
    {
      "id": "chij_restaurante_sp_001",
      "name": "places/chij_restaurante_sp_001",
      "displayName": {
        "text": "Restaurante Central",
        "languageCode": "pt"
      },
      "types": ["restaurant", "food"],
      "formattedAddress": "Av. Paulista, 1000, São Paulo - SP, 01310-100, Brasil",
      "addressComponents": [
        {
          "longName": "São Paulo",
          "shortName": "SP",
          "types": ["locality"],
          "languageCode": "pt"
        }
      ],
      "phoneNumber": "+55-11-3456-7890",
      "location": {
        "latitude": -23.5612,
        "longitude": -46.6560
      },
      "openingHours": {
        "openNow": true,
        "periods": [
          {
            "open": { "day": 1, "time": "1100" },
            "close": { "day": 1, "time": "2300" }
          }
        ],
        "weekdayText": [
          "Monday: 11:00 - 23:00",
          "Tuesday: 11:00 - 23:00",
          "Wednesday: 11:00 - 23:00",
          "Thursday: 11:00 - 23:00",
          "Friday: 11:00 - 00:00",
          "Saturday: 10:00 - 00:00",
          "Sunday: 10:00 - 22:00"
        ],
        "nextStatusChange": "2026-03-04T23:00:00Z"
      },
      "viewport": {
        "northeast": { "latitude": -23.5598, "longitude": -46.6545 },
        "southwest": { "latitude": -23.5626, "longitude": -46.6575 },
        "low": { "latitude": -23.5626, "longitude": -46.6575 },
        "high": { "latitude": -23.5598, "longitude": -46.6545 }
      },
      "timeZone": {
        "id": "America/Sao_Paulo",
        "version": "2025b"
      },
      "photos": [
        {
          "name": "places/chij_restaurante_sp_001/photos/AF16_photo002",
          "widthPx": 1920,
          "heightPx": 1080
        }
      ],
      "summary": {
        "text": "位于圣保罗市中心，提供巴西传统美食，环境舒适，深受当地居民喜爱。",
        "languageCode": "zh-CN"
      }
    }
  ]
}
```