# 公众号和小红书数据分析看板

这是一个面向内容复盘的本地数据分析看板，用来把公众号和小红书导出的运营数据整理成可视化图表，并结合大模型生成内容分析建议。

项目适合用来回答这些问题：

- 哪些文章或笔记的阅读量、观看量更高？
- 哪些内容带来了更多分享、关注、点赞、评论和收藏？
- 标题类型和数据表现之间有什么关系？
- 下一篇文章可以写什么主题、怎么起标题、封面图怎么设计、写作思路怎么展开？
- 公众号文章的阅读完成率表现，是否和正文篇幅、结构、配图、标题承诺有关？

## 主要作用

看板支持导入公众号和小红书的数据明细文件，导入后会自动识别平台字段，并生成对应的数据看板。

目前主要包含：

- 基础指标：内容数、总阅读人数/观看量、平均阅读人数/观看量、最高阅读人数/观看量、分享量、阅读后关注等。
- 排行榜：阅读量/观看量 Top10、分享次数 Top10、阅读完成率 Top10。
- 趋势图：按发布时间查看阅读、点赞、收藏、评论、分享等指标变化。
- 原始数据表：展示导入后的明细数据，并支持按字段排序。
- 跨平台写作建议：综合公众号和小红书表现，给下一篇文章提供选题和写作参考。

## AI 能力

项目通过 OpenRouter 调用大模型，当前 AI 能力主要有三类。

### 标题类型分析

将文章或笔记标题归类为 3-5 个标题类型，并结合阅读量/观看量判断哪些标题方向表现更好。

模型会参考：

- 标题文本
- 阅读人数或观看量
- 标题类型聚合后的内容数量和总阅读/观看表现

### 下一篇文章写作建议

根据公众号和小红书的综合数据表现，生成下一篇文章的参考建议。

建议依据包括：

- 公众号和小红书的总阅读量/观看量
- 公众号阅读完成率
- 小红书观看时长
- 公众号阅读后关注人数
- 小红书点赞量、评论量、收藏量、转发量

输出内容包括：

- 主题：给出建议写作主题，并说明为什么这个方向值得继续写。
- 标题：给出 1-3 个标题，并说明每个标题的命名依据。
- 封面图：说明封面图适合使用什么画面、元素和视觉重点。
- 写作思路：说明先写什么、再写什么、从哪些方面展开，重点是什么。这里是给作者灵感，不是强制大纲。

### 阅读完成率分析

公众号数据中如果包含文章 URL，看板可以读取文章正文，再让大模型对阅读完成率前 5 和后 5 的文章进行对比分析。

模型会参考：

- 标题
- 正文内容
- 正文字数
- 图片数量
- 阅读完成率
- 阅读、分享、点赞、收藏、评论等指标

这个能力用于判断高完成率和低完成率文章在开头、结构、篇幅、配图、标题和正文匹配度上的差异。

## 大模型接入要求

项目默认使用 OpenRouter 作为大模型接口代理，前端请求会通过 Vite dev server 代理转发，避免在浏览器里直接暴露上游接口地址。

接入大模型需要满足：

- 有可用的 OpenRouter API Key。
- 本地 `.env.local` 中配置了对应密钥。
- `public/ai-model-config.json` 中的 `apiKeyEnvName` 与 `.env.local` 中的变量名一致。
- 当前模型支持 OpenAI Chat Completions 兼容格式。
- 模型需要能稳定返回 `choices[0].message.content`，否则页面会提示 AI 没有返回正式答案。

当前配置文件位置：

- `public/ai-model-config.json`：模型、请求路径、上游地址、超时时间等配置。
- `.env.local`：本地 API Key 配置，不建议提交到代码仓库。

示例 `.env.local`：

```env
OPENROUTER_API_KEY=你的 OpenRouter API Key
```

示例 `public/ai-model-config.json`：

```json
{
  "provider": "OpenRouter",
  "requestPath": "/api/openrouter/chat/completions",
  "upstreamBaseUrl": "https://openrouter.ai/api/v1",
  "apiKeyEnvName": "OPENROUTER_API_KEY",
  "model": "tencent/hy3-preview:free",
  "requestTimeoutMs": 90000,
  "referer": "http://localhost",
  "title": "shujukanban-ai"
}
```

如果修改了 `requestPath`、`upstreamBaseUrl` 或 `apiKeyEnvName`，需要重启本地开发服务，因为 Vite 代理会在启动时读取配置。

## 网站启动方式

先安装依赖：

```bash
npm install
```

启动本地开发服务：

```bash
npm run dev
```

启动后在浏览器打开终端输出的本地地址，通常是：

```text
http://localhost:5173/
```

如果需要构建生产版本：

```bash
npm run build
```

如果需要预览构建结果：

```bash
npm run preview
```

## 导入 XLS/XLSX 方法

页面顶部有“导入公众号文件”或“导入小红书文件”的按钮，点击后选择导出的数据文件即可。

支持的文件格式：

- `.csv`
- `.xls`
- `.xlsx`

导入后系统会自动识别文件属于公众号还是小红书，并切换到对应看板。

### 公众号数据

建议在公众号后台下载完整内容明细：

```text
mp.weixin.qq.com -> 数据分析 -> 内容分析 -> 已发表内容 -> 已通知内容 -> 下载数据明细
```

公众号文件中建议包含这些字段：

- 内容标题
- 发表日期
- 阅读人数
- 转发量/分享量
- 阅读后关注人数
- 送达人数
- 送达完成率
- 阅读完成率
- 内容url

如果缺少 `内容url`，基础看板仍可使用，但阅读完成率 AI 分析无法读取正文。

### 小红书数据

建议在小红书创作服务平台导出笔记数据：

```text
creator.xiaohongshu.com -> 数据看板 -> 内容分析 -> 笔记数据 -> 导出
```

小红书文件中建议包含这些字段：

- 笔记标题
- 首次发布时间
- 观看量
- 人均观看时长
- 曝光
- 点赞
- 评论
- 收藏
- 分享
- 封面点击率
- 体裁

## 大模型接入方式

1. 在 OpenRouter 创建或复制 API Key。
2. 在项目根目录创建 `.env.local`。
3. 写入密钥：

```env
OPENROUTER_API_KEY=你的 OpenRouter API Key
```

4. 检查 `public/ai-model-config.json`：

```json
{
  "apiKeyEnvName": "OPENROUTER_API_KEY",
  "model": "你要使用的模型 ID"
}
```

5. 重启开发服务：

```bash
npm run dev
```

6. 打开页面，导入数据后点击对应 AI 分析按钮。

如果 AI 请求失败，优先检查：

- `.env.local` 是否存在。
- API Key 是否有效。
- `apiKeyEnvName` 是否和 `.env.local` 中的变量名一致。
- OpenRouter 账号是否有额度或免费调用权限。
- 模型是否支持 Chat Completions。
- 模型是否返回 `message.content`，而不是只返回 reasoning。

## 项目配置文件

- `src/App.tsx`：主要页面逻辑、数据解析、图表配置和 AI 请求逻辑。
- `src/styles.css`：页面样式。
- `public/ai-model-config.json`：大模型接入配置。
- `public/ai-analysis-requirements.md`：AI 分析的可编辑要求说明。
- `vite.config.ts`：Vite 配置、OpenRouter 代理、文章正文读取接口。

## 注意事项

- 本项目是本地看板，数据主要保存在当前浏览器的 localStorage 中。
- 更换浏览器或清理浏览器数据后，需要重新导入文件。
- API Key 只应放在 `.env.local` 中，不要写入公开配置文件。
- 如果模型返回较慢，可以调整 `requestTimeoutMs` 或切换响应更快的模型。
- 如果 AI 返回为空，但接口状态是 200，通常说明模型没有返回正式 `content`，需要更换模型或调整模型参数。
