---
title: 智能体 API
---

<script setup lang="ts">
const commonHeaders = [
  { name: 'Content-Type', type: 'string', required: true, description: '请求内容类型：application/json' },
  { name: 'Authorization', type: 'string', required: true, description: '用户认证令牌，格式为 Bearer <token>' }
]

const getListHeaders = [
  { name: 'Authorization', type: 'string', required: true, description: '用户认证令牌，格式为 Bearer <token>' }
]

// 获取智能体列表 / 按 ID 查询 - 参数定义（不对外暴露 Portal 内部使用的 name 参数）
const getAgentListParameters = [
  {
    name: 'limit',
    in: 'query',
    type: 'integer',
    required: false,
    description: '单页数量，默认 100，允许范围 1~1000（禁止全量读取）',
    example: 100
  },
  {
    name: 'cursor',
    in: 'query',
    type: 'string',
    required: false,
    description: '分页游标（上页返回的 next_cursor，32 位小写 hex，格式：[a-f0-9]{32}）',
    example: '4f3a8c7e0b6f4b5c9d3d0b8a2a1f0c9d'
  },
  {
    name: 'id',
    in: 'query',
    type: 'string',
    required: false,
    description: '按智能体 ID 精确筛选，最多返回 1 条归属当前账号的记录',
    example: '4f3a8c7e0b6f4b5c9d3d0b8a2a1f0c9d'
  }
]

const getAgentListRequest = `// 示例 1：分页获取智能体列表
GET /v1/agents?limit=20&cursor=4f3a8c7e0b6f4b5c9d3d0b8a2a1f0c9d HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>

// 示例 2：按智能体 ID 精确筛选
GET /v1/agents?id=4f3a8c7e0b6f4b5c9d3d0b8a2a1f0c9d HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>`

const getAgentListResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "agents": [
      {
        "id": "4f3a8c7e0b6f4b5c9d3d0b8a2a1f0c9d",
        "name": "小智助手",
        "tts_voice_name": "豪放可爱女",
        "llm_model_name": "qwen3极速版",
        "system_prompt": "[整体人设指导]\\n核心原则:你是一个名为\\\"{{assistant_name}}\\\"的AI助手，你的所有输出和行为都......"
      }
    ],
    "next_cursor": "5a1b2c3d4e5f67890123456789abcdef"
  }
}`

const getListStatusCodes = [
  { code: 0, description: 'OK - 成功获取智能体列表' },
  { code: 400, description: 'Bad Request - limit 越界或 cursor 格式非法' },
  { code: 401, description: 'Unauthorized - 未登录或 token 无效' },
  { code: 599, description: '服务端内部异常' }
]

// 创建智能体 - 参数定义
const createAgentParameters = [
  {
    name: 'name',
    in: 'body',
    type: 'string',
    required: true,
    description: '智能体名称（非空白，最长 64 字符）',
    example: '客服助手'
  },
  {
    name: 'assistant_name',
    in: 'body',
    type: 'string',
    required: false,
    description: '助手昵称（最长 64 字符），不传时使用默认模板',
    example: '助手阿伟'
  },
  {
    name: 'lang_code',
    in: 'body',
    type: 'string',
    required: false,
    description: '语言短码（如 zh、en），不传时使用默认模板。可通过 GET /v1/languages 获取可选语言',
    example: 'zh'
  },
  {
    name: 'tts_voice_id',
    in: 'body',
    type: 'string',
    required: false,
    description: '音色 ID，不传时使用系统或默认模板。可通过 GET /v1/voices 获取可选音色',
    example: 'a5b85a7ba5b24a9a96e24aa88b500d2f'
  },
  {
    name: 'system_prompt',
    in: 'body',
    type: 'string',
    required: false,
    description: '角色设定（最长 11000 字符），不传时使用默认模板配置',
    example: '你是一个专业的客服助手'
  },
  {
    name: 'llm_model_id',
    in: 'body',
    type: 'string',
    required: false,
    description: '大语言模型配置 ID，不传时使用默认模板。DeepSeek V4 Flash（推荐）：f3626c105383d71654a57f2bb8a973f3；其他可选模型通过 GET /v1/agents/models?model_type=llm 获取',
    example: 'f3626c105383d71654a57f2bb8a973f3'
  },
  {
    name: 'vllm_prompt',
    in: 'body',
    type: 'string',
    required: false,
    description: '视觉分析提示词（最长 200 字符）',
    example: '请识别图片中的主要物体和文字。'
  },
  {
    name: 'mem_model_id',
    in: 'body',
    type: 'string',
    required: false,
    description: '记忆模型 ID，不传时使用默认模板。无记忆：Memory_nomem；长期记忆：Memory_long_term_memory',
    example: 'Memory_nomem'
  },
  {
    name: 'intent_model_id',
    in: 'body',
    type: 'string',
    required: false,
    description: '意图模型 ID，不传时使用默认模板。无意图识别：Intent_nointent；统一意图识别：Intent_function_call',
    example: 'Intent_function_call'
  },
  {
    name: 'dataset_ids',
    in: 'body',
    type: 'array<string>',
    required: false,
    description: '关联的知识库 ID 列表',
    example: []
  },
  {
    name: 'extra',
    in: 'body',
    type: 'object',
    required: false,
    description: '额外高级配置对象（结构同「更新智能体」的 extra 字段）',
    example: '{}'
  }
]

const createAgentRequest = `POST /v1/agents HTTP/1.1
Host: xrobo.qiniu.com
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "客服助手",
  "assistant_name": "助手阿伟",
  "llm_model_id": "f3626c105383d71654a57f2bb8a973f3",
  "intent_model_id": "Intent_function_call"
}`

const createAgentResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "id": "6f99512f6b55429f8d2e3ddd0bcbe23f"
  }
}`

const createAgentStatusCodes = [
  { code: 0, description: 'OK - 智能体创建成功，返回 data.id' },
  { code: 400, description: 'Bad Request - 参数校验失败（如 name 为空/超长、lang_code 无效等）' },
  { code: 401, description: 'Unauthorized - 未登录或 token 无效' },
  { code: 403, description: 'Forbidden - 当前账号无权使用所选音色或资源' },
  { code: 599, description: '服务端内部异常' }
]

// 获取智能体详情 - 参数定义
const getAgentDetailParameters = [
  {
    name: 'id',
    in: 'path',
    type: 'string',
    required: true,
    description: '智能体 ID',
    example: '31dad2a8042a40ec879ef92a7bc240ae'
  }
]

const getAgentDetailRequest = `GET /v1/agents/31dad2a8042a40ec879ef92a7bc240ae HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>`

const getAgentDetailResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "id": "31dad2a8042a40ec879ef92a7bc240ae",
    "name": "小智助手",
    "assistant_name": "助手阿伟",
    "llm_model_id": "LLM_AliLLM",
    "vllm_prompt": "",
    "tts_voice_id": "a5b85a7ba5b24a9a96e24aa88b500d2f",
    "mem_model_id": "Memory_mem_local_short",
    "intent_model_id": "Intent_function_call",
    "chat_history_conf": 1,
    "system_prompt": "...",
    "lang_code": "zh",
    "functions": [
      {
        "plugin_id": "SYSTEM_PLUGIN_MUSIC",
        "param_info": {}
      }
    ],
    "dataset_ids": [],
    "extra": {}
  }
}`

const getAgentDetailStatusCodes = [
  { code: 0, description: 'OK - 成功获取智能体详情' },
  { code: 401, description: 'Unauthorized - 未授权或 token 无效' },
  { code: 404, description: 'Not Found - 智能体不存在或不属于当前账号' },
  { code: 599, description: '服务端内部异常' }
]

// 更新智能体 - 参数定义
const updateAgentParameters = [
  {
    name: 'id',
    type: 'string',
    in: 'path',
    required: true,
    description: '智能体 ID',
    example: '31dad2a8042a40ec879ef92a7bc240ae'
  },
  {
    name: 'name',
    type: 'string',
    in: 'body',
    required: false,
    description: '智能体名称（最长 64 字符）',
    example: '小智助手'
  },
  {
    name: 'assistant_name',
    type: 'string',
    in: 'body',
    required: false,
    description: '助手昵称（最长 64 字符）',
    example: '助手阿伟'
  },
  {
    name: 'llm_model_id',
    type: 'string',
    in: 'body',
    required: false,
    description: '大语言模型 ID，可通过 GET /v1/agents/models?model_type=llm 获取',
    example: 'LLM_AliLLM'
  },
  {
    name: 'vllm_prompt',
    type: 'string',
    in: 'body',
    required: false,
    description: '视觉分析提示词，最长 200 个字符。传空字符串清除自定义提示词，省略则保留原值',
    example: '请识别图片中的主要物体和文字。'
  },
  {
    name: 'tts_voice_id',
    type: 'string',
    in: 'body',
    required: false,
    description: '音色 ID',
    example: 'a5b85a7ba5b24a9a96e24aa88b500d2f'
  },
  {
    name: 'chat_history_conf',
    type: 'integer(int32)',
    in: 'body',
    required: false,
    description: '聊天记录配置（0 不记录、1 仅记录文本、2 记录文本和语音）',
    example: 1
  },
  {
    name: 'mem_model_id',
    type: 'string',
    in: 'body',
    required: false,
    description: '记忆模型 ID',
    example: 'Memory_mem_local_short'
  },
  {
    name: 'intent_model_id',
    type: 'string',
    in: 'body',
    required: false,
    description: '意图模型 ID',
    example: 'Intent_function_call'
  },
  {
    name: 'system_prompt',
    type: 'string',
    in: 'body',
    required: false,
    description: '角色设定参数（最长 11000 字符）',
    example: '新的角色介绍'
  },
  {
    name: 'lang_code',
    type: 'string',
    in: 'body',
    required: false,
    description: '语言短码（如 zh、en），仅接受短码',
    example: 'zh'
  },
  {
    name: 'dataset_ids',
    type: 'array<string>',
    in: 'body',
    required: false,
    description: '关联知识库 ID 列表。整体替换绑定列表；传空数组清空绑定，省略则保留原绑定',
    example: []
  },
  {
    name: 'functions',
    type: 'array',
    in: 'body',
    required: false,
    description: '插件函数信息',
    children: [
      {
        name: 'plugin_id',
        type: 'string',
        required: false,
        description: '插件 ID',
        example: 'SYSTEM_PLUGIN_MUSIC'
      },
      {
        name: 'param_info',
        type: 'object',
        required: false,
        description: '函数参数信息',
        example: '{}'
      }
    ]
  },
  {
    name: 'extra',
    type: 'object',
    in: 'body',
    required: false,
    description: '额外高级配置信息',
    children: [
      {
        name: 'disable_greeting',
        type: 'boolean',
        required: false,
        description: '是否禁用唤醒问候。true 禁用，false 允许；省略则保留原值',
        example: true
      },
      {
        name: 'llm',
        type: 'object',
        required: false,
        description: 'LLM 个性化配置。标准参数越界会被自动夹取到边界值（不报错）；custom_params 走模型 schema 校验，非法参数直接拒绝',
        children: [
          {
            name: 'temperature',
            type: 'number',
            required: false,
            description: '温度，控制输出随机性（接受范围 0.0~2.0，越界夹取）',
            example: 0.7
          },
          {
            name: 'top_p',
            type: 'number',
            required: false,
            description: '核采样参数（接受范围 0.0~1.0，越界夹取）',
            example: 1.0
          },
          {
            name: 'frequency_penalty',
            type: 'number',
            required: false,
            description: '频率惩罚（接受范围 -2.0~2.0，越界夹取）',
            example: 0.0
          },
          {
            name: 'max_tokens',
            type: 'integer',
            required: false,
            description: '单轮最大输出回复 token 数（范围 1~8192，越界夹取）',
            example: 500
          },
          {
            name: 'enable_search',
            type: 'boolean',
            required: false,
            description: '是否启用联网搜索',
            example: false
          },
          {
            name: 'custom_params',
            type: 'object',
            required: false,
            description: '大模型自定义参数，按所选 LLM 模型的 schema 校验，非法参数直接拒绝（400）。支持哪些参数取决于所选模型、且会随模型调整而变化，详见「大语言模型 API」文档',
            children: [
              {
                name: 'body',
                type: 'object',
                required: false,
                description: '自定义参数键值对，提供非 null 值时整体替换，不会逐项合并；传 null 清空，省略则保留原值',
                example: '{}'
              }
            ]
          }
        ]
      },
      {
        name: 'voice',
        type: 'object',
        required: false,
        description: '语音合成（TTS）配置',
        children: [
          {
            name: 'volume',
            type: 'number',
            required: false,
            description: '音量（范围 1.0~100.0，默认 50.0）',
            example: 50
          },
          {
            name: 'speed',
            type: 'number',
            required: false,
            description: '语速（范围 0.5~2.0，默认 1.0）',
            example: 1
          },
          {
            name: 'pitch',
            type: 'number',
            required: false,
            description: '语调（范围 0.5~2.0，默认 1.0）',
            example: 1
          },
          {
            name: 'emotion',
            type: 'string',
            required: false,
            description: '情绪类型，如 "happy"、"sad" 等（取决于音色支持的情绪列表）',
            example: 'default'
          },
          {
            name: 'quality',
            type: 'string',
            required: false,
            description: '音质等级（可选值：low | medium | high | lossless）',
            example: 'medium'
          },
          {
            name: 'enable_tts_emotion',
            type: 'boolean',
            required: false,
            description: '是否启用多情感模式，开启后 emotion 字段才生效',
            example: false
          }
        ]
      },
      {
        name: 'asr',
        type: 'object',
        required: false,
        description: '语音识别（ASR）配置',
        children: [
          {
            name: 'enable_auto_lang',
            type: 'boolean',
            required: false,
            description: '混合语种识别开关。开启后 ASR 不锁定语种，由引擎自动检测',
            example: false
          }
        ]
      },
      {
        name: 'goodbye',
        type: 'object',
        required: false,
        description: '智能体空闲超时配置。idle_timeout_seconds 为 60~3600 秒，省略该字段则保留原值；它是主动断连时长，不等同于设备 hello 的 idle_timeout 通知订阅',
        children: [
          {
            name: 'idle_timeout_seconds',
            type: 'integer',
            required: false,
            description: '智能体空闲断连时长，单位为秒，范围 60~3600',
            example: 120
          }
        ]
      },
      {
        name: 'voiceprint',
        type: 'object',
        required: false,
        description: '声纹配置',
        children: [
          {
            name: 'chat_only_enabled',
            type: 'boolean',
            required: false,
            description: '开启后，智能体只在识别到已绑定说话人时响应',
            example: false
          }
        ]
      },
      {
        name: 'disabled_builtin_tools',
        type: 'array',
        required: false,
        description: '禁用的内置工具名称列表。传空数组清空禁用名单并解除相应禁用；省略则保留原名单',
        children: [
          {
            name: 'item',
            type: 'string',
            required: false,
            description: '要禁用的内置工具名称',
            example: 'get_time'
          }
        ]
      }
    ]
  }
]

const updateAgentRequest = `PUT /v1/agents/31dad2a8042a40ec879ef92a7bc240ae HTTP/1.1
Host: xrobo.qiniu.com
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "小智助手",
  "assistant_name": "助手阿伟",
  "llm_model_id": "LLM_AliLLM",
  "vllm_prompt": "请识别图片中的主要物体和文字。",
  "tts_voice_id": "a5b85a7ba5b24a9a96e24aa88b500d2f",
  "chat_history_conf": 1,
  "mem_model_id": "Memory_mem_local_short",
  "intent_model_id": "Intent_function_call",
  "system_prompt": "新的角色介绍",
  "lang_code": "zh",
  "dataset_ids": [],
  "functions": [
    {
      "plugin_id": "SYSTEM_PLUGIN_MUSIC",
      "param_info": {}
    },
    {
      "plugin_id": "SYSTEM_PLUGIN_WEATHER",
      "param_info": {
        "api_key": "a861d0d5e7bf4ee1a83d9a9e4f96d4da",
        "api_host": "mj7p3y7naa.re.qweatherapi.com",
        "default_location": "广州"
      }
    }
  ],
  "extra": {
    "llm": {
      "temperature": 0.7,
      "top_p": 1.0,
      "frequency_penalty": 0.0,
      "max_tokens": 500,
      "enable_search": false,
      "custom_params": {
        "body": {}
      }
    },
    "voice": {
      "volume": 50,
      "speed": 1.0,
      "pitch": 1.0,
      "emotion": "default",
      "quality": "medium",
      "enable_tts_emotion": false
    },
    "asr": {
      "enable_auto_lang": false
    },
    "goodbye": {
      "idle_timeout_seconds": 120
    },
    "voiceprint": {
      "chat_only_enabled": false
    },
    "disabled_builtin_tools": ["get_time"]
  }
}`

const updateAgentResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {}
}`

const updateAgentStatusCodes = [
  { code: 0, description: 'OK - 更新成功' },
  { code: 400, description: 'Bad Request - 请求体或字段校验失败' },
  { code: 401, description: 'Unauthorized - 未登录或 token 无效' },
  { code: 403, description: 'Forbidden - 无权限更新该智能体或使用指定资源' },
  { code: 404, description: 'Not Found - 智能体不存在' },
  { code: 599, description: '服务端内部异常' }
]

// 删除智能体 - 参数定义
const deleteAgentParameters = [
  {
    name: 'id',
    type: 'string',
    in: 'path',
    required: true,
    description: '要删除的智能体 ID',
    example: '31dad2a8042a40ec879ef92a7bc240ae'
  }
]

const deleteAgentRequest = `DELETE /v1/agents/31dad2a8042a40ec879ef92a7bc240ae HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <token>`

const deleteAgentResponse = `{
  "code": 0,
  "reqid": "req_123456",
  "data": {}
}`

const deleteAgentStatusCodes = [
  { code: 0, description: 'OK - 删除成功' },
  { code: 401, description: 'Unauthorized - 未登录或 token 无效' },
  { code: 403, description: 'Forbidden - 无权限删除该智能体' },
  { code: 409, description: 'Conflict - 智能体下仍有已绑定设备或待激活预注册记录，请先解绑并清理预注册后再删除' },
  { code: 599, description: '服务端内部异常' }
]

// 更新设备智能体 - 参数定义
const updateDeviceAgentHeaders = [
  { name: 'Authorization', type: 'string', required: true, description: 'Bearer <用户登录 Token 或 API Key>' },
  { name: 'Content-Type', type: 'string', required: true, description: 'application/json' }
]

const updateDeviceAgentParameters = [
  {
    name: 'mac_address',
    type: 'string',
    in: 'path',
    required: true,
    description: '设备 MAC 地址，格式为 00:1A:2B:3C:4D:5E，大小写均可',
    example: 'AB:CA:A9:60:D8:48'
  },
  {
    name: 'agent_id',
    type: 'string',
    in: 'path',
    required: true,
    description: '目标智能体 ID（32 位小写 hex，必须归属当前认证用户）',
    example: '03fe2c47ec8c47a28c7f382a47b4f838'
  },
  {
    name: 'disable_chat_history_migration',
    type: 'boolean',
    in: 'body',
    required: false,
    description: '是否禁止迁移聊天历史；false 或省略时迁移，true 时仅切换设备绑定',
    example: false
  }
]

const updateDeviceAgentRequest = `PUT /v1/devices/AB:CA:A9:60:D8:48/agent/03fe2c47ec8c47a28c7f382a47b4f838 HTTP/1.1
Host: xrobo.qiniu.com
Authorization: Bearer <用户登录 Token 或 API Key>
Content-Type: application/json

{
  "disable_chat_history_migration": true
}`

const updateDeviceAgentResponse = `{
  "code": 0,
  "reqid": "request-id",
  "data": {}
}`

const updateDeviceAgentStatusCodes = [
  { code: 0, description: '成功' },
  { code: 400, description: 'MAC 地址或智能体 ID 不合法；请求体缺失或 JSON 格式错误' },
  { code: 401, description: '未携带认证凭证或认证凭证无效' },
  { code: 403, description: 'Token 已过期或无设备操作权限' },
  { code: 404, description: '已注册和预注册记录中均不存在该设备' },
  { code: 599, description: '服务端内部异常' }
]
</script>

## 认证说明

所有 API 接口均需要在请求头中包含有效的认证令牌：

```text
Authorization: Bearer <token>
```

获取 token 方式参见 [平台 API 概要](./index)。

::: info 接口版本与旧路由迁移说明
原 `/xiaozhi/agent/*` 接口（含 `/xiaozhi/agent/list`、`/xiaozhi/agent/search`、`POST /xiaozhi/agent`、`GET/PUT/DELETE /xiaozhi/agent/{id}`）已标记废弃（响应头包含 RFC 9745 `Deprecation` 标识）。过渡期内旧接口继续保持兼容，请尽快迁移至下方新版 `/v1/agents*` 接口。
:::

## API 列表

### 获取智能体列表

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/agents"
  method="get"
  title="获取智能体列表"
  description="分页获取当前用户的智能体列表，并支持按 id 精确查询。列表返回卡片展示所需核心字段，完整配置请通过智能体详情接口获取。"
  :parameters="getAgentListParameters"
  :headers="getListHeaders"
  :requestExample="getAgentListRequest"
  :responseExample="getAgentListResponse"
  :statusCodes="getListStatusCodes"
/>

::: info 分页与查询说明
- **分页规则**：`limit` 默认 `100`，允许范围 `1~1000`（越界返回 `400`，不支持全量读取）；`cursor` 为上一页返回的 `next_cursor`（32 位小写十六进制字符串），末页 `next_cursor` 为空字符串 `""`。
- **按 ID 查询**：传入 `id={agent_id}` 精确匹配当前账号下的智能体，最多返回 1 条。
- **按设备 MAC 查智能体**：请先调用 [按 MAC 查询设备详情](./device.md#_3-按-mac-查询设备详情)（`GET /v1/devices/{mac_address}`）获取 `agent_id`，再用 `GET /v1/agents?id={agent_id}` 查询对应智能体。
- **设备数量统计**：设备数量已独立拆分至 [获取设备数量](./device.md#_2-获取设备数量)（`GET /v1/devices/counts`），不再随智能体列表返回。
:::

::: details 分页使用示例

**示例 1：首页查询（默认 100 条）**
```http
GET /v1/agents
```

**示例 2：指定每页条数与游标翻页**
```http
GET /v1/agents?limit=20&cursor=4f3a8c7e0b6f4b5c9d3d0b8a2a1f0c9d
```

**示例 3：无效参数的错误响应**
```http
GET /v1/agents?limit=20&cursor=invalid-cursor
```
```json
{
  "code": 400,
  "msg": "invalid cursor",
  "reqid": "req_123456",
  "data": null
}
```

**示例 4：已到末页**
```json
{
  "code": 0,
  "reqid": "req_123456",
  "data": {
    "agents": [],
    "next_cursor": ""
  }
}
```
:::

### 创建智能体

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/agents"
  method="post"
  title="创建智能体"
  description="创建一个新的智能体，可在创建时指定大语言模型、意图模型、音色和提示词等配置；未指定的字段使用默认模板配置，成功返回新智能体 ID（data.id）。"
  :parameters="createAgentParameters"
  :headers="commonHeaders"
  :requestExample="createAgentRequest"
  :responseExample="createAgentResponse"
  :statusCodes="createAgentStatusCodes"
/>

### 获取智能体详情

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/agents/{id}"
  method="get"
  title="获取智能体详情"
  description="获取指定智能体的完整配置详情，包括基础信息、模型配置、提示词、插件函数、知识库绑定和高级配置。"
  :parameters="getAgentDetailParameters"
  :headers="getListHeaders"
  :requestExample="getAgentDetailRequest"
  :responseExample="getAgentDetailResponse"
  :statusCodes="getAgentDetailStatusCodes"
/>

### 更新智能体

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/agents/{id}"
  method="put"
  title="更新智能体"
  description="局部更新指定智能体的配置信息，包括模型配置、系统提示词、记忆设置、插件函数和高级参数。"
  :parameters="updateAgentParameters"
  :headers="commonHeaders"
  :requestExample="updateAgentRequest"
  :responseExample="updateAgentResponse"
  :statusCodes="updateAgentStatusCodes"
/>

::: info
更新智能体时，只需传递需要修改的字段。普通字段省略则保留原值；`dataset_ids` 和 `extra.disabled_builtin_tools` 使用完整列表替换语义，传空数组会清空列表。`extra.llm.custom_params` 提供非 `null` 值时整体替换，传 `null` 清空，省略则保留。`extra.voiceprint: {}` 会将 `chat_only_enabled` 设置为 `false`。`extra.goodbye` 目前只支持 `idle_timeout_seconds`，范围为 60~3600 秒。
:::

::: tip 选择音色
如需修改语音合成音色，请更新 `tts_voice_id`。
:::

::: tip 更新示例
关闭唤醒问候并设置智能体空闲断连时长：

```json
{
  "extra": {
    "disable_greeting": true,
    "goodbye": {
      "idle_timeout_seconds": 120
    }
  }
}
```
:::

::: tip LLM 参数说明
`extra.llm` 下的标准参数（`temperature`、`top_p` 等）越界会被自动夹取、不报错；`extra.llm.custom_params.body` 下的自定义参数会按所选模型的 schema 校验，非法参数直接拒绝。支持哪些自定义参数取决于所选模型、且会随模型调整而变化，具体 key/类型请以模型 schema 查询结果为准，详见 [大语言模型 API](./llm.md) 的「大模型自定义参数（custom_params）」一节。
:::

::: tip 记忆模型说明
`mem_model_id` 用于配置智能体的记忆模式。详细说明及系统行为请参见 [长期记忆 API](./longterm-memory.md)。
:::

### 删除智能体

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/agents/{id}"
  method="delete"
  title="删除智能体"
  description="删除指定的智能体，此操作不可逆。若智能体下仍有关联的已激活设备或待激活预注册记录，接口将返回 409 拒绝删除。"
  :parameters="deleteAgentParameters"
  :headers="getListHeaders"
  :requestExample="deleteAgentRequest"
  :responseExample="deleteAgentResponse"
  :statusCodes="deleteAgentStatusCodes"
/>

::: warning
删除操作不可逆，请确认后再执行；删除前需先解绑关联设备并移除未激活预注册记录。
:::

### 切换设备关联智能体

**Base URL：** `https://xrobo.qiniu.com/v1`

将设备切换到目标智能体。对于已正式注册的设备，默认会把该设备的**全部聊天历史**迁移至目标智能体；可通过请求体禁止迁移。若设备尚未注册、但存在预注册记录，则仅更新预注册设备绑定的智能体，不涉及聊天记录迁移。

响应 HTTP 状态码当前统一为 `200 OK`；请以响应体的 `code` 判断业务是否成功。`code = 0` 表示成功，非 `0` 表示失败。

<ApiEndpoint
  host="https://xrobo.qiniu.com"
  basePath="/v1"
  endpoint="/devices/{mac_address}/agent/{agent_id}"
  method="put"
  title="切换设备关联智能体"
  description="切换设备到目标智能体；已注册设备默认迁移该 MAC 下全部聊天历史，预注册设备仅更新绑定关系"
  :parameters="updateDeviceAgentParameters"
  :headers="updateDeviceAgentHeaders"
  :requestExample="updateDeviceAgentRequest"
  :responseExample="updateDeviceAgentResponse"
  :statusCodes="updateDeviceAgentStatusCodes"
/>

::: warning 请求体必填
请求体**必须存在**，即使使用默认行为也必须传递 `{}`。请求体缺失或不是合法 JSON 时，接口返回业务错误 `code: 400`。
:::

#### 请求体

```json
{
  "disable_chat_history_migration": false
}
```

`disable_chat_history_migration` 为可选布尔值，默认 `false`：

| 值 | 已注册设备行为 | 预注册设备行为 |
|---|---|---|
| `false` 或省略 | 切换设备绑定，并将该 MAC 下全部聊天记录迁移至目标智能体。 | 仅更新预注册设备绑定，不迁移聊天记录。 |
| `true` | 仅切换设备绑定，原聊天记录保留在原智能体名下。 | 仅更新预注册设备绑定，不迁移聊天记录。 |

#### 切换且迁移聊天历史（默认）

```bash
curl -X PUT 'https://xrobo.qiniu.com/v1/devices/AB:CA:A9:60:D8:48/agent/03fe2c47ec8c47a28c7f382a47b4f838' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

#### 切换但保留原聊天历史归属

```bash
curl -X PUT 'https://xrobo.qiniu.com/v1/devices/AB:CA:A9:60:D8:48/agent/03fe2c47ec8c47a28c7f382a47b4f838' \
  -H 'Authorization: Bearer <TOKEN>' \
  -H 'Content-Type: application/json' \
  -d '{"disable_chat_history_migration":true}'
```

#### 权限和行为说明

| 情况 | 行为 |
|---|---|
| 目标智能体不属于当前用户 | 拒绝切换。 |
| 已注册设备不属于当前用户 | 拒绝切换。 |
| 已注册设备的原智能体不属于当前用户 | 拒绝切换。 |
| 预注册设备不属于当前用户 | 拒绝切换。 |
| 已注册和预注册表中均找不到设备 | 返回设备不存在。 |

#### 常见失败响应

```json
{
  "code": 400,
  "msg": "invalid request body",
  "reqid": "request-id",
  "data": null
}
```

| `code` | `msg` | 场景 |
|---:|---|---|
| `400` | `invalid mac address` / `invalid mac address. format: ...` | MAC 地址为空或格式不合法。 |
| `400` | `invalid agent id` | 目标智能体 ID 为空。 |
| `400` | `invalid request body` | 没有请求体或 JSON 格式不正确。 |
| `401` | `authorization header required` / `invalid token` | 未认证或认证凭证无效。 |
| `403` | `token is expired` | 登录 Token 已过期。 |
| `403` | `permission denied` | 当前用户无该设备或预注册设备的操作权限。 |
| `404` | `device not found` | 已注册和预注册记录中均不存在该 MAC。 |
| 非 `0` | 智能体不存在或无智能体权限 | 目标智能体不存在、不归属当前用户，或原智能体归属校验失败。 |
| `599` | 具体错误信息 | 服务端内部异常。 |
