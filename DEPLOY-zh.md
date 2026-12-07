# 中文版部署说明（zh-cn 分支）

基于上游 `main`（0.9.x，已接入 next-intl）增加简体中文语言包。

## 改动
- `servers/nextjs/messages/zh.json`：674 条核心文案，未覆盖部分自动回落英文
- `servers/nextjs/i18n/config.ts`：注册 `zh`
- `servers/nextjs/i18n/messages.ts`：载入 zh 语言包
- `servers/nextjs/package-lock.json`：上游 main 的 lock 与 package.json 不同步，`npm ci` 会失败，此处已重新生成

## 部署必需
| 项 | 值 |
|---|---|
| 端口 | 80 |
| 内存 | ≥ 2 GB（Next + FastAPI + nginx 同容器） |
| 持久卷 | `/app_data`（账号、配置、生成的 pptx） |
| 构建 | 仓库自带 Dockerfile，`docker build` 直接可用 |

## 环境变量（原型 / 演示，接 OpenRouter）
```
LLM=openrouter
OPENROUTER_API_KEY=sk-or-xxx
OPENROUTER_MODEL=qwen/qwen3.8-27b
OPENROUTER_ZDR=true
OPENROUTER_DATA_COLLECTION=deny
PRESENTON_COMMUNITY_ENABLED=false
DISABLE_ANONYMOUS_TRACKING=true
DISABLE_IMAGE_GENERATION=true
```

## 切内网（同一镜像，只换三行）
```
LLM=custom
CUSTOM_LLM_URL=http://<内网模型服务>:8000/v1
CUSTOM_MODEL=Qwen3.8-27B
```

## 中英文切换
- 浏览器 Accept-Language 为中文时默认中文
- 界面语言在 设置 → 语言 里切换，也可用 `NEXT_LOCALE=zh` cookie
