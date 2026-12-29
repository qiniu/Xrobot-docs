---
title: 平台API
---

<script setup>
import { Chapters } from "../../.vitepress/theme/constrants/route";

const chapter_root = Chapters.xrobot_api;
</script>

## API基本信息

**Base URL**: `https://xrobo.qiniu.com`

**认证方式**: Bearer Token/API-KEY

1. 所有API接口都需要有效的认证令牌
2. 开放API推荐使用 API-KEY，认证格式为 `Bearer <api_key>`

    `<api_key>` 在[灵矽AI控制台](https://xrobo.qiniu.com/#/api-key-management)创建。


### 通用响应格式

平台 API 默认返回 HTTP `200 OK`，业务状态通过响应体中的 `code` 字段传达（个别接口另有说明时以具体接口文档为准）：

```json
{
  "code": 0,           // 0 表示成功，非 0 表示失败
  "reqid": "req_xxx",  // 请求链路 ID
  "data": {}           // 响应数据，无数据时为 {} 或 null
}
```

失败响应会返回非 `0` 的业务 `code` 与错误信息 `msg`：

```json
{
  "code": 400,
  "msg": "invalid request body",
  "reqid": "req_xxx",
  "data": null
}
```

### 常见错误码

- `0`：操作成功
- `400`：请求参数不合法
- `401`：未登录或认证令牌无效/过期
- `403`：无权限操作目标资源
- `404`：目标资源不存在或不属于当前账号
- `409`：资源状态冲突（如设备已激活、智能体下仍有关联设备）
- `599`：服务端内部异常

::: info 旧版接口迁移与废弃说明
原 `/xiaozhi/agent/*`、`/xiaozhi/device/*`、`/v1/pre-register/*`、`/v1/device/tools*`、`GET /v1/agents/models/{model_type}` 及 `.../attention_values*` 等旧路径已废弃，计划于 **2027-03-31** 下线。过渡期内旧路由继续保持兼容（响应头携带 `Deprecation` 标识），请按各模块文档尽快迁移至新版 `/v1` 接口。
:::

<ChapterContents :chapter=chapter_root />
