# 反向地理编码

**反向地理编码** 能够将经纬度转换为可读地址与结构化地点信息。

## 1. 接口定义

- 接口请求方式为GET，在 Header 中传递API密钥（优先），URL备选，既安全又易于调试。

- **请求头包含** :

| **Header** | **描述** |
| --- | --- |
| Authorization: YOUR_API_KEY | 用于请求服务的API密钥。 |

**请求：** GET /search/{versionNumber}/reverse

**接口串 (Endpoint):** https://api.maptec.com/search/v1/reverse?parameters

- `parameters` 代表的参数包括必填参数和可选参数。所有参数均使用字符(&)进行分隔

## 2. 查询参数

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| apiKey | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 用于请求服务的API密钥。 |
| location | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 指定位置的纬度和经度坐标。 |
| resultType | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 一种或多种地址类型的过滤条件，以竖线 **(\|)** 分隔。<br>**注意事项：**<br>1.如果该参数包含多种地址类型，则会返回与任何一种类型匹配的所有地址。*详细类型见[《地址类型和地址组成部分》](#5.-地址类型与组成部分)*<br>2.该参数不会将搜索限定为指定的地址类型，而是在返回结果中筛选匹配指定地址类型的结果。<br>3.如果同时存在 `resultType` 和 `locationType` 过滤条件，则仅返回同时与二者值匹配的结果；如果所有过滤条件值均不可接受，则会返回 `ZERO_RESULTS`。 |
| locationType | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 一个或多个位置匹配精度类型的过滤条件，以竖线 **(\|)** 分隔。<br>取值：<br>· “ROOFTOP” 表示返回的结果是一个精确到街道地址级别的地理编码。<br>· “INTERPOLATED” 表示返回的结果为插值结果。当无法精确匹配时，通常会返回插值到两个精确点之间的位置（通常是在道路上）。<br>· “CENTER” 表示返回的结果是多段线（例如街道）或多边形（区域）等结果的几何图形中心。<br>注意事项同resultType。 |
| language | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 返回结果中可本地化文本的首选语言。取值为符合 IETF BCP 47 / RFC 5646 的语言标签，且必须在本平台支持的语言列表内。例如：`en`、`en-US`。<br>大小写不敏感，推荐使用规范大小写。若指定语言不可用、部分字段无对应翻译，或该地区数据仅有本地语言名称，则返回本地语言或平台默认语言。 <br>默认值：`en`。 |
| region | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 国家/地区代码，设置返回偏向特定地区的结果。该参数不会将结果严格限制在指定国家/地区内。<br>取值为 ISO 3166-1 alpha-2 / CLDR two-letter region code，大小写不敏感，推荐使用大写形式。例如：`BR`、`SG`。 |

## 3. 标准返回值

### 3.1 顶级对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| status | `String` | 响应请求的状态码。可能包含以下值：<br>`"OK"` 表示请求成功，并且至少返回了一条结果。<br>`"ZERO_RESULTS"` 表示请求成功，但未返回任何结果。<br>`"ERROR"` 表示请求失败。 |
| results | `GeoResult[]` | 以 JSON 对象的形式返回响应。当服务返回结果时，会将结果放置在 results 数组中。即使未返回任何结果（例如，地址不存在），仍会返回一个空的 results 数组。 |
| error | `Error Object` | 当 `"status"` 为 `"ERROR"` 时返回，含 `code`、`message`。 |

### 3.2 GeoResult 对象

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| placeId | `String` | 地点的唯一标识符，可与其他服务搭配使用。 |
| formattedAddress | `String` | 该位置格式化后完整地址。 |
| types | `String[]` | 返回结果的实体类型，用于标识结果中所返回的地图项的类型。*详细类型见[《地址类型和地址组成部分》](#5.-地址类型与组成部分)*。 |
| languageCode | `String` | 符合 IETF BCP 47 / RFC 5646 的语言标签。如 `en-US`。 |
| addressComponents | `AddressComponent[]` | 结构化地址组件数组，包含适用于该地址的各个组成部分。 |
| geometry | `Geometry Object` | 返回要素空间几何形状与坐标置信度评价。 |
| supplementaryInfo | `Object` | 附加元数据与辅助描述。 |

### 3.3 AddressComponent 对象

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| type | `String` | 表示地址组成部分的通用类型。 |
| localType | `String` | 当地称呼。 |
| longName | `String` | 地址组成部分的完整文本说明或名称。 |
| shortName | `String` | 地址组成部分的缩写文本名称（如有）。 |
| isoCode | `String` | 仅 `type` 为 `country`、`region` 时返回：ISO 3166 唯一代码。 |

### 3.4 Geometry 对象

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| location | `LatLng Object` | 纬度/经度对应的对象。 |
| locationType | `String` | 位置匹配精度类型。目前支持以下值：<br>·“ROOFTOP” 表示返回的结果是一个精确到街道地址级别的地理编码。<br>·“INTERPOLATED” 表示返回的结果为插值结果。当无法精确匹配时，通常会返回插值到两个精确点之间的位置（通常是在道路上）。<br>·“CENTER” 表示返回的结果是多段线（例如街道）或多边形（区域）等结果的几何图形中心。 |
| distance | `Double` | 输入坐标与实体中心点的距离。 |
| viewport | `Viewport Object` | 返回结果的推荐视口，通过 northeast 和 southwest 定义的矩形范围。 |

### 3.5 Viewport 对象

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| northeast | `LatLng Object` | 推荐视口的矩形区域东北角。 |
| southwest | `LatLng Object` | 推荐视口的矩形区域西南角。 |

### 3.6 supplementaryInfo 对象

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| externalId | `String` | 本地官方编码（如阿联酋 Makani码）。 |
| relativeLocation | `String` | 相对位置描述（地址上下文）。 |

## 4. JSON 示例

```json
{
  "status": "OK",
  "results": [
    {
      "placeId": "ChIJRxcAvRO7j4AR6hm6tys8yA8",
      "formattedAddress": "Unit 201, Marina Heights, Dubai Marina, Dubai, AE",
      "types": ["premise"],
      "languageCode": "en-US",
      "addressComponents": [
        {
          "type": "country",
          "longName": "United Arab Emirates",
          "shortName": "AE",
          "isoCode": "AE"
        },
        {
          "type": "region",
          "localType": "Emirate",
          "longName": "Dubai",
          "isoCode": "AE-DU"
        },
        {
          "type": "premise",
          "longName": "Marina Heights"
        }
      ],
      "geometry": {
        "location": {
          "lat": 25.08,
          "lng": 55.14
        },
        "locationType": "ROOFTOP",
        "distance":33.4787,
        "viewport": {
          "northeast": {
          "latitude": 40.780785,
          "longitude": -73.961895
          },
          "southwest": {
            "latitude": 40.778088,
            "longitude": -73.964593
          }
        }
      },
    "supplementaryInfo": {
      "externalId": "1234567890",
      "relativeLocation": "Next to the Marina Pharmacy"
      }
    }
  ]
}
```

## 5. 地址类型与组成部分

| 地址类型 | 说明 |
| --- | --- |
| `country` | 表示国家政治实体（ISO 3166-1 alpha-2） |
| `region` | 一级行政区（ISO 3166-2，省/州/自治区/酋长国等） |
| `subregion` | 二级行政区（地级市/郡/县），在部分国家不常用 |
| `locality` | 城镇/核心城市，用户常用的行政定位 |
| `sublocality` | 区/街道/社区，对于在人口密集的亚洲/拉美是非常关键的 |
| `neighborhood` | 最小地块单元（小区/村/住宅区） |
| `thoroughfare` | 道路名称 |
| `premise` | 门牌号、楼栋号 |
| `subpremise` | 单元/楼层/房间号（通常由用户手动输入） |
| `postalCode` | 表示国家/地区内邮寄地址所用的邮政编码 |
| `intersection` | 主要交叉路口，通常是两条主要道路的交叉路口 |
