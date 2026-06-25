# 地图 Web Services API 快速开始

本指南将带你快速完成项目创建与 API Key 配置，几分钟内即可上手地图 Web Services API。

## 前提条件

 一个 MapTec 开发者账号。如果还没有账号，请先[注册账号](https://test-lbs.maptec.com/auth/register)，已有账号可直接[登录](https://test-lbs.maptec.com/auth/login)。

---

## 第一步：创建项目

项目是管理 API Key 和服务授权的基本单元。所有 API Key 都归属于某个项目，因此在生成凭证之前，你需要先创建一个项目。

1. 登录后前往[项目资产管理](https://test-lbs.maptec.com/console/project-asset)。
2. 点击**新建项目**。
3. 输入**项目名称**和可选的**项目描述**。
4. 点击**确认**完成创建。

---

## 第二步：创建 API Key

API Key（凭证）用于验证你向地图 Web Services API 发起的请求。每个 Key 可绑定特定的平台类型，并可限制为仅允许授权 IP 访问。

1. 进入项目，点击**创建 Key**。
2. 输入**凭证显示名称**以便识别该 Key。
3. 根据应用的运行环境选择**应用限制类型**。Web Services API 属于服务端调用，选择 **Rest API (Server)**。

4. 在**允许的服务器 IP / CIDR** 中填写服务器 IP 地址或网段，每行一条。留空表示不限制 IP。
### IP 格式要求

> **注意**：请勿携带端口号（例如：避免使用 `203.0.113.10:8080`）。

系统支持以下四种 IP 格式：

1. **IPv4** —— 示例：`203.0.113.10`
2. **IPv4 CIDR** —— 示例：`10.0.0.0/24`
3. **IPv6** —— 示例：`2001:db8::1`
4. **IPv6 CIDR** —— 示例：`2001:db8::/32`


  > **安全最佳实践：** 生产环境中务必将 Key 限制在已知 IP 范围内。不受限制的 Key 一旦泄露，任何人都可以使用。

5. *（可选）* 如果需要对请求进行 HMAC 签名校验，可开启**启用 Secret Key (SK) 校验**。详见[第四步：启用 SK 校验](#第四步启用-sk-校验可选)。

6. 点击**下一步**，进入服务授权配置。

---

## 第三步：授权服务

为该 Key 选择允许调用的具体 API。Key 只能访问你明确授权的服务。

1. 在左侧**可选服务**列表中勾选需要开启的服务。
2. 点击 **`>`** 将其移入右侧**已授权服务**列表。如需撤销，在右侧选中后点击 **`<`** 移回。
3. 重复操作，直到所有所需服务出现在**已授权服务**中。
4. 点击**完成**生成 Key。
![图片描述](https://openplatform-1376202708.cos.ap-beijing.myqcloud.com/doc/%E5%BC%80%E6%94%BE%E5%B9%B3%E5%8F%B0%E6%96%87%E6%A1%A3%E9%85%8D%E5%9B%BE/WebServices/%E6%9C%8D%E5%8A%A1%E6%8E%88%E6%9D%83en.png)
> **提示：** 只授权应用实际需要的服务。缩小授权范围可以降低 Key 泄露时的风险。

API Key 现已就绪。请复制并妥善保存。

---

## 发起第一个请求

在每次请求中，将 API Key 作为 `Authorization` Header 传入。

```bash
curl "https://api.maptec.com/search/v1/reverse?location=1.46878,103.80373" \
  -H "Authorization: YOUR_API_KEY"
```

请求成功时返回 HTTP `200` 及 JSON 响应体。如果返回其他请参照[错误码](https://test-lbs.maptec.com/docs/zh-CN/web-services-api/Resources/ErrorCodes)。

---

## 第四步：启用 SK 校验（可选）

SK（Secret Key）校验为每次请求附加 HMAC-SHA256 签名，即便 API Key 泄露，也能防止未授权调用。在 Key 设置中开启**启用 Secret Key (SK) 校验**即可激活。

启用后，每次请求都需要在 HTTP Header 中额外携带时间戳和签名。

### 请求 Headers

| Header | 必填 | 说明 |
|---|---|---|
| `Authorization` | 是 | API Key 原始值 |
| `X-Timestamp` | 是 | 当前 Unix 时间戳（**秒级**） |
| `X-Signature` | 是 | HMAC-SHA256 签名（**十六进制小写**） |


### 签名生成方法

签名计算公式：

```
signature = HMAC-SHA256(secretKey, payload)
```

其中 `payload` 由以下四个部分**直接拼接**而成，各部分之间无任何分隔符：

```
payload = apiKey + timestamp + path + query
```

| 组成部分 | 说明 | 示例 |
|---|---|---|
| `apiKey` | `Authorization` Header 的值 | `a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6` |
| `timestamp` | `X-Timestamp` Header 的值 | `1714000000` |
| `path` | 请求路径，不含 host 和 query | `/search/v1/reverse` |
| `query` | 完整查询字符串，含 `?` 前缀；无参数时为空字符串 | `?location=1.46878,103.80373` |

**完整 payload 示例：**

```
a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p61714000000/search/v1/reverse?location=1.46878,103.80373
```

**请求示例：**

```http
GET /search/v1/reverse?location=1.46878,103.80373 HTTP/1.1
Host: api.maptec.com
Authorization: a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6
X-Timestamp: 1714000000
X-Signature: 3a7f8c2e9d1b4f5a6c8e0d2f4a6b8c0e...
```

### 各语言代码示例

**Python**

```python
import hmac
import hashlib
import time
import requests

API_KEY = "YOUR_API_KEY"
SECRET_KEY = "YOUR_SECRET_KEY"

def call_api(path, query_string=""):
    timestamp = str(int(time.time()))
    payload = API_KEY + timestamp + path + ("?" + query_string if query_string else "")
    signature = hmac.new(
        SECRET_KEY.encode("utf-8"),
        payload.encode("utf-8"),
        hashlib.sha256
    ).hexdigest()

    return requests.get(
        f"https://api.maptec.com{path}",
        params=dict(p.split("=", 1) for p in query_string.split("&")) if query_string else {},
        headers={
            "Authorization": API_KEY,
            "X-Timestamp": timestamp,
            "X-Signature": signature,
        }
    ).json()

result = call_api("/search/v1/reverse", "location=1.46878,103.80373")
```

**Node.js**

```js
const crypto = require("crypto");
const https = require("https");

const API_KEY = "YOUR_API_KEY";
const SECRET_KEY = "YOUR_SECRET_KEY";

function callApi(path, queryString) {
  const timestamp = Math.floor(Date.now() / 1000).toString();
  const payload = API_KEY + timestamp + path + (queryString ? "?" + queryString : "");
  const signature = crypto
    .createHmac("sha256", SECRET_KEY)
    .update(payload)
    .digest("hex");

  https.get(
    `https://api.maptec.com${path}?${queryString}`,
    { headers: { Authorization: API_KEY, "X-Timestamp": timestamp, "X-Signature": signature } },
    (res) => { let d = ""; res.on("data", c => d += c); res.on("end", () => console.log(JSON.parse(d))); }
  );
}

callApi("/search/v1/reverse", "location=1.46878,103.80373");
```

**cURL**

```bash
API_KEY="YOUR_API_KEY"
SECRET_KEY="YOUR_SECRET_KEY"
PATH_URL="/search/v1/reverse"
QUERY="?location=1.46878,103.80373"
TIMESTAMP=$(date +%s)

PAYLOAD="${API_KEY}${TIMESTAMP}${PATH_URL}${QUERY}"
SIGNATURE=$(echo -n "$PAYLOAD" | openssl dgst -sha256 -hmac "$SECRET_KEY" | awk '{print $2}')

curl -X GET "https://api.maptec.com${PATH_URL}${QUERY}" \
  -H "Authorization: ${API_KEY}" \
  -H "X-Timestamp: ${TIMESTAMP}" \
  -H "X-Signature: ${SIGNATURE}"
```

### 签名注意事项

| 要求 | 说明 |
|---|---|
| 时间戳格式 | 使用**秒级** Unix 时间戳，不是毫秒 |
| 时间戳有效期 | 请求到达时间与 `X-Timestamp` 之差不超过 **±5 分钟** |
| query 字段 | 拼接 payload 时需带 `?` 前缀；无查询参数时传空字符串 |
| 签名格式 | 十六进制小写字符串，**不是** Base64 |
| Secret Key 安全 | 禁止将 SK 写入客户端代码或放入请求 URL 中 |