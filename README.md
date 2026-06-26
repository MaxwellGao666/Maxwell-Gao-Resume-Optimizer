# Maxwell Gao Resume Optimizer

> A TRAE Skill for AI-powered resume optimization with dynamic question-driven methodology.

---

## 📖 中文说明

### 简介

**Maxwell Gao Resume Optimizer** 是一个 TRAE Skill，封装了一套完整的简历优化工作流。它通过**动态提问驱动**的方式，从用户现有简历出发，逐步挖掘经历细节、量化成果、技术深度，最终输出两个版本：

1. **中文详细版简历** — 内容全面，适合国内求职和自动投递工具
2. **港式英文CV** — 一页纸 A4，bullet point + action verb + metric，适合香港/海外求职

### 核心理念

**每个人被问到的问题都不一样。**

问题不是固定题库，而是根据用户简历的具体内容**动态生成**：

- 简历里写了什么 → 深挖细节
- 简历里缺了什么 → 针对性补全
- 简历里模糊的地方 → 要求量化
- 用户的 GitHub / 作品集 → 发现可挖掘的项目

### 完整工作流（7 个阶段）

| 阶段 | 说明 |
|------|------|
| 1. 简历解析 | 读取 PDF/DOC/DOCX，分析结构，识别信息薄弱点 |
| 2. 素材收集 | 索要 GitHub 账号、作品集路径、求职目标 |
| 3. 外部挖掘 | 抓取 GitHub 仓库、读取本地项目文件 |
| 4. 动态提问 | 根据简历内容生成 20 个针对性问题 |
| 5. 中文简历 | 生成结构完整的 Word 文档 |
| 6. 港式CV | 生成符合香港标准的一页纸 A4 英文 CV |
| 7. 清理与PDF | 去除 AI 水印，转换为 PDF |

### 文件结构

```
maxwell-gao-resume-optimizer/
├── SKILL.md                    # 主 Skill 定义文件
├── README.md                   # 本文件
├── LICENSE                     # MIT 许可证
├── .gitignore                  # Git 忽略规则
└── references/
    ├── chinese-cv-template.md # 中文简历模板与规范
    ├── hk-cv-template.md       # 港式CV模板与规范
    └── question-bank.md        # 动态提问方法论
```

### 安装教程

#### 方式一：在 TRAE 中使用（推荐）

1. **克隆仓库**
   ```bash
   git clone https://github.com/MaxwellGao666/Maxwell-Gao-Resume-Optimizer.git
   ```

2. **复制 Skill 到你的项目**

   将整个 `maxwell-gao-resume-optimizer` 文件夹复制到你项目的 `.trae/skills/` 目录下：
   ```
   你的项目/
   └── .trae/
       └── skills/
           └── maxwell-gao-resume-optimizer/
               ├── SKILL.md
               ├── README.md
               ├── LICENSE
               ├── .gitignore
               └── references/
                   ├── chinese-cv-template.md
                   ├── hk-cv-template.md
                   └── question-bank.md
   ```

3. **重启 TRAE** — Skill 会自动加载。

4. **开始使用** — 在 TRAE 对话中直接说"帮我优化简历"即可触发。

#### 方式二：在其他 AI 助手中使用

`SKILL.md` 文件包含完整的工作流定义。你可以将其内容复制到任何支持自定义 Prompt 的 AI 助手中使用（如 ChatGPT、Claude、Cursor 等）。

### 使用教程

#### 第一步：准备你的简历

准备好你现有的简历文件，支持以下格式：
- PDF（使用 `pdfplumber` 提取文本）
- DOC（使用 `win32com` 转换后读取）
- DOCX（直接读取）

#### 第二步：提供补充素材（可选但推荐）

为了更好地优化你的简历，建议提供以下信息：

| 素材 | 说明 | 示例 |
|------|------|------|
| GitHub 账号 | 用于挖掘公开仓库的项目亮点 | `MaxwellGao666` |
| 作品集/项目文件夹 | 用于读取作业、报告、README 等 | `D:\Assignment` |
| 求职目标 | 不同方向侧重不同 | 算法/AI开发/数据分析/全栈 |
| 获奖证书 | 补充获奖细节 | 比赛证书、专利等 |

#### 第三步：回答 20 个动态问题

Skill 会根据你的简历内容**动态生成 20 个针对性问题**。这些问题不会和其他人一样，因为它们是基于你简历中的具体内容生成的。

问题示例（因简历而异）：
- "您在 XX 公司做的 XX 项目，具体提升了多少性能/效率？"
- "您的 GitHub 上有 X 个仓库，XX 项目的训练成果如何？"
- "您列了 TensorFlow 技能，能用它做过什么具体项目吗？处理过多大规模的数据？"
- "您从工商管理转到 AI 方向的原因是什么？这段心路可以写进自我评价。"

#### 第四步：获取优化后的简历

回答完问题后，Skill 会生成两个文件：

1. **中文详细版**：`姓名-个人简历-最终优化版.docx`
   - 包含：基本信息、教育背景、工作经历、项目经验、获奖经历、专业技能、语言能力、技术社区、自我评价
   - 字体：中文 Microsoft YaHei，英文 Arial
   - 适合：国内求职、自动投递工具

2. **港式英文CV**：`Name - Hong Kong CV.docx` / `.pdf`
   - 严格一页纸 A4
   - 10-11pt 字体，Action verb + Metric 风格
   - 适合：香港/海外求职

#### 第五步：检查与迭代

检查生成的简历，如果需要调整可以继续对话修改，例如：
- "把雅思分数改成 6.5"
- "工作性质改成全职"
- "AI 工具名称更新一下"

### 关键特性

- **动态提问** — 每个用户的问题组合都不同，基于简历内容个性化生成
- **GitHub 集成** — 自动抓取并分析公开仓库的 README 和项目信息
- **本地文件挖掘** — 读取课程作业、项目报告、README 等本地文件
- **港式CV标准** — 遵循香港官方 CV 指南（一页纸、Action verb + Metric）
- **水印去除** — 自动去除 AI 生成的水印
- **PDF 转换** — 使用 Microsoft Word 或 LibreOffice 转换为 PDF

### 技术栈

| 组件 | 技术 |
|------|------|
| PDF 解析 | pdfplumber (Python) |
| DOCX 生成 | docx-js (Node.js) 或 python-docx (Python) |
| DOC 转换 | win32com.client (Microsoft Word COM) |
| PDF 转换 | win32com.client 或 LibreOffice |
| GitHub 抓取 | WebFetch 工具 |

### 参考资源

- [香港CV写作指南](https://www.studyin.hk/zh-cn/posts/career-resume-cv/) — 香港官方简历写作标准

---

## 📖 English Documentation

### Overview

**Maxwell Gao Resume Optimizer** is a TRAE Skill that encapsulates a complete resume optimization workflow. It uses a **dynamic question-driven** approach, starting from the user's existing resume, progressively mining experience details, quantified achievements, and technical depth, ultimately producing two outputs:

1. **Detailed Chinese Resume** — comprehensive content, suitable for domestic job hunting and auto-submission tools
2. **Hong Kong English CV** — one-page A4, bullet point + action verb + metric style, suitable for HK/overseas job hunting

### Core Philosophy

**Every person gets asked different questions.** Questions are not from a fixed bank but are **dynamically generated** based on the specific content of the user's resume:

- What the resume already mentions → dig deeper for details
- What the resume is missing → ask targeted questions to fill gaps
- What's vague in the resume → request quantification
- User's GitHub/portfolio → discover projects worth highlighting

### Workflow (7 Phases)

| Phase | Description |
|-------|-------------|
| 1. Resume Parsing | Read PDF/DOC/DOCX, analyze structure, identify gaps |
| 2. Material Collection | Request GitHub account, portfolio path, job target |
| 3. External Mining | Fetch GitHub repos, read local project files |
| 4. Dynamic Q&A | Generate 20 personalized questions based on resume content |
| 5. Chinese Resume | Generate detailed Word document with full structure |
| 6. HK English CV | Generate one-page A4 CV following HK standards |
| 7. Cleanup & PDF | Remove AI watermarks, convert to PDF |

### File Structure

```
maxwell-gao-resume-optimizer/
├── SKILL.md                    # Main skill definition
├── README.md                   # This file
├── LICENSE                     # MIT License
├── .gitignore                  # Git ignore rules
└── references/
    ├── chinese-cv-template.md # Chinese resume template & guidelines
    ├── hk-cv-template.md       # Hong Kong CV template & guidelines
    └── question-bank.md        # Dynamic question methodology
```

### Installation

#### Option 1: Use in TRAE (Recommended)

1. **Clone the repository**
   ```bash
   git clone https://github.com/MaxwellGao666/Maxwell-Gao-Resume-Optimizer.git
   ```

2. **Copy the Skill to your project**

   Copy the entire `maxwell-gao-resume-optimizer` folder to your project's `.trae/skills/` directory:
   ```
   your-project/
   └── .trae/
       └── skills/
           └── maxwell-gao-resume-optimizer/
               ├── SKILL.md
               ├── README.md
               ├── LICENSE
               ├── .gitignore
               └── references/
                   ├── chinese-cv-template.md
                   ├── hk-cv-template.md
                   └── question-bank.md
   ```

3. **Restart TRAE** — the skill will be automatically loaded.

4. **Start using** — simply say "help me optimize my resume" in TRAE chat.

#### Option 2: Use with Other AI Assistants

The `SKILL.md` file contains the complete workflow definition. You can copy its content into any AI assistant that supports custom prompts (e.g., ChatGPT, Claude, Cursor).

### Usage Tutorial

#### Step 1: Prepare Your Resume

Have your existing resume file ready. Supported formats:
- PDF (extracted via `pdfplumber`)
- DOC (converted via `win32com`)
- DOCX (read directly)

#### Step 2: Provide Supplementary Materials (Optional but Recommended)

To better optimize your resume, consider providing:

| Material | Description | Example |
|----------|-------------|---------|
| GitHub account | For mining public repo highlights | `MaxwellGao666` |
| Portfolio folder | For reading assignments, reports, READMEs | `D:\Assignment` |
| Job target | Different directions need different emphasis | Algorithm/AI Dev/Data/Full-stack |
| Certificates | Supplement award details | Competition certs, patents |

#### Step 3: Answer 20 Dynamic Questions

The Skill will **dynamically generate 20 personalized questions** based on your resume content. These questions will be unique to you — no two users get the same set.

Example questions (vary by resume):
- "In your XX project at XX company, how much performance/efficiency did you improve?"
- "You have X repos on GitHub — what were the training results for the XX project?"
- "You listed TensorFlow as a skill — what specific projects have you built with it? What scale of data?"
- "What motivated your transition from Business Administration to AI? This story can go in your self-evaluation."

#### Step 4: Get Your Optimized Resumes

After answering the questions, the Skill generates two files:

1. **Chinese Detailed Version**: `Name-个人简历-最终优化版.docx`
   - Includes: Basic info, education, work experience, projects, awards, skills, languages, tech community, self-evaluation
   - Fonts: Chinese Microsoft YaHei, English Arial
   - Suitable for: Domestic job hunting, auto-submission tools

2. **Hong Kong English CV**: `Name - Hong Kong CV.docx` / `.pdf`
   - Strictly one-page A4
   - 10-11pt font, Action verb + Metric style
   - Suitable for: HK/overseas job hunting

#### Step 5: Review and Iterate

Review the generated resumes. You can continue the conversation to make adjustments:
- "Change IELTS score to 6.5"
- "Update work status to full-time"
- "Update AI tool names to the latest versions"

### Key Features

- **Dynamic questioning** — no two users get the same set of questions
- **GitHub integration** — automatically fetches and analyzes public repositories
- **Local file mining** — reads course assignments, project reports, READMEs
- **HK CV standards** — follows official Hong Kong CV guidelines (one-page, action verb + metric)
- **Watermark removal** — automatically removes AI-generated watermarks from output files
- **PDF conversion** — converts final DOCX to PDF using Microsoft Word or LibreOffice

### Tech Stack

| Component | Technology |
|-----------|------------|
| PDF parsing | pdfplumber (Python) |
| DOCX generation | docx-js (Node.js) or python-docx (Python) |
| DOC conversion | win32com.client (Microsoft Word COM) |
| PDF conversion | win32com.client or LibreOffice |
| GitHub fetching | WebFetch tool |

### References

- [Hong Kong CV Guide](https://www.studyin.hk/zh-cn/posts/career-resume-cv/) — Official HK CV writing standards

---

## License

MIT License — see [LICENSE](LICENSE) for details.

## Author

**Maxwell Gao** (高灵均)
- GitHub: [@MaxwellGao666](https://github.com/MaxwellGao666)
- Email: 1416563641@qq.com
