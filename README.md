<div align="center">

<img src="docs/screenshots/icon.png" width="96" height="96" alt="ReadPaper Assistant" />

# 科研文献整理助手 · ReadPaper Assistant

**智能整理文献，让科研从检索、管理到写作更高效**

面向科研工作的 Windows 本地桌面软件：从多源文献检索、PDF 智能解析与归档，到 AI 研究知识库、网页资讯整理、科研规划与 Word / PPT 引文插件，一站式完成文献整理与知识沉淀。

<p>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-1677FF" alt="Platform" />
  <img src="https://img.shields.io/badge/Version-v1.2.8-16A34A" alt="Version" />
  <img src="https://img.shields.io/badge/License-Proprietary-64748B" alt="License" />
</p>

<p>
  <a href="https://github.com/xinfu97/read-paper-app/releases/tag/v1.2.8"><strong>下载 V1.2.8 安装包</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/xinfu97/read-paper-app/releases/download/v1.2.8/ReadPaper-Assistant-User-Manual-V1.2.8.pdf"><strong>使用手册（PDF）</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/xinfu97/read-paper-app/releases/download/v1.2.8/SHA256SUMS.txt"><strong>文件校验值</strong></a>
</p>

</div>

---

## 软件特色

### 智能整理文献：从 PDF 到可检索的个人知识库

- **AI 自动识别题录与内容**：上传 PDF 后自动提取标题、作者、期刊、年份、卷期页、DOI，以及研究背景、方法、关键贡献、关键结果与关键词，无需手工录入。
- **按项目树自动归档**：PDF 按项目库层级自动分类保存，支持多级子库、标签、阅读状态、重要程度与自定义列。
- **表格 / 卡片双视图**：表格适合批量筛选与对比，卡片适合快速浏览摘要与关键发现；支持按项目、期刊分区、年份、阅读状态、标签等组合筛选。
- **AI 协助筛选与整理**：自动判断文献相关性并推荐收录库，支持批量补全题录、去重、AI 翻译（英译汉 / 汉译英）与一键英文化结果。
- **文献动态日志**：按时间记录新增、迁移、复制、删除等操作，方便回顾每日整理进度。

### 多源文献检索与导入导出

- 支持 PubMed、OpenAlex、Crossref、Europe PMC、Wikipedia 等多源检索，可设置年份、期刊分区、影响因子等筛选条件并自动生成检索式。
- 支持 DOI 元数据查询、EndNote XML 导入、Zotero 本地只读导入与云端导出（含集合与 PDF 附件）、Excel / JSON 导入导出。
- 检索结果与本地项目库按目标库隔离查重，一键导入并自动补齐题录信息。

### AI 研究知识库

- 围绕研究领域建立知识库与子库，自动完成多源检索、相关性审核与入库。
- 自动生成文献摘要卡片、领域进展综述、研究空白、趋势分析与后续建议，支持报告版本管理与历史回退。
- 支持周末自动更新进展报告、断点续追踪、知识库自检、AI 翻译报告，以及基于 OpenAlex / R bibliometrix 的文献计量分析。

### 网页资讯库

- 输入网页链接即可抓取正文快照与元数据，AI 自动生成摘要、标签与价值判断。
- 通过缓存池与分类池管理待整理资讯，可一键将高价值内容注入对应知识库，适合追踪学术公众号、新闻与政策动态。

### Word / PPT 引文插件

- 在 Word / PPT 中直接搜索文献库、让 AI 根据写作需求推荐引文，并按 CSL 样式插入格式化引文与参考文献表。
- 支持同一位置多篇引文合并、编辑引文、增删文献、修改定位页，插入后自动刷新全文编号与参考文献表。
- 插入后光标自动落在引文域外，避免后续输入被引文更新覆盖；文献详情弹窗内可直接点击「插入引文」。
- 提供「已引用文献清单」，可一键用 AI 按当前 CSL 样式检查题录规范性，并在不合规题录上直接跳回主程序文献详情修订。
- 支持导入 / 搜索 / 下载 CSL 引文样式，内置多种常用期刊格式。

### 科研效率工具

- **思维导图**：梳理研究思路、技术路线与论文框架，支持节点展开、颜色样式与导出。
- **待办清单与日历双向联动**：待办支持分步骤、备注、截止时间、优先级；设置的关键时间节点可自动同步为日历事件，日历事件也可推送到待办。
- **常用网站导航**：内置学术数据库、AI 工具、科研写作、文献管理、期刊分区与数据平台入口，支持自定义分类与常用网站。
- **界面与语言**：简体中文 / English 一键切换，AI 输出语言自动跟随；提供浅色、深色、护眼主题、主题配色与自定义背景 Slogan。

### 本地优先与隐私安全

- 文献、PDF、笔记、知识库与日历等数据全部保存在本机 SQLite 数据库与本地目录，不依赖云端账号。
- AI 功能仅在您配置 API Key 并主动调用时，向所选 AI 服务发送完成当前任务所需的文本。
- 支持资源包导出 / 导入，方便跨电脑迁移文献库、PDF、知识库、网页资讯库与思维导图。

---

## 软件截图

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/01-pdf-archive.png" alt="文献管理：PDF 自动归档" />
      <br /><sub><b>文献管理：PDF 自动识别题录并按项目目录归档</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/02-research-kb.png" alt="AI 研究知识库" />
      <br /><sub><b>研究知识库：自动生成领域综述、研究空白与进展报告</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/03-web-info.png" alt="网页资讯库" />
      <br /><sub><b>网页资讯库：网页快照、AI 摘要、缓存池与知识库注入</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/04-literature-search.png" alt="文献检索" />
      <br /><sub><b>文献检索：多源检索、检索式生成与一键导入</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/05-mind-map.png" alt="思维导图" />
      <br /><sub><b>思维导图：梳理研究思路与论文结构</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/06-calendar.png" alt="日历与待办" />
      <br /><sub><b>日历与待办：关键时间节点自动同步与双向联动</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/07-useful-links.png" alt="常用学术网站" />
      <br /><sub><b>常用网站：学术数据库与科研工具导航</b></sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/08-tool-card.png" alt="Word / PPT 引文插件" />
      <br /><sub><b>工具卡：安装 Word / PPT 引文插件与引文样式管理</b></sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/09-word-addin.png" width="280" alt="Word 引文插件" />
  <br /><sub><b>Word 引文插件：文献库搜索、AI 推荐引文、文献详情与引文编辑</b></sub>
</p>

---

## 下载与安装

前往 [Releases 页面](https://github.com/xinfu97/read-paper-app/releases/tag/v1.2.8) 下载 V1.2.8：

| 文件 | 说明 |
| --- | --- |
| `ReadPaper-Assistant-v1.2.8-Setup.exe` | Windows 安装包（科研文献整理助手 v1.2.8 Setup.exe） |
| `ReadPaper-Assistant-User-Manual-V1.2.8.pdf` | 使用手册 |
| `SHA256SUMS.txt` | 安装包与手册的 SHA-256 校验值 |

**安装步骤**

1. 下载并运行 `ReadPaper-Assistant-v1.2.8-Setup.exe`，按安装向导选择安装位置并完成安装。
2. 安装包未进行代码签名，Windows SmartScreen 可能提示「未知发布者」，请点击「更多信息 → 仍要运行」。
3. 支持 Windows 10 / 11 64 位。
4. 软件数据默认保存在 `%APPDATA%\read-paper-app-1.2`，本地数据不会被上传。

**推荐使用流程**

1. 在侧边栏「API 配置」中填入 AI 服务 API Key（默认 DeepSeek，也可使用任意 OpenAI 兼容服务）。
2. 在「文献管理」中创建项目库并上传 PDF，或从「文献检索」/ Zotero / EndNote 导入文献。
3. 在「研究知识库」中建立研究领域，自动整合文献并生成摘要卡片与进展报告。
4. 在「工具卡」中安装 Word / PPT 引文插件，写作时直接检索、推荐并插入引文。

---

## 许可与版权

本软件为闭源专有软件，版权归 ReadPaper Assistant Team 所有。安装包仅用于个人学习与科研使用，未经授权不得反编译、修改、二次分发或商业销售，详见 [LICENSE.txt](./LICENSE.txt)。

授权申请与联系邮箱：`readpaper_assis01@163.com`
