---
title: 设备 API
---

<script setup>
const authHeaders = [
  {
    name: "Authorization",
    type: "string",
    required: true,
    description: "Bearer token 或 API-KEY，格式为 Bearer <token>",
  },
];

const jsonHeaders = [
  ...authHeaders,
  {
    name: "Content-Type",
    type: "string",
    required: true,
    description: "application/json",
  },
];

// 1. 获取设备列表 API
const listDevicesQueryParams = [
  {
    name: "agent_id",
    type: "string",
    required: false,
    in: "query",
    description: "智能体 ID（单个）。传入时仅查询该智能体下的设备，省略则查询当前账号全部设备",
  },
  {
    name: "status",
    type: "string",
    required: false,
    in: "query",
    description: "设备状态筛选：activated（已激活）、unactivated（待激活）；省略时返回两种状态的合并列表（已激活在前，待激活在后）",
  },
  {
    name: "mac_address",
    type: "string",
    required: false,
    in: "query",
    description: "完整 MAC 地址精确筛选（冒号格式，大小写不敏感，如 aa:bb:cc:dd:ee:ff）；传入非法格式返回 400",
  },
  {
    name: "limit",
    type: "integer",
    required: false,
    in: "query",
    description: "单页条数，默认 100，允许范围 1~1000",
  },
  {
    name: "cursor",
    type: "string",
    required: false,
    in: "query",
    description: "分页游标，透传上一页返回的 next_cursor；首页省略或传空",
  },
];

const listDevicesRequest = `GET /v1/devices?agent_id=4057d21254664408a2f58200d7ba01e0&limit=100 HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>`;

const listDevicesResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "devices": [
      {
        "id": "aa:bb:cc:dd:ee:ff",
        "mac_address": "aa:bb:cc:dd:ee:ff",
        "agent_id": "4057d21254664408a2f58200d7ba01e0",
        "status": "activated",
        "last_connected_at": "2026-11-05 10:30:00",
        "auto_update": 1,
        "board": "ESP32-S3",
        "alias": "客厅音箱",
        "app_version": "1.2.3",
        "debug_websocket_url": "",
        "created_at": "2026-11-01 08:00:00"
      },
      {
        "id": "11111111-2222-4333-8444-555555555555",
        "mac_address": "00:1a:2b:3c:4d:5e",
        "agent_id": "4057d21254664408a2f58200d7ba01e0",
        "status": "unactivated",
        "last_connected_at": "",
        "auto_update": 0,
        "board": "",
        "alias": "",
        "app_version": "",
        "debug_websocket_url": "",
        "created_at": "2026-11-03 09:00:00"
      }
    ],
    "next_cursor": ""
  }
}`;

const listDevicesStatusCodes = [
  { code: 0, description: "成功获取设备列表" },
  { code: 400, description: "查询参数不合法（如 mac_address/status/limit/cursor 无效或重复传 agent_id）" },
  { code: 401, description: "未授权，token 无效或已过期" },
  { code: 404, description: "指定智能体不存在或不属于当前账号" },
  { code: 599, description: "服务端内部异常" },
];

// 2. 获取设备数量 API
const getDeviceCountsQueryParams = [
  {
    name: "agent_id",
    type: "string",
    required: false,
    in: "query",
    description: "智能体 ID（单个）。传入时统计该智能体下的设备数量；省略或传空统计当前账号全部设备（不支持多值或逗号拼接）",
  },
];

const getDeviceCountsRequest = `GET /v1/devices/counts?agent_id=4057d21254664408a2f58200d7ba01e0 HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>`;

const getDeviceCountsResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "activated_count": 12,
    "unactivated_count": 3
  }
}`;

const getDeviceCountsStatusCodes = [
  { code: 0, description: "成功获取设备数量" },
  { code: 400, description: "重复传 agent_id 或包含逗号拼接的多个 ID" },
  { code: 401, description: "未授权，token 无效或已过期" },
  { code: 404, description: "指定智能体不存在或不属于当前账号" },
  { code: 599, description: "服务端内部异常" },
];

// 3. 按 MAC 查询设备详情 API
const getDeviceDetailPathParams = [
  {
    name: "mac_address",
    type: "string",
    required: true,
    in: "path",
    description: "设备 MAC 地址，格式如 aa:bb:cc:dd:ee:ff（大小写不敏感）",
  },
];

const getDeviceDetailRequest = `GET /v1/devices/aa:bb:cc:dd:ee:ff HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>`;

const getDeviceDetailResponse = `// 已激活设备示例
{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "mac_address": "aa:bb:cc:dd:ee:ff",
    "user_id": "1001",
    "agent_id": "4057d21254664408a2f58200d7ba01e0",
    "status": "activated",
    "board": "ESP32-S3",
    "app_version": "1.2.3",
    "created_at": "2026-11-01 08:00:00",
    "bind_time": "2026-11-02 09:30:00",
    "last_connected": "2026-11-05 10:30:00",
    "usage_limit": {
      "period_unit": 1,
      "seconds": 3600
    }
  }
}

// 待激活（预注册）设备示例
{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "mac_address": "00:1a:2b:3c:4d:5e",
    "user_id": "1001",
    "agent_id": "4057d21254664408a2f58200d7ba01e0",
    "status": "unactivated",
    "board": "",
    "app_version": "",
    "created_at": "2026-11-03 09:00:00",
    "bind_time": "",
    "last_connected": "",
    "usage_limit": {
      "period_unit": 0,
      "seconds": 0
    }
  }
}`;

const getDeviceDetailStatusCodes = [
  { code: 0, description: "成功获取设备详情" },
  { code: 400, description: "MAC 地址格式不合法" },
  { code: 401, description: "未授权，token 无效或已过期" },
  { code: 404, description: "设备不存在或不属于当前账号" },
  { code: 599, description: "服务端内部异常" },
];

// 4. 批量预注册设备 API
const preregisterDeviceBodyParams = [
  {
    name: "agent_id",
    type: "string",
    required: true,
    in: "body",
    description: "目标智能体 ID，预注册设备将关联到此智能体",
  },
  {
    name: "mac_addresses",
    type: "array<string>",
    required: true,
    in: "body",
    description: "MAC 地址数组（单次 1~1000 条，标准冒号分隔格式如 aa:bb:cc:dd:ee:ff，大小写不敏感）",
  },
  {
    name: "usage_limit",
    type: "object",
    required: false,
    in: "body",
    description: "可选，设备级资源使用限时策略（默认不限）",
    children: [
      {
        name: "period_unit",
        type: "integer",
        required: false,
        description: "统计周期：0 不限、1 按日、2 按月、3 按年",
      },
      {
        name: "seconds",
        type: "integer",
        required: false,
        description: "周期内允许使用的最大时长（秒）；period_unit > 0 时必须为正整数且不超过该周期最大时长",
      },
    ],
  },
];

const preregisterDeviceRequest = `POST /v1/devices/preregister HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>
Content-Type: application/json

{
  "agent_id": "4057d21254664408a2f58200d7ba01e0",
  "mac_addresses": [
    "f2:f1:a8:6a:c4:6b"
  ],
  "usage_limit": {
    "period_unit": 1,
    "seconds": 3600
  }
}`;

const preregisterDeviceResponse = `// 全部成功示例
{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "success_count": 1,
    "failed": []
  }
}

// 部分失败示例
{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "success_count": 0,
    "failed": [
      {
        "value": "f2:f1:a8:6a:c4:6b",
        "reason": "already registered"
      }
    ]
  }
}`;

const preregisterDeviceStatusCodes = [
  { code: 0, description: "批量预注册完成（具体条目结果见 data.failed）" },
  { code: 400, description: "请求参数错误（MAC 格式非法、数量超过 1000、或 usage_limit 不合法）" },
  { code: 401, description: "未授权，token 无效或已过期" },
  { code: 404, description: "智能体不存在或不属于当前账号" },
  { code: 599, description: "服务端内部异常" },
];

// 5. 激活码绑定设备 API
const activateDeviceBodyParams = [
  {
    name: "agent_id",
    type: "string",
    required: true,
    in: "body",
    description: "智能体 ID，设备将绑定到此智能体",
  },
  {
    name: "activation_code",
    type: "string",
    required: true,
    in: "body",
    description: "设备配网后播报的 6 位激活码",
  },
];

const activateDeviceRequest = `POST /v1/devices/activations HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>
Content-Type: application/json

{
  "agent_id": "4057d21254664408a2f58200d7ba01e0",
  "activation_code": "123456"
}`;

const activateDeviceResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "mac_address": "aa:bb:cc:dd:ee:ff"
  }
}`;

const activateDeviceStatusCodes = [
  { code: 0, description: "绑定成功" },
  { code: 400, description: "请求参数错误、激活码无效/已使用/过期，或设备型号不被允许" },
  { code: 401, description: "未授权，token 无效或已过期" },
  { code: 404, description: "智能体不存在或不属于当前账号" },
  { code: 409, description: "设备已被激活绑定" },
  { code: 599, description: "服务端内部异常" },
];

// 6. 解绑已激活设备 API
const unbindDevicePathParams = [
  {
    name: "mac_address",
    type: "string",
    required: true,
    in: "path",
    description: "要解绑的设备 MAC 地址，格式如 aa:bb:cc:dd:ee:ff（大小写不敏感）",
  },
];

const unbindDeviceRequest = `POST /v1/devices/aa:bb:cc:dd:ee:ff/unbind HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>`;

const unbindDeviceResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {}
}`;

const unbindDeviceStatusCodes = [
  { code: 0, description: "解绑成功" },
  { code: 400, description: "MAC 地址格式不合法" },
  { code: 401, description: "未授权，token 无效或已过期" },
  { code: 404, description: "设备不存在或不属于当前账号" },
  { code: 599, description: "服务端内部异常" },
];

// 7. 删除待激活预注册设备 API
const deletePreRegPathParams = [
  {
    name: "mac_address",
    type: "string",
    required: true,
    in: "path",
    description: "待删除的预注册设备 MAC 地址，格式如 aa:bb:cc:dd:ee:ff（大小写不敏感）",
  },
];

const deletePreRegRequest = `DELETE /v1/devices/aa:bb:cc:dd:ee:ff/preregister HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>`;

const deletePreRegResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {}
}`;

const deletePreRegStatusCodes = [
  { code: 0, description: "删除成功" },
  { code: 400, description: "MAC 地址格式不合法" },
  { code: 401, description: "未授权，token 无效或已过期" },
  { code: 404, description: "待激活预注册记录不存在或不属于当前账号" },
  { code: 599, description: "服务端内部异常" },
];
</script>

设备统一在 `/v1/devices` 下管理，以 `mac_address`（大小写不敏感，服务端统一规范化为小写冒号格式如 `aa:bb:cc:dd:ee:ff`）作为唯一资源标识。预注册后的设备状态为 `unactivated`（待激活），绑定激活后状态为 `activated`（已激活）。

::: info 接口版本与旧路由迁移说明
原 `/xiaozhi/device/*`、`DELETE /v1/devices/{mac_address}` 及 `/v1/pre-register/*` 接口已标记废弃（响应头包含 RFC 9745 `Deprecation` 标识）。过渡期内旧接口继续保持兼容，请尽快迁移至下方新版 `/v1/devices*` 接口。
:::

## 1. 获取设备列表

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/devices"
  method="get"
  title="获取设备列表"
  description="分页查询当前账号下的设备列表（合并已激活与待激活设备），支持按 agent_id、status 和完整 mac_address 筛选，排除系统体验设备。"
  :parameters="listDevicesQueryParams"
  :headers="authHeaders"
  :requestExample="listDevicesRequest"
  :responseExample="listDevicesResponse"
  :statusCodes="listDevicesStatusCodes"
/>

::: tip 分页与状态说明
- `status=activated`：仅查询已激活设备（含无预注册记录的存量设备）。
- `status=unactivated`：仅查询待激活的预注册记录（未使用）。
- 省略 `status`：先返回已激活设备，再返回待激活设备；跨页翻页直接透传上一页返回的 `next_cursor`，末页 `next_cursor` 为空字符串 `""`。
- 如需切换设备绑定的智能体，请参见 [智能体 API - 切换设备关联智能体](./agent.md#切换设备关联智能体)。
:::

## 2. 获取设备数量

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/devices/counts"
  method="get"
  title="获取设备数量"
  description="按当前账号或单个智能体统计已激活与待激活设备数量。"
  :parameters="getDeviceCountsQueryParams"
  :headers="authHeaders"
  :requestExample="getDeviceCountsRequest"
  :responseExample="getDeviceCountsResponse"
  :statusCodes="getDeviceCountsStatusCodes"
/>

- `activated_count` 统计正式绑定的设备（包含在线和离线设备），排除系统创建的体验设备。
- `unactivated_count` 统计未使用的预注册记录，与 `GET /v1/devices?status=unactivated` 口径一致。
- 没有对应记录时返回 `0`。

## 3. 按 MAC 查询设备详情

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/devices/{mac_address}"
  method="get"
  title="按 MAC 查询设备详情"
  description="根据 MAC 地址查询设备详情，统一支持已激活（activated）和待激活（unactivated）设备，并返回设备级限时策略。"
  :parameters="getDeviceDetailPathParams"
  :headers="authHeaders"
  :requestExample="getDeviceDetailRequest"
  :responseExample="getDeviceDetailResponse"
  :statusCodes="getDeviceDetailStatusCodes"
/>

- `created_at` 优先取预注册时间；无预注册记录的已激活设备回退为 `bind_time`。
- 未配置设备级限额时，`usage_limit` 返回 `{"period_unit": 0, "seconds": 0}`；设备激活后已配置的 `usage_limit` 仍继续生效。
- 时间字段无值时统一返回空字符串 `""`。

## 4. 批量预注册设备

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/devices/preregister"
  method="post"
  title="批量预注册设备"
  description="按 MAC 地址批量预注册设备到指定智能体，单次最多支持 1000 条，支持同时配置设备级限时策略。"
  :parameters="preregisterDeviceBodyParams"
  :headers="jsonHeaders"
  :requestExample="preregisterDeviceRequest"
  :responseExample="preregisterDeviceResponse"
  :statusCodes="preregisterDeviceStatusCodes"
/>

## 5. 激活码绑定设备

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/devices/activations"
  method="post"
  title="激活码绑定设备"
  description="使用设备配网后播报的 6 位激活码，将设备激活并绑定到指定智能体。"
  :parameters="activateDeviceBodyParams"
  :headers="jsonHeaders"
  :requestExample="activateDeviceRequest"
  :responseExample="activateDeviceResponse"
  :statusCodes="activateDeviceStatusCodes"
/>

## 6. 解绑已激活设备

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/devices/{mac_address}/unbind"
  method="post"
  title="解绑已激活设备"
  description="解除已激活设备与当前账号的绑定关系（无请求体）。若存在对应预注册记录，将同步重置为待激活状态。"
  :parameters="unbindDevicePathParams"
  :headers="authHeaders"
  :requestExample="unbindDeviceRequest"
  :responseExample="unbindDeviceResponse"
  :statusCodes="unbindDeviceStatusCodes"
/>

## 7. 删除待激活预注册设备

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/devices/{mac_address}/preregister"
  method="delete"
  title="删除待激活预注册设备"
  description="根据 MAC 地址删除未激活（status = unactivated）的预注册设备记录。"
  :parameters="deletePreRegPathParams"
  :headers="authHeaders"
  :requestExample="deletePreRegRequest"
  :responseExample="deletePreRegResponse"
  :statusCodes="deletePreRegStatusCodes"
/>

## 响应字段说明

### 设备列表项（`data.devices[]`）

- **`id`**：记录唯一标识（已激活设备为设备 ID，待激活设备为预注册记录 ID）
- **`mac_address`**：设备 MAC 地址（小写冒号格式）
- **`agent_id`**：关联的智能体 ID
- **`status`**：设备状态，`activated`（已激活）或 `unactivated`（待激活）
- **`last_connected_at`**：最近连接时间（`YYYY-MM-DD HH:mm:ss`，未连接或待激活为空字符串）
- **`auto_update`**：自动更新开关（`0` 关闭、`1` 开启；待激活设备固定为 `0`）
- **`board`**：设备硬件型号
- **`alias`**：设备别名
- **`app_version`**：固件版本号
- **`debug_websocket_url`**：调试 WebSocket 地址
- **`created_at`**：创建时间（已激活为绑定时间，待激活为预注册时间）

### 设备详情（`GET /v1/devices/{mac_address}` 的 `data`）

- **`mac_address`**：设备 MAC 地址
- **`user_id`**：所属用户 ID（字符串，避免前端大整数精度丢失）
- **`agent_id`**：关联的智能体 ID
- **`status`**：`activated` 或 `unactivated`
- **`board`**：设备硬件型号（待激活为空字符串）
- **`app_version`**：固件版本号（待激活为空字符串）
- **`created_at`**：预注册时间（无预注册记录的已激活设备回退为 `bind_time`）
- **`bind_time`**：激活绑定时间（待激活为空字符串）
- **`last_connected`**：最近连接时间（未连接或待激活为空字符串）
- **`usage_limit`**：设备级使用限时对象，`period_unit`（`0` 不限、`1` 按日、`2` 按月、`3` 按年）与 `seconds`（周期内限额秒数）

## 认证说明

所有设备管理 API 均需要在请求头中携带有效的 Bearer Token 或 API-KEY：

```text
Authorization: Bearer {token}
```
