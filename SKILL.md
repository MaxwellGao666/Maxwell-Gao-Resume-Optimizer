---
name: "maxwell-gao-resume-optimizer"
description: "Maxwell Gao简历优化专家：通过动态提问驱动的方式，从用户现有简历出发，针对性挖掘经历细节、量化成果、技术深度，最终输出中文详细版简历和港式英文精简版CV（一页纸）。适用于求职者简历升级、中英双语简历制作、港版CV生成场景。"
---

# Maxwell Gao Resume Optimizer

## 概述

本Skill封装了一套完整的简历优化工作流：从读取用户现有简历开始，通过**动态提问驱动**的方式逐步挖掘用户的经历细节、量化成果、技术深度，最终输出两个版本：
1. **中文详细版简历** — 内容全面，适合国内求职和自动投递工具
2. **港式英文CV** — 一页纸A4，bullet point + action verb + metric，适合香港/海外求职

## 核心理念

**每个人被问到的问题都不一样。** 问题不是固定题库，而是根据用户简历的具体内容**动态生成**：
- 简历里写了什么 → 深挖细节
- 简历里缺了什么 → 针对性补全
- 简历里模糊的地方 → 要求量化
- 用户的GitHub/作品集 → 发现可挖掘的项目

## 完整工作流

### 阶段一：简历读取与解析

1. **读取现有简历文件**（PDF/DOC/DOCX）
   - PDF：使用 `pdfplumber` 提取文本
   - DOC：使用 `win32com.client` 转换为 DOCX 后读取
   - DOCX：使用 `python-docx` 直接读取段落内容
2. **解析简历结构**，识别现有板块：教育背景、工作经历、项目经验、技能、获奖等
3. **记录当前内容基线**，识别三类信息薄弱点：
   - **缺失板块** — 简历完全没有的板块（如项目经验、技术社区）
   - **模糊描述** — 有板块但内容笼统（如"提升效率"无具体数字）
   - **潜在亮点** — 提到了但没展开的（如"参加过比赛"但无细节）

### 阶段二：素材收集

向用户索要以下素材（根据实际情况，不强制全部要求）：

1. **GitHub账号** — 用于挖掘 public 仓库的项目亮点
2. **作品集/项目文件夹路径** — 用于读取作业、报告、README等本地文件
3. **求职目标** — 纯算法？AI应用开发？数据分析？全栈？不同方向侧重点不同
4. **其他补充材料** — 获奖证书、项目截图、演示视频链接等

### 阶段三：外部素材挖掘（如有素材）

#### GitHub项目挖掘
如果用户提供了GitHub账号：
1. 使用 `WebFetch` 访问 `github.com/<username>?tab=repositories`
2. 逐个访问 public 仓库的 README
3. 提取技术栈、项目描述、使用的算法、训练成果
4. 识别 private 项目的存在（记录但无法访问）

#### 本地文件挖掘
如果用户提供了本地作业/项目文件夹路径：
1. 使用 `LS` 列出目录结构
2. 读取关键报告（PDF/DOCX/MD）
3. 提取课程名称、项目主题、技术细节、实验结果
4. 挖掘可写入简历的闪光点

### 阶段四：动态提问（20个针对性问题）

**关键：问题必须基于简历具体内容动态生成，不是固定题库。** 以下为提问方法论：

#### 提问生成原则

1. **针对简历中已有的内容深挖** — 不要问简历里没提到的无关内容
2. **针对缺失板块补全** — 发现缺什么就问什么
3. **针对模糊描述要求量化** — "提升了效率" → "提升了百分之多少？"
4. **针对GitHub/作品集中发现的项目追问** — README里写了PPO → 问训练成果
5. **避免千人一面** — 每个用户的问题组合都应不同

#### 提问维度框架（从中选取并定制化）

| 维度 | 触发条件 | 提问示例模板 |
|------|----------|-------------|
| **GPA策略** | GPA < 3.5 | "您的GPA为X.X，是否有特定课程成绩特别优秀，或者有学术项目可以展示？" |
| **工作量化** | 工作经历无数字 | "您在[公司]做的[项目]，具体提升了多少性能/效率？服务了多少用户？" |
| **比赛细节** | 有获奖但无细节 | "您参加的[比赛名]，具体赛题是什么？您负责什么角色？用了什么技术方案？" |
| **项目经验** | 缺少项目板块 | "您在学校或工作中是否独立完成过项目？课程作业、Kaggle、GitHub开源项目？" |
| **技能验证** | 列了技能但无项目支撑 | "您列了[技能]，能用它做过什么具体项目吗？处理过多大规模的数据？" |
| **职业转型** | 跨专业/跨方向 | "您从[专业A]转到[专业B]的原因是什么？这段心路可以写进自我评价。" |
| **技术深度** | 有相关项目但技术栈浅 | "除了[已知算法]，还了解或实践过其他算法吗？用过哪些深度学习框架？" |
| **模型部署** | 有AI/ML项目 | "您有过将模型部署到生产环境的经验吗？比如TensorRT、ONNX、Flask？" |
| **工作模式** | 有工作经历 | "项目周期多长？每周投入多少时间？团队几个人？您是唯一开发者吗？" |
| **AI辅助** | 算法/开发岗 | "是否使用过AI Agent辅助开发？效率提升如何量化？遇到什么问题？" |
| **开源贡献** | 有GitHub | "您的GitHub上有X个仓库，[项目A]的训练成果如何？[项目B]的准确率多少？" |
| **学术成果** | 港本港硕/海归 | "毕业论文/设计是什么主题？有没有发表过论文或专利？" |
| **Side Project** | 技术岗 | "除了课程和实习，有没有自己发起的个人项目？" |
| **求职方向** | 不明确 | "您主要投递什么类型的岗位？我可以调整技能排序和描述重点。" |
| **复现经验** | 提到GitHub学习 | "您从GitHub复现项目时，遇到过哪些困难？怎么解决的？" |
| **团队协作** | 有团队项目 | "这些项目中您负责哪部分？是独立完成还是团队协作？" |
| **工具更新** | AI工具相关 | "简历中的AI工具名称是否需要更新？如GPT→Code X，Claude 3→Claude Code？" |
| **软技能** | 有可挖掘的 | "您在[经历]中有没有展示过领导力/沟通能力/跨部门协作的具体案例？" |
| **未来规划** | 自我评价相关 | "未来1-2年的技术发展方向是什么？对哪个方向最感兴趣？" |
| **作品集补充** | 有本地文件 | "您的[文件夹]里有X个作业，[项目A]是否可以写进简历？[报告B]的结论是什么？" |

#### 动态提问的具体步骤

1. **通读简历全文 + GitHub/本地文件挖掘结果**
2. **按上述维度框架逐条检查**，记录每个维度的触发情况和具体问题
3. **筛选出最重要的20个问题**（不是30个全问，而是根据简历内容精选）
4. **每个问题都要个性化**，引用用户简历中的具体内容（公司名、项目名、技能名等）
5. **按逻辑分组呈现**：GitHub项目相关、技术深度、工作细节、学习经历、未来规划

### 阶段五：生成中文详细版简历

使用 `docx` (Node.js) 或 `python-docx` (Python) 生成Word文档。

**详细模板见 `references/chinese-cv-template.md`**

**结构：**
```
标题（姓名 + 个人简历）
基本信息（专业、联系方式、GitHub、现居地址、个人详情）
教育背景（学校 | 专业 | 学位 | 时间 + 主修课程 + GPA）
工作及实习经历（公司 | 职位 | 时间 + bullet points）
项目经验（项目名 | 角色 | 时间 + bullet points）
获奖经历（奖项 | 等级 | 时间）
专业技能（分类列出，每类加粗标题）
语言能力与技能认证
技术社区与学习习惯
自我评价（职业转型历程 + 核心优势）
```

**字体配置：**
- 中文：Microsoft YaHei
- 英文：Arial
- 标题：加粗，14pt（28 half-points）
- 正文：11pt（24 half-points）
- 页面：A4或US Letter，0.5-1英寸边距

### 阶段六：生成港式英文CV

参考港式CV标准：https://www.studyin.hk/zh-cn/posts/career-resume-cv/

**详细模板见 `references/hk-cv-template.md`**

**核心原则：**
- **一页纸A4**，绝对不超过
- **10-11pt字体**，1.5行距，紧凑排版
- **Action verb + Metric** 风格
- 从"负责什么"改为"完成了什么"

**标准结构：**
```
[NAME]
[Phone] | [Email] | [GitHub] | [Location] | [IANG Eligible]

EDUCATION
[University] | [Degree] in [Major] | [Dates] | GPA: [X.X]/4.0
• [Relevant Coursework]

EXPERIENCE
[Company] | [Title] | [Dates]
• [Action verb] + [What you did] + [Impact metric] + [Context]

SELECTED PROJECTS
[Project Name] | [Role] | [Dates]
• [Achievement with metric]

SKILLS
Languages: [Language] ([Level]) | ...
AI/ML: [Tools/Frameworks]
Full-Stack: [Tech Stack]
Data & Viz: [Tools]

AWARDS
• [Award] | [Level] | [Date]
```

**Bullet Point 写作公式：**
1. Action verb (Built, Architected, Developed, Trained, Deployed, Leveraged)
2. What you did (具体技术/模块/系统)
3. Impact metric (数字：%、$、人数、时间)
4. Context (应用场景/用户规模)

**港式CV常见错误避免：**
- ❌ "Responsible for..." → ✅ "Built... reducing... by X%"
- ❌ "Participated in 3 projects" → ✅ "Led implementation for 20+ users, 3 months ahead of schedule"
- ❌ "Good communication skills" → ✅ Omit（soft skills放cover letter）
- ❌ 2页纸 → ✅ 精简到1页
- ❌ 没有数字 → ✅ 加入具体数字（%、$、人数、时间）
- ❌ Cantonese, Mandarin, English → ✅ English (Fluent) | Mandarin (Native)

### 阶段七：水印去除与PDF转换

1. **去除水印**：
   - 解压DOCX（ZIP格式）
   - 删除 `word/header_watermark.xml`
   - 从 `word/_rels/document.xml.rels` 移除水印引用
   - 从 `[Content_Types].xml` 移除水印引用
   - 重新打包为DOCX

2. **转换为PDF**：
   - 优先使用 `win32com.client`（Microsoft Word）
   - 备选：LibreOffice (`soffice --headless --convert-to pdf`)

## 实用代码片段

### 读取DOCX内容
```python
from docx import Document
doc = Document('resume.docx')
for para in doc.paragraphs:
    if para.text.strip():
        print(para.text)
```

### 使用docx-js生成Word
```javascript
const { Document, Packer, Paragraph, TextRun } = require('docx');
const doc = new Document({
  styles: {
    default: {
      document: {
        run: {
          font: { ascii: "Arial", hAnsi: "Arial", eastAsia: "Microsoft YaHei" },
          size: 24  // 12pt
        }
      }
    }
  },
  sections: [{ children: [/* content */] }]
});
Packer.toBuffer(doc).then(buffer => fs.writeFileSync('output.docx', buffer));
```

### 去除DOCX水印
```python
import zipfile, shutil, os
import xml.etree.ElementTree as ET

# 解压 → 删除水印文件 → 修改rels → 重新打包
with zipfile.ZipFile(docx_path, 'r') as z:
    z.extractall(temp_dir)

# 删除水印文件
os.remove(os.path.join(temp_dir, 'word', 'header_watermark.xml'))

# 修改document.xml.rels
# 移除Target含"watermark"的Relationship
```

### 转换PDF
```python
import win32com.client
word = win32com.client.Dispatch("Word.Application")
word.Visible = False
doc = word.Documents.Open(input_docx)
doc.SaveAs(output_pdf, FileFormat=17)  # 17 = PDF
doc.Close()
word.Quit()
```

## 质量检查清单

### 中文详细版
- [ ] 所有工作经历都有bullet point
- [ ] 每条bullet尽可能包含量化数据
- [ ] 技能按类别分组，加粗标题
- [ ] 教育背景包含主修课程
- [ ] 项目经验至少4-6个
- [ ] 自我评价包含职业转型故事
- [ ] GitHub链接已添加
- [ ] 联系方式完整
- [ ] 字体统一（中文Microsoft YaHei，英文Arial）

### 港式英文CV
- [ ] **严格一页纸A4**
- [ ] 10-11pt字体
- [ ] 所有bullet以Action verb开头（过去式）
- [ ] 每条bullet都有metric（数字）
- [ ] 无soft skills（如"hard-working"）
- [ ] 语言能力标注level（Fluent/Native/Conversational）
- [ ] 公司英文名称准确（如GRGBanking不是GRG Banking）
- [ ] IANG Eligible标注（如适用）
- [ ] 无AI生成水印
- [ ] 已转换为PDF

## 注意事项

1. **公司名称翻译**：务必查证官方英文名，如"广电运通"是"GRGBanking"（做银行设备，不是银行）
2. **雅思分数**：用户说多少写多少，不要自行调整
3. **工作性质**：区分全职和实习，用户明确后才写入
4. **技术栈来源**：优先参考用户提供的README等实际项目文档
5. **AI工具名称**：及时更新为最新名称（如GPT→Code X，Claude 3→Claude Code）
6. **水印处理**：生成的DOCX可能带有AI水印，需检查并去除
7. **港式CV精简原则**：从中文版到英文版不是翻译，而是重新organize，保留最有impact的内容
8. **动态提问**：问题必须基于简历具体内容生成，不要使用固定题库，每个人的问题组合都应不同
