---
title: 设备工具描述API
---

<script setup>
const deviceToolHeaders = [
  {
    name: 'Authorization',
    type: 'string',
    required: true,
    description: 'Bearer token认证',
    example: 'Bearer your_token_here'
  }
]

const deviceToolWriteHeaders = [
  ...deviceToolHeaders,
  {
    name: 'Content-Type',
    type: 'string',
    required: true,
    description: '请求内容类型',
    example: 'application/json'
  }
]

const deviceToolIdPathParams = [
  {
    name: 'id',
    type: 'string',
    required: true,
    in: 'path',
    description: '设备工具描述配置ID，由查询、新增或更新接口返回',
    example: '9f4b1d7c2e8a4f5b9c0d1e2f3a4b5c6d'
  }
]

const deviceToolBodyParams = [
  {
    name: 'name',
    type: 'string',
    required: true,
    in: 'body',
    description: '设备工具名称',
    example: 'self.audio_speaker.set_volume'
  },
  {
    name: 'desc',
    type: 'string',
    required: false,
    in: 'body',
    description: '自定义工具描述，最长200个字符。与 pre_prompt_texts 至少提供一项，也可以同时提供',
    example: '设置音量。'
  },
  {
    name: 'pre_prompt_texts',
    type: 'object',
    required: false,
    in: 'body',
    description: '按语言代码映射前置提示词数组。与 desc 至少提供一项；每种语言最多10条，单条最长200个字符',
    example: '{ "zh-CN": ["请使用简洁的中文回答。"] }'
  }
]

const listDeviceToolsResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "tools": [
      {
        "id": "9f4b1d7c2e8a4f5b9c0d1e2f3a4b5c6d",
        "name": "self.audio_speaker.set_volume",
        "desc": "设置音量。",
        "pre_prompt_texts": {
          "zh-CN": ["请使用简洁的中文回答。"]
        }
      }
    ]
  }
}`

const createDeviceToolRequest = `{
  "name": "self.audio_speaker.set_volume",
  "desc": "设置音量。",
  "pre_prompt_texts": {
    "zh-CN": ["请使用简洁的中文回答。"]
  }
}`

const createDeviceToolResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "id": "9f4b1d7c2e8a4f5b9c0d1e2f3a4b5c6d",
    "name": "self.audio_speaker.set_volume",
    "desc": "设置音量。",
    "pre_prompt_texts": {
      "zh-CN": ["请使用简洁的中文回答。"]
    }
  }
}`

const updateDeviceToolRequest = `{
  "name": "self.audio_speaker.set_volume",
  "desc": "设置音量。",
  "pre_prompt_texts": {
    "zh-CN": ["请使用简洁的中文回答。"]
  }
}`

const updateDeviceToolResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "id": "9f4b1d7c2e8a4f5b9c0d1e2f3a4b5c6d",
    "name": "self.audio_speaker.set_volume",
    "desc": "设置音量。",
    "pre_prompt_texts": {
      "zh-CN": ["请使用简洁的中文回答。"]
    }
  }
}`

const deleteDeviceToolResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": null
}`

const listDeviceToolsStatusCodes = [
  { code: 0, description: '查询成功' },
  { code: 401, description: '未授权，token 无效或已过期' },
  { code: 599, description: '服务端内部异常' }
]

const createDeviceToolStatusCodes = [
  { code: 0, description: '新增成功' },
  { code: 400, description: '请求参数错误' },
  { code: 401, description: '未授权，token 无效或已过期' },
  { code: 614, description: '同一用户已配置相同工具名称' },
  { code: 599, description: '服务端内部异常' }
]

const updateDeviceToolStatusCodes = [
  { code: 0, description: '更新成功' },
  { code: 400, description: '请求参数错误' },
  { code: 401, description: '未授权，token 无效或已过期' },
  { code: 612, description: '配置不存在，或配置不属于当前用户' },
  { code: 614, description: '同一用户已配置相同工具名称' },
  { code: 599, description: '服务端内部异常' }
]

const deleteDeviceToolStatusCodes = [
  { code: 0, description: '删除成功' },
  { code: 400, description: '请求参数错误' },
  { code: 401, description: '未授权，token 无效或已过期' },
  { code: 612, description: '配置不存在，或配置不属于当前用户' },
  { code: 599, description: '服务端内部异常' }
]
</script>

设备工具描述API用于管理并自定义当前用户的设备工具描述。

::: warning 更新语义
`desc` 和 `pre_prompt_texts` 至少提供一项。更新接口会用请求中的两个字段整体替换已有值；字段缺省或传空值都会写入空值。若要保留已有前置提示词，请在更新请求中携带原配置。
:::

`pre_prompt_texts` 是语言代码到提示词数组的映射。语言代码必须与系统语言表中的代码完全匹配；每种语言最多10条提示词，普通用户的描述和单条提示词最长200个字符。

::: info 接口版本与旧路由迁移说明
原 `/v1/device/tools*` 路径已废弃，计划于 **2027-03-31** 下线。过渡期内继续保持兼容（响应头携带 `Deprecation` 标识），请尽快迁移至下方新版 `/v1/device-tools*` 接口。
:::

::: tip 使用说明
不同设备支持的工具可能不同，请填写设备实际上报的工具名称。
:::

## 1. 查询设备工具描述

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/device-tools"
  method="get"
  title="查询设备工具描述"
  description="获取当前用户已配置的设备工具描述列表。"
  :headers="deviceToolHeaders"
  :responseExample="listDeviceToolsResponse"
  :statusCodes="listDeviceToolsStatusCodes"
/>

## 2. 新增设备工具描述

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/device-tools"
  method="post"
  title="新增设备工具描述"
  :parameters="deviceToolBodyParams"
  :headers="deviceToolWriteHeaders"
  :requestExample="createDeviceToolRequest"
  :responseExample="createDeviceToolResponse"
  :statusCodes="createDeviceToolStatusCodes"
/>

## 3. 更新设备工具描述

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/device-tools/{id}"
  method="put"
  title="更新设备工具描述"
  :parameters="[...deviceToolIdPathParams, ...deviceToolBodyParams]"
  :headers="deviceToolWriteHeaders"
  :requestExample="updateDeviceToolRequest"
  :responseExample="updateDeviceToolResponse"
  :statusCodes="updateDeviceToolStatusCodes"
/>

## 4. 删除设备工具描述

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/device-tools/{id}"
  method="delete"
  title="删除设备工具描述"
  :parameters="deviceToolIdPathParams"
  :headers="deviceToolHeaders"
  :responseExample="deleteDeviceToolResponse"
  :statusCodes="deleteDeviceToolStatusCodes"
/>
