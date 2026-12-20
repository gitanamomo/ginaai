# Gina AI · AI 灵感工具箱

[线上首页](https://gitanamomo.github.io/ginaai/) · [原版存档](https://gitanamomo.github.io/ginaai/index_archive_bd240de.html) · [逐项审计](AUDIT.md) · [原课程项目说明](https://github.com/gitanamomo/ginaai/blob/bd240de/README.md)

Final project for the [Building AI](https://buildingai.elementsofai.com/) course (University of Helsinki & MinnaLearn).

这是一个纯前端中文 AI 导航站，收录 96 个工具和 15 个学习入口。用户可以按用途查找工具、收藏常用条目，也可以在免费学习区从入门课程开始。课程资料可免费阅读或含免费内容，实验、证书、算力和模型调用可能收费。地区分类指平台归属，访问和价格以各官网为准。

## 运行和文件结构

下载仓库后双击 index.html，或在根目录运行 `python3 -m http.server 8080`，访问 http://localhost:8080/ 。无需安装依赖或构建。GitHub Pages 从 main 发布，保留 .nojekyll 和 assets 目录。

- `index.html` 包含样式、数据、搜索引擎和交互。点击资源卡片会回弹并在新窗口或标签页打开。支持系统减少动态效果偏好。
- `assets/` 存放本地 WebP 图标和 [Microsoft Fluent Emoji](https://github.com/microsoft/fluentui-emoji) 的 [MIT 许可](assets/LICENSE.txt)。
- `index_archive_bd240de.html` 是本次改版前线上首页的逐字节副本。index_light、index_dark、index_classic 和 aiwebsite_backup 为历史版本，链接可能失效。aiwebsite.html 转向新版。
- `scripts/check-links.mjs` 可用 Node.js 22 运行 `node scripts/check-links.mjs` 巡检。AUDIT.md 另记录本次 GET 请求结果与人工判断。

## 2026-12-19 改动与维护

1. index.html 第 8–110 行重做界面。以 `article:before` 绘制纸面，`article:after` 绘制胶带。手机横滑选分类，深色模式和收藏沿用 ginaai_theme 与 ginaai_favs_v2。数据只保存在当前浏览器。
2. 第 111、209 行的 TOOLS_DATA 和 LEARN_DATA 分别维护工具与课程。保留条目原 ID，新增条目使用唯一 ID 和 HTTPS 地址，icon 对应 assets 文件名，计数自动更新。示例字段为 `"cat": "chat", "icon": "robot"`。只有含免费档的工具标记 `"price": "free"`。新分类同时维护 CATEGORIES、pics 及工具和学习分类的分界。
3. 第 265 行起保留原 Building AI 算法。双语分词、同义词扩展、加权 TF-IDF 及余弦相似度为搜索排序，名称精确包含优先。相似工具按向量与分类等元数据取六个近邻。收藏推荐使用收藏工具的归一化向量质心，排除已收藏项。课程按关键词匹配。算法完全在浏览器运行，短查询或同义表达可能漏检。
4. render 负责筛选和纸签渲染，grid.onclick 处理收藏与相似工具；外链由 `target="_blank"` 在新标签打开，不再延时跳转。改动后检查手机和桌面布局、收藏刷新、无结果、外链与减少动态效果。只录入可信静态数据，名称与描述避免直接插入 HTML。
5. 本次从 115 个入口中撤下 4 个，更新 14 个地址。自动检查遇到 403、重定向或超时时需回看官网，不能仅凭状态码判定停服。站点不收集用户画像，访问第三方后适用对方的隐私政策。

## 2026-12-19 · 访问方式更新

- index.html 的 `networkMode(t)` 与 `networkBadge(t)` 给资源标注能否在中国大陆直接打开，只有两档：直连=可直接访问，需 VPN=通常无法直接访问。判定按访问域名的 `vpnHosts` 名单（Google、OpenAI、Claude、Meta、Grok、Poe、Hugging Face、Midjourney、Perplexity、Character.AI、Suno、You 等），命中标 VPN，其余标直连。没有逐条进行大陆多运营商实测，线路、地区与账号限制仍可能适用。
- 资源卡片与页脚外链使用 `target="_blank" rel="noopener noreferrer"`。浏览器决定新标签或独立窗口，筛选仍留在原页。
- 2026-12-20 由三档（直连/先试直连/可能需 VPN）简化为两档，去掉先试直连。
