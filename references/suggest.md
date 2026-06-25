# 输入提示搜索

**输入提示搜索** 是根据用户输入的字符串提供地点候选建议，使用户能够更快捷的选择地点并查询，实现交互式搜索。

## 1. 接口定义

- 接口请求方式为POST，在JSON请求 Body 或 Header 中传递所有参数，作为POST请求的一部分。
- **请求头包含**：

| **Header** | **描述** |
| --- | --- |
| Authorization: YOUR_API_KEY | 用于请求服务的API密钥。 |
| Content-Type：application/json | 声明客户端发送给服务器的数据格式（仅POST请求） |

**请求：** POST /search/{versionNumber}/suggest

**接口串 (Endpoint):** https://api.maptec.com/search/v1/suggest

## 2. 请求参数

### 2.1 顶级对象

| 参数 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| query | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#DCFCE7;color:#166534;font-weight:600;">是</span> | 查询字符串。 |
| types | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 指定查询结果的类型，以获取匹配类型的地点，仅支持一种类型，如 `"type=hotels"`。详见[国际化通用POI分类定义](https://maptech.yuque.com/ak9qv5/slwxa2/lwr040btgea2gso9)。<br> 若未设置该参数，则服务将返回指定查询区域内的所有类型的地点。 |
| locationBias | `Object` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 指定查询区域，返回指定位置附近的结果（包括指定区域之外的结果）。区域设置支持矩形或圆形。<br>注意事项：<br> 该参数与 `locationLimit` 互斥；若两者均未设置，则默认使用定位中心点返回数据。 |
| locationLimit | `Object` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 指定查询区域，仅返回指定区域内的结果。区域设置支持矩形或圆形（规则同 `locationBias`）。<br> 该参数与 `locationBias` 互斥，若两者均未设置，则默认使用定位中心点返回数据。 |
| resultlimit | `Integer` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 指定返回地点结果数上限，取值范围 [1, 20]，默认 20 条。 |
| language | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 返回结果中可本地化文本的首选语言。取值为符合 IETF BCP 47 / RFC 5646 的语言标签，且必须在本平台支持的语言列表内。例如：`en`、`en-US`。 <br>大小写不敏感，推荐使用规范大小写。若指定语言不可用、部分字段无对应翻译，或该地区数据仅有本地语言名称，则返回本地语言或平台默认语言。 <br>默认值：`en`。 |
| region | `String` | <span style="display:inline-block;padding:2px 10px;border-radius:999px;background:#FEE2E2;color:#991B1B;font-weight:600;">否</span> | 国家/地区代码，设置返回偏向特定地区的结果。该参数不会将结果严格限制在指定国家/地区内。<br>取值为 ISO 3166-1 alpha-2 / CLDR two-letter region code，大小写不敏感，推荐使用大写形式。例如：`BR`、`SG`。 |

### 2.2 Rectangle 对象

*用于 `locationBias`、`locationLimit` 参数。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| northeast | `LatLng Object` | 矩形框的东北角 |
| southwest | `LatLng Object` | 矩形框的西南角 |

### 2.3 Circle 对象

*用于 `locationBias`、`locationLimit` 参数。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| center | `LatLng Object` | 中心点 |
| radius | `Number` | 半径（米），取值 `[0, 50000]` ，默认 `0` |

### 2.4 LatLng 对象

*用于 Rectangle、Circle 中的坐标表示。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| latitude | `Number` | 纬度值（以度为单位），取值 `[-90.0, +90.0]` |
| longitude | `Number` | 经度值（以度为单位），取值 `[-180.0, +180.0]` |

## 3. 返回标准值

### 3.1 顶级响应对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| status | `String` | 响应请求的状态码。可能包含以下值：<br>`"OK"` 表示请求成功，并且至少返回了一条结果。<br>`"ZERO_RESULTS"` 表示请求成功，但未返回任何结果。<br>`"ERROR"` 表示请求失败。 |
| suggestions | `Suggestion[]` | 以 JSON 对象的形式返回响应。当服务返回结果时，会将结果放置在 suggestions 数组中，数组包含所有匹配的输入提示。 |
| error | `Error Object` | 当 `"status"` 为 `"ERROR"` 时返回，含 `code`、`message` |

### 3.2 Suggestion 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| placeName | `String` | 地点的资源名称，格式 `places/{placeId}` ，可用于地点详情查询。 |
| placeId | `String` | 地点的唯一标识符，可与其他服务搭配使用。 |
| text | `LocalizedText Object` | 输入提示文本。 |

### 3.3 LocalizedText 对象

*用于 Suggestion.text。*

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| text | `String` | 显示文本字符串，语言同 `languageCode` |
| languageCode | `String` | 符合 IETF BCP 47 / RFC 5646 的语言标签，如 `en-US` |

### 3.4 Error 对象

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| code | `String` | 错误码 |
| message | `String` | 错误信息描述 |

## 4. JSON示例

```json
{
  "suggestions": [
    {
      "placeName":"places/ChIJkQQVTZqAhYARHxPt2iJkm1Q",
      "placeId":"ChIJkQQVTZqAhYARHxPt2iJkm1Q",
      "text": {
        "text": "Mother Chu's Vegetarian Kitchen",
        "languageCode": "en"
      }
    },
    ...
  ],
  "status": "OK"
}
```
