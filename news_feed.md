# 📰 RSS新闻AI过滤系统

## 🎯 概述

基于Google Apps Scripts工具集实现的自动化新闻收集系统，从RSS源获取新闻、通过AI根据标题进行分类过滤，并保存到Google Drive。

本系统是[这个Tasker程序](https://victor42.eth.limo/post/3652/)的 Google Apps Scripts 重实现，功能范围比原版更完整。

## 🚀 核心功能

### 智能新闻收集
- **多RSS源支持**：可配置多个RSS/Atom源，支持中新网、cnbeta等主流新闻源
- **格式自适应**：自动检测和解析RSS 2.0和Atom 1.0格式
- **分组处理**：支持多个入口函数错峰处理新闻源，可独立配置每个源的目标新新闻数量

### AI智能分类与总结
- **两套模型链**：分类兜底与总结各有一条模型链，按顺序尝试可用模型
- **两层分类**：`mode: 'primary'` 时先走闭合集判断（`gemini-decision-2` 一次请求同时判定分类与保存标记，不生成文本、输出 token 为 0），调用失败或模型不可用时自动落到生成式模型链；`mode: 'off'` 时只走生成链
- **多类别识别**：识别政治、财经、军事、科技、社会、娱乐、体育、天气、其他等9类新闻
- **精确过滤规则**：
  - 自动排除体育、军事、娱乐类新闻
  - 政治新闻中排除日本、韩国、台湾内部政治新闻（与其他国家无关联），排除国家公职人员或国企/事业单位高管贪污腐败违纪处置报道，以及国家工作人员常规职务任免与人事调动
  - 科技新闻中排除仅介绍某款具体电子产品/软件/汽车参数且不涉及商业形势、技术趋势或社会现象的文章，以及关于电子游戏或以电子游戏为主业公司的报道
- **跨服务商兜底**：分类兜底链 Gemini(helium) → Gemini(flash) → Groq(qwen3.8-27b) → OpenCode Go(deepseek-v4.1-flash)；总结链 Gemini lite → Groq(gpt-oss-120b) → OpenCode Go(deepseek-v4.1-flash)；单个模型不可用时自动切换
- **运行内熔断**：同一次脚本执行中，429错误会跳过对应模型60秒，502/503/504错误会跳过15秒，401/403错误会停用该模型
- **快速失败策略**：明确的HTTP错误会跳过当前模型后续重试，避免在不可用模型上消耗执行时间

### 智能内容提取
- **双重内容源**：优先使用详情页抓取，RSS/Atom内容作为备用
- **可配置详情页抓取**：每个RSS源可独立配置内容选择器和排除选择器
- **HTML内容清理**：将详情页/RSS 中的 HTML 转为纯文本，保留段落换行，移除图片和无关元素
- **记者信息过滤**：自动移除包含"记者"、"监制"、"作者"等关键词的末尾行

### AI智能总结
- **长内容处理**：当新闻内容超过500字符时，自动调用AI进行智能总结
- **长度控制**：AI总结后不进行强制截断，保持内容完整性
- **思考标签清理**：自动移除AI模型返回的思考标签（如<think>、</think>等）
- **内容标识**：仅当AI总结成功时添加"AI总结："前缀；若AI总结失败并回退原文，则添加"新闻原文："前缀
- **智能优化**：自动优化长文本内容，提升阅读体验

### 内容长度控制
- **三级过滤机制**：
  - **小于30字符**：直接丢弃，不保存到Drive（避免长图新闻等无文字内容）
  - **30-500字符**：保存新闻原文，保持内容完整性
  - **大于500字符**：自动调用AI总结，不进行长度限制
- **质量提升**：有效过滤无意义内容，节省存储空间，提高新闻可读性
- **智能判断**：在内容提取完成后进行长度检查，确保保存的新闻都有价值

### AI响应处理
- **思考标签清理**：AI模型返回的<think>和
</think>
思考标签会被自动清理，确保最终内容干净整洁
- **公共清理函数**：`NewsUtils.AI.cleanThinkingTags()`统一处理所有AI响应的思考标签
- **双重保护**：AI分类和AI总结都会自动清理思考标签

### 自动化存储管理
- **统一存储目录**：所有新闻文件保存在 `app_data/news_feed/text` 目录中
- **智能文件命名**：使用安全文件名规则，避免特殊字符冲突
- **文件更新机制**：相同标题的文件自动覆盖更新，无需人工干预
- **标准化内容格式**：文件包含来源、分类、标题、正文四个字段，并标注内容类型

## 🏗️ 系统架构

### 模块化设计
采用`NewsUtils`命名空间封装，包含4个专业模块：

| 模块 | 功能描述 | 主要函数 |
|------|---------|----------|
| **NewsUtils.RSS** | RSS处理模块 | `fetchAndParse()`, `parseRSS()`, `parseAtom()`, `getElementText()`, `getLink()` |
| **NewsUtils.Content** | 内容提取模块 | `extractNewsContent()`, `fetchDetailPageContent()`, `cleanFooterContent()`, `getContentSourceName()` |
| **NewsUtils.AI** | AI模块 | `classifyNewsByTitle()`, `classifyByDecision()`, `classifyByGenerationChain()`, `summarizeContent()`, `cleanThinkingTags()` |
| **NewsUtils.Storage** | 存储管理模块 | `createNewsDateFolder()`, `formatNewsContent()`, `saveNewsToDrive()` |

## ⚙️ 配置说明

### RSS源配置 (`src/scripts/news-feed.js`)
```javascript
const RSS_FEEDS = [
  {
    url: 'https://www.chinanews.com.cn/rss/importnews.xml',
    name: '中新网',
    type: 'rss',
    processGroups: [1, 3],  // 对应 processNewsFeedGroup1() 和 processNewsFeedGroup3() 函数
    maxEntriesPerFeed: 20,  // 该源目标新新闻数量（真正通过去重过滤的新闻数），如果未设置则使用全局配置
    detailPageConfig: {
        enabled: true,  // 启用详情页抓取
        selectors: [    // 内容选择器（按优先级尝试）
            '.left_zw'
        ],
        excludeSelectors: [  // 排除选择器：从已选内容中移除匹配的元素
            '.adEditor',
            '.pictext'
        ]
    }
  },
  {
    url: 'https://rss.cnbeta.com.tw',
    name: 'cnbeta',
    type: 'rss',
    processGroups: [2, 4],  // 对应 processNewsFeedGroup2() 和 processNewsFeedGroup4() 函数
    maxEntriesPerFeed: 20,  // 该源目标新新闻数量（真正通过去重过滤的新闻数），如果未设置则使用全局配置
    detailPageConfig: {
        enabled: true,  // 启用详情页抓取
        selectors: [    // 内容选择器（按优先级尝试）
            '#artibody'
        ],
        excludeSelectors: [  // 排除选择器：从已选内容中移除匹配的元素
            '.google-anno-skip',
            '.otherContent_01'
        ]
    }
  }
];
```

### 存储配置
```javascript
const STORAGE_CONFIG = {
  rootFolder: 'app_data',
  subFolder: 'news_feed/text'
};
```

### 性能配置
```javascript
const PERFORMANCE_CONFIG = {
  maxEntriesPerFeed: 20  // 每个RSS源目标新新闻数量（真正通过去重过滤的新闻数）
};
```

### 内容提取配置
```javascript
const CONTENT_CONFIG = {
  minContentLength: 30,      // 最小内容长度阈值，低于此值丢弃不保存
  maxContentLength: 500,     // 最大内容长度阈值，超过此值使用AI总结
  detailPageEnabled: true    // 是否启用详情页抓取
};
```

### AI分类 decision 层配置
`classifyNewsByTitle()` 先调 `classifyByDecision()`，返回 null 时才走生成链。

```javascript
const AI_DECISION_CONFIG = {
  mode: 'primary', // 'off' | 'primary'
  model: 'gemini-decision-2'
};
```

decision 层把 `AI_CLASSIFICATION_PROMPT` 整段作为共享 `input`，另问两个 `choice`：`category`（候选为 9 个类别，取自 `AI_CATEGORY_CRITERIA`）与 `save`（候选 `0`/`1`）。取 `answers.save.choice` 与 `answers.category.choice` 作为结论，`answers.save.confidence` 仅记录到日志。

### AI模型链配置
分类兜底链和总结链分别使用独立模型链。

```javascript
const AI_CLASSIFICATION_MODELS = [
  { provider: 'gemini', model: 'gemini-helium', reasoningEffort: 'low' },
  { provider: 'groq', model: 'qwen/qwen3.8-27b', reasoningEffort: 'none' },
  { provider: 'opencode', model: 'deepseek-v4.1-flash', plan: 'go', reasoningEffort: 'low' }
];

const AI_SUMMARIZATION_MODELS = [
  { provider: 'gemini', model: 'gemini-3.5-flash-lite', reasoningEffort: 'minimal' },
  { provider: 'groq', model: 'openai/gpt-oss-120b', reasoningEffort: 'low' },
  { provider: 'opencode', model: 'deepseek-v4.1-flash', plan: 'go', reasoningEffort: 'none' }
];
```

模型调用策略：

- decision 层请求失败时按状态码处置：`400`/`404` 视为本次执行内不可用，直接停用；`429` 跳过60秒；`502`/`503`/`504` 跳过15秒；`401`/`403` 本次执行内停用；无状态码的偶发错误重试1次后落到生成链。
- decision 层成功即采用其结论，不再调用生成链。
- 生成链中每个模型最多尝试2次。
- 分类重试间隔为1秒，总结重试间隔为2秒。
- 分类链默认沿用 `UtilsAI` 的 `temperature: 0.7`、`maxTokens: 8192`，推理档位为：`gemini-helium` `low`、Groq `qwen/qwen3.8-27b` `none`（另固定 `maxTokens: 64` 以降低 TPM 消耗）、OpenCode Go `deepseek-v4.1-flash` `low`。
- 总结链默认 `temperature: 0.2`、`maxTokens: 512`，推理档位为：`gemini-3.5-flash-lite` `minimal`、Groq `openai/gpt-oss-120b` `low`、OpenCode Go `deepseek-v4.1-flash` `none`（OpenCode Go 仅在未关闭推理时按 `Math.max(maxTokens, 2048)` 保底）。
- `429` 将对应模型临时跳过60秒。
- `502`、`503`、`504` 将对应模型临时跳过15秒。
- `401`、`403` 将对应模型在本次脚本执行内停用。
- 格式错误、空响应等非 HTTP 可用性错误不触发熔断；当前模型按重试策略用尽后切换下一模型，下一篇新闻仍从模型链头部重试。
- 脚本属性需配置：`GEMINI_API_KEY`、`GROQ_API_KEY`、`OPENCODE_API_KEY`。

### AI分类提示词
AI分类通过if...else逻辑结构实现精确的分类判断：

```javascript
IF 分类是 体育新闻 OR 军事新闻 OR 娱乐新闻：
  保存标记 = 0
ELSE IF 分类是 政治新闻：
  // 特殊规则：日本、韩国、台湾内部政治或贪腐相关内容保存标记 = 0
  ...
ELSE：
  保存标记 = 1
```

最终输出格式：`保存标记,分类`（如：1,政治新闻 或 0,体育新闻）

### AI总结提示词
AI总结自动提取核心信息并生成简洁版本：

```javascript
const AI_SUMMARIZATION_PROMPT = `请将以下新闻内容总结为不超过400字的简洁版本。要求：
1. 保留新闻的核心事实和关键信息
2. 保持逻辑清晰，语句通顺
3. 不要添加个人观点或评论
4. 不要使用"记者"、"监制"、"作者"等词汇
5. 只输出纯文本，避免任何markdown加粗、斜体或其他格式标签
6. 直接输出总结内容，不要任何前缀或解释

新闻内容如下：`;
// 实际总结后会在内容前添加"AI总结："标识
// 总结后自动清理<think>等思考标签
```

## 📁 文件结构

### 存储结构
```
Google Drive/
└── app_data/                    # 已有目录
    └── news_feed/               # 新闻收集根目录
        ├── text/                # 新闻文本存储目录（主轨输出）
        │   ├── 中美贸易谈判取得新进展.txt
        │   ├── 央行降准释放流动性.txt
        │   └── 人工智能新突破.txt
        └── audio/               # 旁路语音存储目录（Colab TTS 输出，同名一一对应）
            ├── 中美贸易谈判取得新进展.mp3
            ├── 央行降准释放流动性.mp3
            └── 人工智能新突破.mp3
```

### 文件内容格式

#### 新闻原文格式
```
来源：中新网
分类：财经新闻

中美贸易谈判取得新进展

新闻原文：
据最新消息，中美贸易谈判在华盛顿取得新进展。双方代表就关税问题进行了深入讨论...

双方就降低部分商品关税达成初步共识，预计将在下个月签署正式协议。此次谈判是今年以来中美两国最高级别的经贸对话...

[完整正文内容，保留基本段落格式]
```

#### AI总结格式
```
来源：cnbeta
分类：科技新闻

苹果发布全新M3芯片

AI总结：
苹果公司今日发布了全新M3芯片，采用3纳米工艺制造，性能较上一代提升20%。该芯片内置神经网络引擎，支持机器学习任务加速。预计将首先应用于新款MacBook Pro和iMac产品线。

[AI总结后的简洁版本，去除思考标签，保持内容简洁]
```

## 🔊 旁路语音合成联动（Colab TTS）

`src/scripts/news-feed.js` 与 `src/scripts/news-tts-colab.js` 采用**双轨解耦**设计：

- **主轨不动，零侵入增量合成**：新闻抓取仅写入 `app_data/news_feed/text/*.txt`；在每日 4 组新闻收集（01:00–05:00）完成后，由 `triggerNewsTtsColab()`（每日 `05:00–06:00` 触发）扫描 `text/` 与 `audio/` 差集，仅将尚无同名 `.mp3` 的新闻送往 Colab GPU（`IndexTTS 2.5` + 静态参考声纹 `colab/ref_serena.wav`）按句号拆句，经 `1.1` 倍速及静态前级增益与限幅稳幅后合成为约 `-15 LUFS` 的单声道 `128 kbps` `.mp3` 并写回 `app_data/news_feed/audio/`。
- **一篇一文件与收听端无缝降级**：保留单篇独立 `.mp3` 便于车载蓝牙播放器切歌；若 Colab 额度停用或当日 `audio/` 为空，移动端可无痛退回由 `@Voice` 直接朗读 `text/*.txt`。
- **双目录统一清理**：`src/scripts/google-drive.js` 中的 `gdriveCleanNewsFeed()` 同时扫描 `app_data/news_feed/text` 与 `app_data/news_feed/audio`，将创建时间早于 18 小时的旧文件移入回收站，保持两端生命周期同步。
- **纯 HTTP 协议与安全边界**：Colab 零信任凭证约束、13 分钟时间预算接力及 `doPost(e)` 守门机制详见 [notes.md](notes.md)。

## 🔧 依赖关系

### 必需依赖
| 文件 | 功能 | 是否必需 |
|------|------|----------|
| `src/scripts/news-feed.js` | 主脚本 | ✅ 必需 |
| `src/utils/utils.js` | 核心工具库 | ✅ 必需 |
| `src/utils/utils-ai.js` | AI服务工具库 | ✅ 必需 |
| `src/utils/utils-google-drive.js` | Google Drive操作 | ✅ 必需 |
| `src/utils/utils-network.js` | 网络请求工具 | ✅ 必需 |

### 部署建议
1. **基础部署**：`src/utils/utils.js` + `src/utils/utils-ai.js` + `src/utils/utils-google-drive.js` + `src/utils/utils-network.js` + `src/scripts/news-feed.js`
2. **权限要求**：`https://www.googleapis.com/auth/drive` + `https://www.googleapis.com/auth/script.external_request`
3. **API密钥配置**：在Google Apps Script编辑器中，通过"项目设置" → "脚本属性"配置 `GEMINI_API_KEY`、`GROQ_API_KEY`、`OPENCODE_API_KEY`（勿写入仓库）
4. **触发器设置**：通过Google Apps Script编辑器图形界面配置每日定时执行

## 🚀 使用方法

### 1. 脚本部署
```javascript
// 在Google Apps Script编辑器中部署以下文件：
// 1. src/utils/utils.js              (核心工具库)
// 2. src/utils/utils-ai.js           (AI服务工具库)
// 3. src/utils/utils-google-drive.js (Google Drive操作)
// 4. src/utils/utils-network.js      (网络请求工具)
// 5. src/scripts/news-feed.js        (主脚本)
```

### 2. 配置RSS源
根据需要修改`src/scripts/news-feed.js`开头的`RSS_FEEDS`配置：
- 添加新的RSS源URL
- 配置`processGroups`指定在哪些入口函数中运行（数组格式，如[1, 3]）
- 配置`maxEntriesPerFeed`控制该源目标新新闻数量（真正通过去重过滤的新闻数）
- 配置详情页选择器（如果需要抓取详情页）
- 调整性能参数

### 3. 运行脚本
系统提供主函数和入口函数，支持错峰运行：

#### 方案一：多入口函数错峰运行（推荐）
```javascript
// 配置多个独立的定时触发器：

// 触发器1：每天运行 processNewsFeedGroup1()
// 例如：每天上午8:00执行，处理组1的RSS源

// 触发器2：每天运行 processNewsFeedGroup2()
// 例如：每天上午8:05执行，处理组2的RSS源

// 触发器3：每天运行 processNewsFeedGroup3()
// 例如：每天上午8:10执行，处理组3的RSS源

// 触发器4：每天运行 processNewsFeedGroup4()
// 例如：每天上午8:15执行，处理组4的RSS源

// 这样可以：
// 1. 分散AI API调用，降低单次执行压力
// 2. 确保在6分钟时限内完成
// 3. 通过 decision 层、模型链和运行内熔断提升 AI 调用稳定性
// 4. 真正实现"处理N条全新新闻"，通过去重机制避免重复处理
```

#### 方案二：单入口函数（测试用）
```javascript
// 在Google Apps Script编辑器中手动运行
processNewsFeedGroup1();  // 只处理组1
processNewsFeedGroup2();  // 只处理组2
processNewsFeedGroup3();  // 只处理组3
processNewsFeedGroup4();  // 只处理组4

// 或创建临时触发器
// 建议：仅用于测试，生产环境使用方案一
```

### 4. 查看结果
- **执行日志**：在Google Apps Script日志中查看精简后的执行过程（保留核心信息）
- **保存的文件**：在Google Drive的`app_data/news_feed/text/`目录下查看
- **执行摘要**：脚本结束时显示处理的新闻数量、保存数量、跳过数量等统计信息

## ⚡ 性能优化

### 避免执行超时
- **分组处理**：系统提供主函数 processNewsFeedsByGroup() 和多个入口函数 processNewsFeedGroupN()，每个入口函数处理部分RSS源，避免单次执行时间过长
- **条目限制**：每个RSS源默认目标处理20个新新闻（真正通过去重过滤的新闻数，可独立配置）
- **错峰执行**：通过配置不同的触发时间，分散AI API调用
- **模型链调用**：分类先走 decision 层（单次请求，不生成文本），失败或不可用时落到生成链；总结按生成链尝试，单个模型不可用时自动切换
- **运行内熔断**：短时间内跳过出现429、502、503、504等错误的模型，避免多条新闻重复撞同一不可用模型
- **错误跳过**：所有错误类型均跳过当前条目，继续执行后续流程
- **去重机制**：在获取阶段检查已有文件，只处理真正全新的新闻，节省AI API调用

### 分组执行策略
- **分组配置**：通过RSS源的`processGroups`字段（数组格式，如[1, 3]）指定运行组别
- **时间间隔**：建议相邻触发器间隔5-10分钟执行
- **负载均衡**：每个RSS源可分配到多个组，实现负载分散
- **执行时间**：每个组预估执行时间约2-3分钟，完全在6分钟限制内

### 内存管理
- **分批处理**：限制单次处理的新闻条目数量
- **及时清理**：避免内存泄漏，使用局部变量
- **日志精简**：保留核心业务日志，删除冗余调试信息，日志量减少约70%

## 🔍 错误处理

### 错误类型及处理策略
| 错误类型 | 影响范围 | 处理策略 |
|----------|---------|----------|
| **网络错误** | 单个RSS源 | 跳过当前源，记录错误，继续处理其他源 |
| **解析错误** | 单个RSS源 | 跳过当前源，记录错误，继续处理其他源 |
| **AI API错误** | 单个新闻条目、decision 层或单个模型 | decision 层失败自动降级到生成链；生成链内切换模型；全部失败则跳过当前新闻，记录错误，继续处理其他新闻 |
| **保存错误** | 单个新闻条目 | 跳过当前新闻，记录错误，继续处理其他新闻 |
| **权限错误** | 整个脚本 | 停止执行，记录详细错误信息 |

### 日志记录
所有错误都使用标准化的`Utils.logError()`函数记录，包含：
- 错误类型和简要描述
- 错误发生的上下文信息
- 时间戳和脚本运行状态

## 📊 监控与维护

### 执行监控
- **日志分析**：定期检查执行日志，确保系统正常运行
- **成功率统计**：监控新闻保存成功率，识别异常模式
- **性能监控**：关注脚本执行时间，确保在限制内完成

### 定期维护
1. **RSS源检查**：定期验证RSS源的有效性和格式兼容性
2. **AI分类准确性**：抽样检查AI分类结果，确保过滤规则有效
3. **内容提取质量**：检查详情页抓取和内容处理效果
4. **存储空间管理**：监控Google Drive存储空间使用情况
5. **API服务管理**：确保各AI服务正常可用，配额充足

### 故障排查
| 问题现象 | 可能原因 | 解决方案 |
|----------|---------|----------|
| **脚本执行超时** | 处理新闻条目过多或分组不均衡 | 减少`maxEntriesPerFeed`配置值（目标新新闻数），调整`processGroups`分配 |
| **RSS源未被处理** | `processGroups`配置错误或触发器未配置 | 检查RSS源的`processGroups`数组值，确认触发器配置正确 |
| **AI服务异常** | 网络问题、服务不可用或配额限制 | 检查 decision 层与模型链日志、服务状态和API配额 |
| **文件保存失败** | Google Drive权限不足 | 检查脚本的Drive API权限配置 |
| **RSS获取失败** | RSS源URL变更或网络问题 | 验证RSS源URL有效性，检查网络连接 |
| **内容提取为空** | RSS格式变更或详情页结构变化 | 更新详情页选择器配置 |
| **触发器未执行** | 触发器配置错误或被禁用 | 检查Google Apps Script触发器配置，确保启用 |

## 🔄 扩展与定制

### 添加新的RSS源
1. 在`RSS_FEEDS`数组中添加新的配置对象
2. 配置`url`、`name`、`type`字段
3. 配置`processGroups`指定所属的入口函数（数组格式，如[1, 3]）
4. 配置`maxEntriesPerFeed`（可选，目标新新闻数量）
5. 如有需要，配置`detailPageConfig`选择器
6. 测试新源的获取和解析功能
7. 确保触发器配置正确，包含新的RSS源所在的所有组（1-4）

### 调整AI分类规则
1. 修改`AI_CLASSIFICATION_PROMPT`提示词
2. 调整新闻类别定义
3. 修改过滤条件和输出格式
4. 测试分类准确性和过滤效果

### 调整分类 decision 层
1. 修改`AI_DECISION_CONFIG.mode`在 `off` 与 `primary` 之间切换
2. 修改`AI_DECISION_CONFIG.model`更换 decision 模型
3. 修改`AI_CATEGORY_CRITERIA`调整分类候选项的描述
4. 检查执行日志中的`decidedBy`与`confidence`，确认实际走的是哪条路径

### 调整AI模型链
1. 修改`AI_CLASSIFICATION_MODELS`调整分类模型顺序
2. 修改`AI_SUMMARIZATION_MODELS`调整总结模型顺序
3. 确认脚本属性中配置了对应服务商的API密钥
4. 检查执行日志中的模型切换和熔断记录

### 自定义存储结构
1. 修改`STORAGE_CONFIG`中的路径配置
2. 自定义文件名生成规则
3. 更新文件内容格式

### 性能调优
1. 调整`PERFORMANCE_CONFIG.maxEntriesPerFeed`或各源的`maxEntriesPerFeed`
2. 调整`CONTENT_CONFIG`中的内容长度阈值
3. 调整`processGroups`与触发器错峰，分散 AI 调用
4. 调整详情页`selectors` / `excludeSelectors`以提升正文命中率
5. 平衡处理速度和资源消耗

## ✅ 质量保证

### 验证方式
- **执行日志**：以一次分组入口函数的运行日志为验收依据，关注`decidedBy`（走的是 decision 层还是生成链）、`AI分类结果`与保存/跳过统计
- **落盘抽查**：核对`app_data/news_feed/text`下新增文件的来源、分类与正文是否与执行日志一致
- **仓库内无自动化测试套件**：本仓库不包含单元/集成测试代码

### 代码质量
- **命名空间封装**：使用`NewsUtils`命名空间，避免全局污染
- **模块化设计**：功能分离，高内聚低耦合
- **错误处理完善**：全面的异常捕获和处理机制
- **日志记录标准化**：统一使用`Utils.logStart/logEnd/logAction/logError`标准化函数，日志精简高效，保留核心信息
- **配置灵活性**：支持全局和局部配置参数
- **AI响应处理**：decision 层直接返回结构化概率；生成链返回的<think>思考标签自动清理，模型链支持快速切换和运行内熔断

### 可维护性
- **配置集中管理**：所有配置参数集中在脚本开头
- **代码注释完善**：关键函数和逻辑都有详细注释
- **文档完整**：本文档提供全面的使用和维护指导
- **向后兼容**：API设计和接口保持稳定，便于升级

---

**状态**：生产环境可用（两层分类、运行内熔断、4组触发器和去重机制）
**维护者**：Victor Cheng (hi@victor42.work)
