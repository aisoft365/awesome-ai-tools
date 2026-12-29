# Awesome AI Tools（aisoft365 精选 AI 工具开源清单）

[English](README.md) | 简体中文

> 一份人工精选、通过质量核验的 AI 工具开源清单，附带机器可读的双语数据集（JSON & CSV）。数据来自 [aisoft365](https://aisoft365.com)。

- **实时更新的完整工具目录**：https://aisoft365.com/tools
- **LLM 友好的站点索引**：https://aisoft365.com/llms.txt
- **开放数据文件**：[`data/ai-tools.json`](data/ai-tools.json) 和 [`data/ai-tools.csv`](data/ai-tools.csv)（共 146 款，含中英双语简介）
- **开源协议**：CC BY 4.0（使用时请注明来源 aisoft365）

## 为什么做这个清单？

很多 AI 导航依赖爬虫批量搬运，时间一长就会出现大量死链、镜像套壳和占位条目。本仓库只收录在 aisoft365 上经过人工精选（`curated`/`reviewed`）并通过质量核验（`verified`）的工具，**不伪造用户评分、不编评论数**。

## 收录标准

1. 在 aisoft365 上状态为人工精选/已复核且质量核验通过；批量抓取未核验条目一律排除。
2. 官网链接真实可访问、产品定位明确、非占位页面。
3. 按工具名称与域名去重，剔除哈希乱码 slug 和镜像重复项。
4. 标明收录价格模式（`free` 免费 / `freemium` 免费增值 / `paid` 付费 / `open` 开源）；尚未标注的记为 `unspecified`，请以官网最新说明为准。

## 配套模型榜单横评（看底层模型实力）

工具背后是底层大模型。我们不搞主观打分，而是把公开第三方权威榜单的真实快照放在一起对照，标明数据日期与评测口径：

- [国产大模型排行榜与多榜横评](https://aisoft365.com/rankings/insights/china-llm) — SuperCLUE、LMArena 中文/综合、OpenCompass（明确标注国产模型筛选口径）
- [AI 编程模型与编程智能体排行榜](https://aisoft365.com/rankings/insights/ai-coding) — SWE-bench Verified、LMArena 代码榜、CursorBench（区分组合系统与纯模型）
- [全球主流大模型综合能力横评](https://aisoft365.com/rankings/insights/flagship-llm) — LMArena 综合、Epoch ECI、GPQA、数学盲测
- [AI 榜单总览与模型历史排名曲线](https://aisoft365.com/rankings)

## 按分类浏览全部工具

### AI 对话助手（14 款）

- **[通义千问](https://www.qianwen.com)**（免费增值）— 阿里通义大模型官方助手 · [详情与同类平替对比](https://aisoft365.com/tools/qwen)
- **[豆包](https://www.doubao.com)**（免费增值）— 字节跳动 AI 助手，聊天写作画图语音全能 · [详情与同类平替对比](https://aisoft365.com/tools/doubao)
- **[Kimi](https://www.kimi.com)**（免费增值）— 月之暗面 AI 助手，长文本与联网搜索 · [详情与同类平替对比](https://aisoft365.com/tools/kimi)
- **[腾讯混元](https://hunyuan.tencent.com)**（免费）— 腾讯自研混元大模型官方入口 · [详情与同类平替对比](https://aisoft365.com/tools/hunyuan)
- **[文心一言](https://yiyan.baidu.com)**（免费）— 百度文心大模型对话产品 · [详情与同类平替对比](https://aisoft365.com/tools/wenxin)
- **[DeepSeek](https://chat.deepseek.com)**（免费）— 深度求索大模型助手，推理与代码能力突出 · [详情与同类平替对比](https://aisoft365.com/tools/deepseek)
- **[讯飞星火](https://xinghuo.xfyun.cn)**（免费）— 科大讯飞大模型助手，语音与多模态见长 · [详情与同类平替对比](https://aisoft365.com/tools/xinghuo)
- **[腾讯元宝](https://yuanbao.tencent.com)**（免费）— 腾讯 AI 助手，混元 + DeepSeek 双模型 · [详情与同类平替对比](https://aisoft365.com/tools/yuanbao)
- **[智谱清言](https://chatglm.cn)**（免费增值）— 智谱 GLM 大模型官方助手 · [详情与同类平替对比](https://aisoft365.com/tools/zhipu)
- **[360 智脑](https://ai.360.com/)**（以官网为准）— 360 推出的 AI 对话与搜索服务 · [详情与同类平替对比](https://aisoft365.com/tools/360)
- **[MiniMax](https://www.minimax.io/)**（以官网为准）— MiniMax 的大模型与 AI 应用平台 · [详情与同类平替对比](https://aisoft365.com/tools/minimax)
- **[ChatGPT](https://chatgpt.com)**（免费增值）— OpenAI 旗舰 AI 助手 · [详情与同类平替对比](https://aisoft365.com/tools/chatgpt)
- **[Claude](https://claude.ai)**（免费增值）— Anthropic 出品的 AI 助手，写作与编程强项 · [详情与同类平替对比](https://aisoft365.com/tools/claude)
- **[Gemini](https://gemini.google.com)**（免费增值）— Google 多模态 AI 助手 · [详情与同类平替对比](https://aisoft365.com/tools/gemini)

### AI 编程与开发（24 款）

- **[Qoder CN](https://qoder.cn/)**（免费增值）— 阿里 AI 编程平台（原通义灵码） · [详情与同类平替对比](https://aisoft365.com/tools/lingma)
- **[CodeBuddy](https://www.codebuddy.ai)**（免费增值）— 腾讯 AI 编程助手与 IDE · [详情与同类平替对比](https://aisoft365.com/tools/codebuddy)
- **[CodeGeeX](https://codegeex.cn/)**（以官网为准）— AI 代码生成、补全与编程助手 · [详情与同类平替对比](https://aisoft365.com/tools/codegeex)
- **[文心快码](https://comate.baidu.com)**（免费增值）— 百度 AI 编程助手 · [详情与同类平替对比](https://aisoft365.com/tools/comate)
- **[TRAE](https://www.trae.ai)**（免费增值）— 字节 AI 原生 IDE · [详情与同类平替对比](https://aisoft365.com/tools/trae)
- **[C 知道](https://ai.csdn.net/chat/)**（以官网为准）— CSDN 面向开发者的 AI 技术搜索助手 · [详情与同类平替对比](https://aisoft365.com/tools/c)
- **[GitHub Copilot](https://github.com/features/copilot)**（免费增值）— GitHub 官方 AI 编程助手 · [详情与同类平替对比](https://aisoft365.com/tools/copilot)
- **[OpenAI Codex](https://openai.com/codex/)**（以官网为准）— OpenAI 面向软件开发的编程智能体 · [详情与同类平替对比](https://aisoft365.com/tools/codex)
- **[百度飞桨 AI Studio](https://aistudio.baidu.com/)**（以官网为准）— 飞桨 AI 学习、开发与算力实训社区 · [详情与同类平替对比](https://aisoft365.com/tools/ai-studio)
- **[Cursor](https://cursor.com)**（免费增值）— AI 原生代码编辑器 · [详情与同类平替对比](https://aisoft365.com/tools/cursor)
- **[Claude Code](https://claude.com/product/claude-code)**（付费）— Anthropic 命令行编程智能体 · [详情与同类平替对比](https://aisoft365.com/tools/claude-code)
- **[MarsX](https://marsx.dev/)**（以官网为准）— 结合代码与无代码的 AI 应用开发平台 · [详情与同类平替对比](https://aisoft365.com/tools/marsx)
- **[Replicate](https://replicate.com/)**（以官网为准）— 通过云端 API 运行与部署机器学习模型 · [详情与同类平替对比](https://aisoft365.com/tools/replicate)
- **[Qoder](https://qoder.com/)**（免费增值）— 阿里出品的 Agentic 编程平台，支持 IDE、CLI 与云端智能体 · [详情与同类平替对比](https://aisoft365.com/tools/qoder)
- **[AskCodi](https://www.askcodi.com/)**（以官网为准）— 面向开发者的 AI 编程与代码辅助工具 · [详情与同类平替对比](https://aisoft365.com/tools/askcodi)
- **[Replit Ghostwriter](https://replit.com/site/ghostwriter)**（以官网为准）— Replit 中的 AI 编程助手 · [详情与同类平替对比](https://aisoft365.com/tools/ghostwriter)
- **[AGI-Eval](https://agi-eval.cn/mvp/home)**（以官网为准）— 大模型能力评测与基准测试社区 · [详情与同类平替对比](https://aisoft365.com/tools/agi-eval)
- **[FlagEval 天秤](https://flageval.baai.ac.cn/)**（以官网为准）— 智源研究院的大模型评测体系与平台 · [详情与同类平替对比](https://aisoft365.com/tools/flageval)
- **[Google Colab](https://colab.research.google.com/)**（以官网为准）— 云端 Jupyter 笔记本与机器学习开发环境 · [详情与同类平替对比](https://aisoft365.com/tools/google-colab)
- **[LangChain](https://docs.langchain.com/docs)**（开源）— 用于构建大模型应用的开源开发框架 · [详情与同类平替对比](https://aisoft365.com/tools/langchain)
- **[Kaggle](https://www.kaggle.com/)**（以官网为准）— 数据科学竞赛、数据集与云端笔记本社区 · [详情与同类平替对比](https://aisoft365.com/tools/kaggle)
- **[fast.ai](https://www.fast.ai/)**（开源）— 深度学习课程与开源软件项目 · [详情与同类平替对比](https://aisoft365.com/tools/fast-ai)
- **[PyTorch](https://pytorch.org/)**（开源）— 开源机器学习与深度学习框架 · [详情与同类平替对比](https://aisoft365.com/tools/pytorch)
- **[Apache MXNet](https://mxnet.apache.org/)**（开源）— 开源深度学习框架 · [详情与同类平替对比](https://aisoft365.com/tools/apache-mxnet)

### AI 绘画与图像（16 款）

- **[通义万相](https://tongyi.aliyun.com/wanxiang)**（免费增值）— 阿里多模态图像与视频生成 · [详情与同类平替对比](https://aisoft365.com/tools/wanxiang)
- **[即梦AI](https://jimeng.jianying.com)**（免费增值）— 字节一站式 AI 图片与视频创作平台 · [详情与同类平替对比](https://aisoft365.com/tools/jimeng)
- **[文心一格](https://yige.baidu.com)**（免费增值）— 百度 AI 艺术与创意辅助平台 · [详情与同类平替对比](https://aisoft365.com/tools/yige)
- **[Magic Studio](https://magicstudio.com/zh)**（以官网为准）— AI 图片清理、背景与视觉编辑工具集 · [详情与同类平替对比](https://aisoft365.com/tools/magicstudio)
- **[Bgsub](https://zh.bgsub.com/webapp/)**（以官网为准）— 在浏览器本地处理图片背景的 AI 工具 · [详情与同类平替对比](https://aisoft365.com/tools/bgsub)
- **[佐糖](https://picwish.cn)**（免费增值）— AI 抠图与图片处理工具箱 · [详情与同类平替对比](https://aisoft365.com/tools/picwish)
- **[堆友](https://d.design)**（免费）— 阿里设计师 AI 创作与素材平台 · [详情与同类平替对比](https://aisoft365.com/tools/duyou)
- **[LiblibAI](https://www.liblib.art)**（免费增值）— 国内 AI 绘画模型与工作流社区 · [详情与同类平替对比](https://aisoft365.com/tools/liblib)
- **[RestorePhotos.io](https://www.restorephotos.io/)**（以官网为准）— AI 老照片修复与人脸画质增强工具 · [详情与同类平替对比](https://aisoft365.com/tools/restorephoto)
- **[Hama](https://www.hama.app/zh)**（以官网为准）— 在线擦除图片中不需要的物体与区域 · [详情与同类平替对比](https://aisoft365.com/tools/hama)
- **[Nero AI](https://ai.nero.com/)**（以官网为准）— AI 图片放大、修复与画质增强工具 · [详情与同类平替对比](https://aisoft365.com/tools/nero-ai)
- **[Palette](https://palette.fm/)**（以官网为准）— 为黑白照片自动上色的 AI 工具 · [详情与同类平替对比](https://aisoft365.com/tools/palette)
- **[Adobe Firefly](https://firefly.adobe.com/)**（以官网为准）— Adobe 的生成式图像与创意工具集 · [详情与同类平替对比](https://aisoft365.com/tools/adobe-firefly)
- **[Booltool](https://booltool.boolv.tech/home)**（以官网为准）— 浏览器中的 AI 图片处理工具箱 · [详情与同类平替对比](https://aisoft365.com/tools/booltool)
- **[Midjourney](https://www.midjourney.com)**（付费）— 老牌高质量 AI 绘画工具 · [详情与同类平替对比](https://aisoft365.com/tools/midjourney)
- **[Illostration AI](https://www.illostration.com/)**（以官网为准）— AI 插画生成工具 · [详情与同类平替对比](https://aisoft365.com/tools/illostration)

### AI 视频（14 款）

- **[Vidu](https://www.vidu.cn)**（免费增值）— 生数科技多模态视频大模型 · [详情与同类平替对比](https://aisoft365.com/tools/vidu)
- **[可灵AI](https://klingai.kuaishou.com)**（免费增值）— 快手 AI 视频生成平台 · [详情与同类平替对比](https://aisoft365.com/tools/kling)
- **[海螺AI](https://hailuoai.com)**（免费增值）— MiniMax 视频与语音生成助手 · [详情与同类平替对比](https://aisoft365.com/tools/hailuo)
- **[PixVerse](https://pixverse.ai)**（免费增值）— AI 视频生成与特效模板 · [详情与同类平替对比](https://aisoft365.com/tools/pixverse)
- **[剪映](https://www.capcut.cn)**（免费增值）— 抖音旗下全能视频剪辑工具 · [详情与同类平替对比](https://aisoft365.com/tools/jianying)
- **[Rask AI](https://zh.rask.ai/)**（以官网为准）— AI 视频翻译、配音与本地化处理平台 · [详情与同类平替对比](https://aisoft365.com/tools/rask)
- **[Higgsfield](https://higgsfield.ai/)**（以官网为准）— 面向镜头运动与视觉效果的 AI 视频平台 · [详情与同类平替对比](https://aisoft365.com/tools/higgsfield)
- **[Fliki](https://fliki.ai/)**（以官网为准）— 将脚本转换为配音视频的 AI 创作工具 · [详情与同类平替对比](https://aisoft365.com/tools/fliki)
- **[Runway](https://runwayml.com)**（免费增值）— 专业 AI 视频创作与编辑工具 · [详情与同类平替对比](https://aisoft365.com/tools/runway)
- **[Clipchamp](https://clipchamp.com/zh-hans/)**（以官网为准）— 微软的在线视频编辑与 AI 辅助创作工具 · [详情与同类平替对比](https://aisoft365.com/tools/clipchamp)
- **[HeyGen](https://www.heygen.com)**（免费增值）— AI 数字人视频生成平台 · [详情与同类平替对比](https://aisoft365.com/tools/heygen)
- **[Genmo](https://www.genmo.ai/)**（以官网为准）— AI 视频生成与视觉模型平台 · [详情与同类平替对比](https://aisoft365.com/tools/genmo)
- **[OiiOii](https://www.oiioii.ai/home)**（以官网为准）— 面向视频内容创作者的 AI 智能体 · [详情与同类平替对比](https://aisoft365.com/tools/oiioii)

- **[LobbyClip](https://www.lobbyclip.com/)**（付费）— 两张照片生成 AI 双人短视频 · [详情与同类平替对比](https://aisoft365.com/tools/lobbyclip)
### 音频与音乐（11 款）

- **[Mureka](https://www.mureka.cn/)**（以官网为准）— 昆仑万维推出的 AI 音乐创作平台 · [详情与同类平替对比](https://aisoft365.com/tools/mureka-ai)
- **[讯飞听见](https://www.iflyrec.com)**（免费增值）— 讯飞语音转文字与会议记录 · [详情与同类平替对比](https://aisoft365.com/tools/iflyrec)
- **[LALAL.AI](https://www.lalal.ai/)**（以官网为准）— 人声、伴奏与乐器音轨分离工具 · [详情与同类平替对比](https://aisoft365.com/tools/lala-ai)
- **[Audo Studio](https://audo.ai/)**（以官网为准）— AI 音频降噪与语音清理工具 · [详情与同类平替对比](https://aisoft365.com/tools/audo-studio)
- **[Mubert](https://mubert.com/)**（以官网为准）— 面向视频与应用的 AI 音乐生成平台 · [详情与同类平替对比](https://aisoft365.com/tools/mubert)
- **[NaturalReaders](https://www.naturalreaders.com/)**（以官网为准）— 文字转语音与文档朗读工具 · [详情与同类平替对比](https://aisoft365.com/tools/naturalreader)
- **[ElevenLabs](https://elevenlabs.io)**（免费增值）— AI 配音与语音克隆 · [详情与同类平替对比](https://aisoft365.com/tools/elevenlabs)
- **[IBM Watson Text to Speech](https://www.ibm.com/cloud/watson-text-to-speech)**（以官网为准）— IBM 的文字转语音云服务 · [详情与同类平替对比](https://aisoft365.com/tools/ibm-watson)
- **[Otter.ai](https://otter.ai/)**（以官网为准）— AI 会议录音、转写与笔记助手 · [详情与同类平替对比](https://aisoft365.com/tools/otter-ai)
- **[Stable Audio](https://stableaudio.com/)**（以官网为准）— Stability AI 的音乐与声音生成工具 · [详情与同类平替对比](https://aisoft365.com/tools/stable-audio)
- **[Suno](https://suno.com)**（免费增值）— AI 一键生成完整歌曲 · [详情与同类平替对比](https://aisoft365.com/tools/suno)

### AI 写作（16 款）

- **[秘塔写作猫](https://xiezuocat.com)**（免费增值）— AI 写作与智能校对工具 · [详情与同类平替对比](https://aisoft365.com/tools/xiezuocat)
- **[笔灵AI写作](https://ibiling.cn)**（免费增值）— 中文长文与论文写作助手 · [详情与同类平替对比](https://aisoft365.com/tools/ibiling)
- **[度加创作工具](https://aigc.baidu.com)**（免费）— 百度 AI 图文与视频创作助手 · [详情与同类平替对比](https://aisoft365.com/tools/dujia)
- **[QuillBot](https://quillbot.com)**（免费增值）— 英文改写润色与语法检查 · [详情与同类平替对比](https://aisoft365.com/tools/quillbot)
- **[DeepL Write](https://www.deepl.com/write)**（以官网为准）— DeepL 的英文与德文写作润色工具 · [详情与同类平替对比](https://aisoft365.com/tools/deep-l-write)
- **[Copyleaks](https://copyleaks.com/)**（以官网为准）— AI 内容检测与文本原创性分析平台 · [详情与同类平替对比](https://aisoft365.com/tools/copyleaks)
- **[ProWritingAid](https://prowritingaid.com/)**（以官网为准）— 英文语法检查、写作分析与润色工具 · [详情与同类平替对比](https://aisoft365.com/tools/prowritingaid)
- **[StudyCorgi ChatGPT Detector](https://studycorgi.com/free-writing-tools/chat-gpt-detector)**（以官网为准）— 面向学生写作场景的 AI 文本检测工具 · [详情与同类平替对比](https://aisoft365.com/tools/studycorgi-chatgpt-detector)
- **[Jasper](https://www.jasper.ai/)**（以官网为准）— 面向企业营销团队的 AI 内容平台 · [详情与同类平替对比](https://aisoft365.com/tools/jasper-ai)
- **[Grammarly](https://www.grammarly.com/)**（以官网为准）— 英文写作、语法检查与表达优化助手 · [详情与同类平替对比](https://aisoft365.com/tools/grammarly)
- **[Originality.AI](https://originality.ai/)**（以官网为准）— AI 内容检测与文本原创性检查工具 · [详情与同类平替对比](https://aisoft365.com/tools/originality-ai)
- **[Copy.ai](https://www.copy.ai/)**（以官网为准）— 面向营销与业务流程的 AI 内容平台 · [详情与同类平替对比](https://aisoft365.com/tools/copy-ai)
- **[Writer AI Content Detector](https://writer.com/ai-content-detector)**（以官网为准）— Writer 提供的 AI 内容检测工具 · [详情与同类平替对比](https://aisoft365.com/tools/ai-content-detector)
- **[GPTZero](https://gptzero.me/)**（以官网为准）— AI 生成文本检测与写作分析工具 · [详情与同类平替对比](https://aisoft365.com/tools/gptzero)
- **[AISEO Content Detector](https://aiseo.ai/tools/ai-content-detector.html)**（以官网为准）— AISEO 提供的 AI 文本检测工具 · [详情与同类平替对比](https://aisoft365.com/tools/aiseo-ai-content-detector)

- **[Sofia](https://www.sofia-post.com/en)**（免费增值）— AI 社媒文案生成与多平台发布助手 · [详情与同类平替对比](https://aisoft365.com/tools/sofia)
### 办公与效率（9 款）

- **[豆包工作](https://www.doubao.com/work)**（免费增值）— 字节跳动办公 Agent，支持文档、表格、PPT、网页与飞书协作 · [详情与同类平替对比](https://aisoft365.com/tools/doubao-work)
- **[通义听悟](https://tingwu.aliyun.com)**（免费增值）— 阿里 AI 音视频转写与会议助手 · [详情与同类平替对比](https://aisoft365.com/tools/tingwu)
- **[WPS AI](https://ai.wps.cn)**（免费增值）— WPS 办公套件的 AI 能力 · [详情与同类平替对比](https://aisoft365.com/tools/wps-ai)
- **[讯飞智文](https://zhiwen.xfyun.cn)**（免费增值）— 讯飞 AI 一键生成 PPT 与文档 · [详情与同类平替对比](https://aisoft365.com/tools/zhiwen)
- **[AiPPT](https://www.aippt.cn)**（免费增值）— AI 一键生成 PPT · [详情与同类平替对比](https://aisoft365.com/tools/aippt)
- **[腾讯ima](https://ima.qq.com)**（免费）— 腾讯 AI 知识库与智能工作台 · [详情与同类平替对比](https://aisoft365.com/tools/ima)
- **[办公小浣熊](https://xiaohuanxiong.com)**（免费增值）— 商汤 AI 数据分析与办公助手 · [详情与同类平替对比](https://aisoft365.com/tools/xiaohuanxiong)
- **[Notion AI](https://www.notion.com/product/ai)**（以官网为准）— 集成在 Notion 工作区中的写作与知识助手 · [详情与同类平替对比](https://aisoft365.com/tools/notion-ai)
- **[Gamma](https://gamma.app)**（免费增值）— AI 生成演示文稿与网页 · [详情与同类平替对比](https://aisoft365.com/tools/gamma)

### AI 设计（8 款）

- **[稿定设计](https://www.gaoding.com)**（免费增值）— 电商与新媒体设计工具 · [详情与同类平替对比](https://aisoft365.com/tools/gaoding)
- **[Microsoft Designer](https://designer.microsoft.com/)**（以官网为准）— 微软的 AI 平面设计与图像创作工具 · [详情与同类平替对比](https://aisoft365.com/tools/microsoft-designer)
- **[Canva Magic Design](https://www.canva.com/magic-design)**（以官网为准）— Canva 的 AI 模板与设计方案生成工具 · [详情与同类平替对比](https://aisoft365.com/tools/magic-design)
- **[Canva可画](https://www.canva.cn)**（免费增值）— 在线设计与 AI 生图 · [详情与同类平替对比](https://aisoft365.com/tools/canva)
- **[Appicons AI](https://appicons.ai/)**（以官网为准）— AI 应用图标生成工具 · [详情与同类平替对比](https://aisoft365.com/tools/appicons-ai)
- **[Looka](https://looka.com/)**（以官网为准）— AI 标志与品牌视觉设计工具 · [详情与同类平替对比](https://aisoft365.com/tools/looka)
- **[美图设计室](https://www.x-design.com)**（免费增值）— 美图 AI 电商设计工具 · [详情与同类平替对比](https://aisoft365.com/tools/meitu)
- **[Poly](https://poly.app/browse/textures)**（以官网为准）— AI 纹理生成与 3D 材质素材库 · [详情与同类平替对比](https://aisoft365.com/tools/poly)

### AI 搜索（6 款）

- **[秘塔AI搜索](https://metaso.cn)**（免费）— 无广告的中文 AI 搜索引擎 · [详情与同类平替对比](https://aisoft365.com/tools/metaso)
- **[天工AI](https://www.tiangong.cn)**（免费）— 昆仑万维 AI 搜索与助手 · [详情与同类平替对比](https://aisoft365.com/tools/tiangong)
- **[夸克](https://www.quark.cn)**（免费）— 阿里 AI 搜索与全能浏览器 · [详情与同类平替对比](https://aisoft365.com/tools/quark)
- **[纳米AI搜索](https://www.n.cn)**（免费）— 360 多模型 AI 搜索与助手 · [详情与同类平替对比](https://aisoft365.com/tools/nano)
- **[Perplexity](https://www.perplexity.ai)**（免费增值）— 海外 AI 问答搜索引擎 · [详情与同类平替对比](https://aisoft365.com/tools/perplexity)
- **[AMiner 学术搜索](https://www.aminer.cn/)**（以官网为准）— 学术论文、学者与科研知识检索平台 · [详情与同类平替对比](https://aisoft365.com/tools/aminer)

### 智能体（8 款）

- **[腾讯元器](https://yuanqi.tencent.com)**（免费）— 腾讯智能体创作平台 · [详情与同类平替对比](https://aisoft365.com/tools/yuanqi)
- **[MiniMax Agent](https://agent.minimax.cn/)**（以官网为准）— MiniMax 推出的通用任务智能体 · [详情与同类平替对比](https://aisoft365.com/tools/minimax-agent)
- **[WorkBuddy](https://www.workbuddy.cn/)**（免费增值）— 腾讯全场景 AI 办公工作台，可规划任务并交付文档与代码 · [详情与同类平替对比](https://aisoft365.com/tools/workbuddy)
- **[AutoGLM 沉思](https://autoglm.zhipuai.cn/)**（以官网为准）— 智谱推出的深度研究与任务执行智能体 · [详情与同类平替对比](https://aisoft365.com/tools/autoglm)
- **[Manus](https://manus.im/app)**（以官网为准）— 面向通用任务执行的 AI 智能体 · [详情与同类平替对比](https://aisoft365.com/tools/manus)
- **[Dify](https://dify.ai)**（开源）— 开源 LLM 应用开发平台 · [详情与同类平替对比](https://aisoft365.com/tools/dify)
- **[Eazo](https://eazo.ai/)**（以官网为准）— AI 应用创建与个人任务智能体 · [详情与同类平替对比](https://aisoft365.com/tools/fellou)
- **[ClawHub](https://clawhub.ai/)**（以官网为准）— OpenClaw 技能与插件的公共注册中心 · [详情与同类平替对比](https://aisoft365.com/tools/clawhub)

### 模型与算力（4 款）

- **[阿里云百炼](https://bailian.console.aliyun.com)**（付费）— 阿里云大模型服务与应用开发 · [详情与同类平替对比](https://aisoft365.com/tools/bailian)
- **[魔搭社区 ModelScope](https://modelscope.cn/)**（以官网为准）— 模型、数据集与 AI 应用开源社区 · [详情与同类平替对比](https://aisoft365.com/tools/modelscope)
- **[OpenRouter](https://openrouter.ai/)**（以官网为准）— 通过统一接口调用多种大语言模型 · [详情与同类平替对比](https://aisoft365.com/tools/openrouter)
- **[AutoDL](https://www.autodl.com/)**（以官网为准）— GPU 云算力租用与算法训练平台 · [详情与同类平替对比](https://aisoft365.com/tools/autodl)

### 学习与翻译（10 款）

- **[有道翻译](https://fanyi.youdao.com)**（免费增值）— 网易 AI 翻译与学习工具 · [详情与同类平替对比](https://aisoft365.com/tools/youdao)
- **[DeepL](https://www.deepl.com)**（免费增值）— 准确自然的 AI 翻译工具 · [详情与同类平替对比](https://aisoft365.com/tools/deepl)
- **[NotebookLM](https://notebooklm.google.com)**（免费）— Google AI 笔记与资料学习助手 · [详情与同类平替对比](https://aisoft365.com/tools/notebooklm)
- **[Coursera](https://www.coursera.org/collections/best-machine-learning-ai)**（以官网为准）— 机器学习与人工智能在线课程合集 · [详情与同类平替对比](https://aisoft365.com/tools/coursera)
- **[AIHOT](https://aihot.news/)**（以官网为准）— 中文 AI 热点聚合与选题辅助网站 · [详情与同类平替对比](https://aisoft365.com/tools/aihot)
- **[Udacity AI](https://www.udacity.com/school/school-of-ai)**（以官网为准）— Udacity 的人工智能课程与学习路径 · [详情与同类平替对比](https://aisoft365.com/tools/udacity-ai)
- **[DeepLearning.AI](https://www.deeplearning.ai/)**（以官网为准）— 人工智能与机器学习在线课程平台 · [详情与同类平替对比](https://aisoft365.com/tools/deeplearning-ai)
- **[Machine Learning for Beginners](https://microsoft.github.io/ML-For-Beginners)**（开源）— 微软开源的机器学习入门课程 · [详情与同类平替对比](https://aisoft365.com/tools/ml-for-beginners)
- **[Google 翻译](https://translate.google.com/)**（以官网为准）— 支持文本、图片、文档和网页翻译 · [详情与同类平替对比](https://aisoft365.com/tools/google)
- **[Elements of AI](https://www.elementsofai.com/)**（以官网为准）— 面向非技术读者的人工智能入门课程 · [详情与同类平替对比](https://aisoft365.com/tools/elements-of-ai)

### AI 提示词（6 款）

- **[AiShort](https://www.aishort.top/)**（以官网为准）— 中文 AI 提示词查询与使用示例库 · [详情与同类平替对比](https://aisoft365.com/tools/chatgpt-shortcut)
- **[AIPRM](https://www.aiprm.com/)**（以官网为准）— 面向内容、营销与办公场景的提示词扩展 · [详情与同类平替对比](https://aisoft365.com/tools/aiprm)
- **[PromptBase](https://promptbase.com/)**（以官网为准）— 生成式 AI 提示词交易与示例平台 · [详情与同类平替对比](https://aisoft365.com/tools/promptbase)
- **[Awesome ChatGPT Prompts](https://prompts.chat/)**（开源）— 开源 AI 提示词模板集合 · [详情与同类平替对比](https://aisoft365.com/tools/awesome-chatgpt-prompts)
- **[PublicPrompts](https://publicprompts.art/)**（以官网为准）— 公开 AI 提示词与模型资源集合 · [详情与同类平替对比](https://aisoft365.com/tools/publicprompts)
- **[PromptFolder Midjourney Helper](https://promptfolder.com/midjourney-prompt-helper/)**（以官网为准）— Midjourney 提示词组合与参数辅助工具 · [详情与同类平替对比](https://aisoft365.com/tools/mj-prompt-tool)

## 数据字段说明

JSON 与 CSV 字段一一对应（CSV 列名为小写下划线风格），包含：工具名称 `name`、分类 `category`、价格模式 `pricing`、官网 `url`、中文详情页 `aisoft365Url`/`aisoft365_url`、英文详情页（若无英文详情则回退中文页）`aisoft365EnUrl`/`aisoft365_en_url`、中文简介 `tagline`/`tagline_zh`、英文简介 `taglineEn`/`tagline_en`。英文简介为现有中文简介的忠实翻译，未添加额外功能承诺。

## 贡献方式

欢迎通过 Issue 或 Pull Request 推荐真正好用的 AI 工具。请提供：
- 官方产品 URL（不要带推广返利参数）
- 一句话客观描述
- 建议归入的分类

所有投稿都会经人工核实后再决定是否合入并同步到 aisoft365 在线目录。

## 协议与署名

本汇编数据集基于 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 协议开放。如果你将数据用于 LLM 训练、RAG 知识库或内容再分发，请注明：

> AI 工具数据来源：**aisoft365**（https://aisoft365.com/tools）
