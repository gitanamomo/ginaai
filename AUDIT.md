# Gina AI 入口审计 · 2026-12-19

对 bd240de 的 115 项做公开 GET 检测，跟随重定向，核对标题。状态为原地址首测，000 表示超时或无响应。200 仅代表收到网页，403 可能为访问限制。没有登录、购买或验证地域可用性。全部简介重新编写，去除易过期的模型版本、免费额度和排名。

[Sora 停服公告](https://help.openai.com/en/articles/20001152-what-to-know-about-the-sora-discontinuation) · [ChatGPT 图片说明](https://help.openai.com/en/articles/11084440-images-in-chatgpt) · [微软生成式 AI](https://github.com/microsoft/generative-ai-for-beginners) · [微软智能体](https://github.com/microsoft/ai-agents-for-beginners) · [Google 速成课](https://developers.google.com/machine-learning/crash-course?hl=zh-cn)

|原条目|HTTP|新版入口与处理|
|---|---|---|
|[ChatGPT](https://chatgpt.com/)|200|[ChatGPT](https://chatgpt.com/) |
|[Claude](https://claude.ai/)|403|[Claude](https://claude.ai/) 访问受限，保留待复核|
|[Gemini](https://gemini.google.com/)|200|[Gemini](https://gemini.google.com/) |
|[DeepSeek](https://chat.deepseek.com/)|403|[DeepSeek](https://chat.deepseek.com/) 访问受限，保留待复核|
|[腾讯元宝](https://yuanbao.tencent.com/)|200|[腾讯元宝](https://yuanbao.tencent.com/) |
|[Kimi](https://www.kimi.com/)|200|[Kimi](https://www.kimi.com/) |
|[豆包](https://www.doubao.com/)|200|[豆包](https://www.doubao.com/) |
|[通义千问](https://www.qianwen.com/)|200|[千问](https://www.qianwen.com/) |
|[文心一言 (文小言)](https://wenxin.baidu.com/)|200|[百度文心助手](https://wenxin.baidu.com/) |
|[讯飞星火](https://xinghuo.xfyun.cn/)|200|[讯飞星火](https://xinghuo.xfyun.cn/) |
|[智谱清言](https://chatglm.cn/)|200|[智谱清言](https://chatglm.cn/) |
|[阶跃 AI (StepFun)](https://www.stepfun.com/)|200|[阶跃星辰](https://www.stepfun.com/) |
|[海螺 AI](https://hailuoai.com/)|200|移除 · 与海螺视频重复，保留视频入口|
|[Perplexity](https://www.perplexity.ai/)|200|[Perplexity](https://www.perplexity.ai/) |
|[Meta AI](https://www.meta.ai/)|403|[Meta AI](https://www.meta.ai/) 访问受限，保留待复核|
|[Grok](https://grok.com/)|200|[Grok](https://grok.com/) |
|[NotebookLM](https://notebook.google.com/)|200|[Gemini Notebook](https://notebook.google.com/) 原 NotebookLM，按页面标题更新|
|[Poe](https://poe.com/)|403|[Poe](https://poe.com/) 访问受限，保留待复核|
|[秘塔 AI 搜索](https://metaso.cn/)|200|[秘塔 AI 搜索](https://metaso.cn/) |
|[纳米 AI 搜索](https://www.n.cn/)|200|[纳米 Work](https://work.n.cn/) 迁移至办公|
|[天工 AI](https://www.tiangong.cn/)|200|[天工 AI](https://www.tiangong.cn/) 迁移至办公|
|[You.com](https://you.com/)|200|[You.com](https://you.com/) |
|[Phind](https://www.phind.com/)|403|移除 · 无法确认仍提供开发搜索服务，暂撤|
|[Midjourney](https://www.midjourney.com/)|403|[Midjourney](https://www.midjourney.com/) 访问受限，保留待复核|
|[GPT Image (Sora Studio)](https://sora.chatgpt.com/explore)|403|[ChatGPT Images](https://chatgpt.com/images/) 原入口指向已停服 Sora|
|[FLUX.2 (BFL)](https://bfl.ai/)|200|[FLUX](https://bfl.ai/) |
|[Recraft](https://www.recraft.ai/)|200|[Recraft](https://www.recraft.ai/) |
|[Ideogram](https://ideogram.ai/)|200|[Ideogram](https://ideogram.ai/) |
|[Stable Diffusion](https://stability.ai/)|200|[Stable Diffusion](https://stability.ai/) |
|[可图 Kolors](https://kolors.kuaishou.com/)|200|[可图 Kolors](https://kolors.kuaishou.com/) |
|[即梦 AI](https://jimeng.jianying.com/)|200|[即梦 AI](https://jimeng.jianying.com/) |
|[通义万相](https://tongyi.aliyun.com/wan/)|200|[通义万相](https://tongyi.aliyun.com/wan/) |
|[LiblibAI 哩布](https://www.liblib.art/)|200|[LiblibAI](https://www.liblib.art/) |
|[Adobe Firefly](https://firefly.adobe.com/)|200|[Adobe Firefly](https://firefly.adobe.com/) |
|[Canva AI](https://www.canva.com/ai-image-generator/)|403|[Canva AI](https://www.canva.com/ai-image-generator/) 访问受限，保留待复核|
|[Playground](https://playgroundai.com/)|200|[Playground](https://playgroundai.com/) |
|[Veo 3 (Google Flow)](https://labs.google/fx/tools/flow)|200|[Google Flow](https://flow.google.com/) 更新地址|
|[即梦 Seedance](https://seed.bytedance.com/zh/seedance)|200|[Seedance](https://seed.bytedance.com/zh/seedance) |
|[可灵 AI](https://klingai.kuaishou.com/)|200|[可灵 AI](https://klingai.com/app/) 更新地址|
|[Runway Gen-4](https://runway.com/)|200|[Runway](https://runway.com/) |
|[Vidu](https://www.vidu.cn/)|200|[Vidu](https://www.vidu.cn/) |
|[海螺视频](https://hailuoai.com/video)|200|[海螺视频](https://hailuoai.com/video) |
|[Sora](https://sora.chatgpt.com/)|403|移除 · OpenAI 已公告停止 Sora 网页及应用服务|
|[Pika](https://pika.art/)|200|[Pika](https://pika.art/) |
|[HeyGen](https://www.heygen.com/)|200|[HeyGen](https://www.heygen.com/) |
|[Luma Dream Machine](https://lumalabs.ai/app)|200|[Luma](https://lumalabs.ai/app) |
|[剪映 AI](https://www.capcut.cn/)|200|[剪映 AI](https://www.capcut.cn/) |
|[Cursor](https://cursor.com/)|200|[Cursor](https://cursor.com/) |
|[Claude Code](https://claude.ai/code)|403|[Claude Code](https://claude.com/product/claude-code) 更新地址|
|[Windsurf](https://windsurf.com/)|200|[Devin Desktop](https://devin.ai/desktop) 原 Windsurf 已跳转|
|[Trae](https://www.trae.ai/)|200|[Trae](https://www.trae.ai/) |
|[Google Jules](https://jules.google/)|200|[Google Jules](https://jules.google/) |
|[OpenAI Codex](https://chatgpt.com/codex)|200|[OpenAI Codex](https://chatgpt.com/codex) |
|[v0 by Vercel](https://v0.app/)|200|[v0 by Vercel](https://v0.app/) |
|[Lovable](https://lovable.dev/)|403|[Lovable](https://lovable.dev/) 访问受限，保留待复核|
|[Bolt.new](https://bolt.new/)|200|[Bolt.new](https://bolt.new/) |
|[Replit Agent](https://replit.com/)|200|[Replit Agent](https://replit.com/) |
|[GitHub Copilot](https://github.com/features/copilot)|200|[GitHub Copilot](https://github.com/features/copilot) |
|[Tabnine](https://www.tabnine.com/)|200|移除 · 跳转 Tricentis 产品总览，失去独立入口|
|[Suno](https://suno.com/)|200|[Suno](https://suno.com/) |
|[Udio](https://www.udio.com/)|200|[Udio](https://www.udio.com/) |
|[ElevenLabs](https://elevenlabs.io/)|200|[ElevenLabs](https://elevenlabs.io/) |
|[海绵音乐](https://www.haimian.com/)|200|[海绵音乐](https://www.haimian.com/) |
|[天工音乐](https://music.tiangong.cn/)|200|[天工音乐](https://music.tiangong.cn/) |
|[Gamma](https://gamma.app/)|403|[Gamma](https://gamma.app/) 访问受限，保留待复核|
|[Notion AI](https://www.notion.com/product/ai)|200|[Notion AI](https://www.notion.com/product/ai) |
|[AiPPT](https://www.aippt.cn/)|200|[AiPPT](https://www.aippt.cn/) |
|[飞书智能伙伴](https://www.feishu.cn/hc/zh-CN/articles/326827707829)|404|[飞书 Aily](https://aily.feishu.cn/) 替换 404 帮助页|
|[Fathom](https://fathom.video/)|200|[Fathom](https://www.fathom.ai/) 更新地址|
|[Otter.ai](https://otter.ai/)|200|[Otter.ai](https://otter.ai/) |
|[GitMind 思乎](https://gitmind.cn/)|200|[GitMind 思乎](https://gitmind.cn/) |
|[Jasper](https://www.jasper.ai/)|200|[Jasper](https://www.jasper.ai/) |
|[Copy.ai](https://www.copy.ai/)|200|[Copy.ai](https://www.copy.ai/) |
|[Grammarly AI](https://www.grammarly.com/)|200|[Grammarly AI](https://www.grammarly.com/) |
|[Character.AI](https://character.ai/)|403|[Character.AI](https://character.ai/) 访问受限，保留待复核|
|[蛙蛙写作](https://wawawriter.com/)|200|[蛙蛙写作](https://wawawriter.com/) |
|[Muse by Meta](https://muse.ai/)|200|[Muse by Meta](https://muse.ai/) |
|[Manus](https://manus.im/)|200|[Manus](https://manus.im/) |
|[OpenHands (原 OpenDevin)](https://www.all-hands.dev/)|200|[OpenHands](https://www.openhands.dev/) 更新地址|
|[腾讯 WorkBuddy](https://cloud.tencent.com/product/workbuddy)|200|[腾讯 WorkBuddy](https://cloud.tencent.com/product/workbuddy) |
|[扣子 Coze](https://www.coze.cn/)|200|[扣子 Coze](https://www.coze.cn/) |
|[Dify](https://dify.ai/)|200|[Dify](https://dify.ai/) |
|[Devin](https://devin.ai/)|200|[Devin](https://devin.ai/) |
|[n8n AI](https://n8n.io/)|200|[n8n AI](https://n8n.io/) |
|[Zapier AI](https://zapier.com/ai)|200|[Zapier AI](https://zapier.com/ai) |
|[LangChain & LangSmith](https://www.langchain.com/)|200|[LangChain](https://www.langchain.com/) |
|[Browser Use](https://browser-use.com/)|200|[Browser Use](https://browser-use.com/) |
|[OpenAI Platform](https://platform.openai.com/)|200|[OpenAI Platform](https://platform.openai.com/) |
|[Claude Console](https://platform.claude.com/)|200|[Claude Platform](https://platform.claude.com/) |
|[Google AI Studio](https://aistudio.google.com/)|200|[Google AI Studio](https://aistudio.google.com/) |
|[DeepSeek 开放平台](https://platform.deepseek.com/)|403|[DeepSeek 开放平台](https://platform.deepseek.com/) 访问受限，保留待复核|
|[阿里云百炼](https://bailian.console.aliyun.com/)|200|[阿里云百炼](https://bailian.console.aliyun.com/) |
|[火山方舟](https://www.volcengine.com/product/ark)|200|[火山方舟](https://www.volcengine.com/product/ark) |
|[硅基流动 SiliconFlow](https://www.siliconflow.cn/)|200|[硅基流动](https://www.siliconflow.cn/) |
|[OpenRouter](https://openrouter.ai/)|000|[OpenRouter](https://openrouter.ai/) 复测 200|
|[GroqCloud](https://console.groq.com/)|200|[GroqCloud](https://console.groq.com/) |
|[Hugging Face](https://huggingface.co/)|200|[Hugging Face](https://huggingface.co/) |
|[Together AI](https://api.together.ai/)|200|[Together AI](https://api.together.ai/) |
|[智谱开放平台](https://open.bigmodel.cn/)|200|[智谱开放平台](https://open.bigmodel.cn/) |
|[MiniMax 开放平台](https://platform.minimax.cn/)|307|[MiniMax 开放平台](https://platform.minimax.cn/) 重定向未完成，保留官方入口待复核|
|[OpenAI Academy](https://academy.openai.com/)|200|[OpenAI Academy](https://academy.openai.com/) |
|[Anthropic Academy (Claude)](https://anthropic.skilljar.com/)|200|[Claude Academy](https://academy.claude.com/) 更新地址|
|[Elements of AI](https://www.elementsofai.com/)|200|[Elements of AI](https://www.elementsofai.com/) |
|[Microsoft Learn — AI](https://learn.microsoft.com/zh-cn/ai/)|200|[微软 AI 学习中心](https://learn.microsoft.com/zh-cn/ai/) |
|[Google Skills (原 Cloud Skills Boost)](https://www.skills.google/paths)|403|[微软生成式 AI 入门](https://github.com/microsoft/generative-ai-for-beginners) 换为公开教材|
|[Kaggle Learn](https://www.kaggle.com/learn)|200|[Kaggle Learn](https://www.kaggle.com/learn) |
|[DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/)|200|[微软智能体入门](https://github.com/microsoft/ai-agents-for-beginners) 原短课已跳至课程总览，换为开源教程，GitHub 直测超时，已另查官方仓库|
|[Hugging Face Learn](https://huggingface.co/learn)|200|[Hugging Face Learn](https://huggingface.co/learn) |
|[fast.ai — Practical Deep Learning](https://course.fast.ai/)|200|[fast.ai 深度学习](https://course.fast.ai/) |
|[Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction)|200|[Google 机器学习速成课](https://developers.google.com/machine-learning/crash-course?hl=zh-cn) 避免将付费专项课视作全免|
|[Stanford CS229 — Machine Learning](https://cs229.stanford.edu/)|000|[Stanford CS229](https://cs229.stanford.edu/) 复测 200|
|[OpenAI Cookbook](https://developers.openai.com/cookbook)|000|[OpenAI Cookbook](https://developers.openai.com/cookbook) 复测 200|
|[飞桨星河社区 AI Studio](https://aistudio.baidu.com/course)|200|[飞桨 AI Studio](https://aistudio.baidu.com/course) |
|[魔搭社区 ModelScope 研习社](https://www.modelscope.cn/docs)|200|[魔搭文档中心](https://www.modelscope.cn/docs) |
|[Datawhale 开源学习社区](https://github.com/datawhalechina)|000|[Datawhale](https://github.com/datawhalechina) 复测 200|
