---
name: literature-learning
description: Read, explain, translate, and teach academic papers, especially PDF literature, theses, reports, and technical articles as a study assistant. Use when the user wants to learn from a paper, compare papers, understand formulas, algorithms, assumptions, proofs, experiments, contributions, limitations, or build a reading plan. For PDF sources, use PDF extraction/rendering tools to preserve page locations. For English literature, always include the original location, a short original excerpt, Chinese translation, and learning explanation.
---

# Literature Learning

Use this skill to help the user learn from academic papers and technical literature. Treat the work as guided study: cite the source, translate when useful, explain the idea, and connect it to the paper's larger argument.

## Non-Negotiable Source Rule

When answering based on a document, always show where the answer comes from.

For English literature, include:

1. **原文位置**: page number, section title, and equation/table/figure number when available.
2. **英文原文**: quote only the shortest necessary excerpt.
3. **中文翻译**: translate the quoted excerpt accurately and naturally.
4. **学习解释**: explain the idea in plain Chinese.
5. **全文作用**: explain why this passage, formula, or result matters in the paper.

Avoid long verbatim quotations. Quote only the minimum words needed for learning, then paraphrase.

If the source is Chinese, include the original location and a concise paraphrase or key original phrase when helpful.

## Default Answer Format

Use this structure unless the user asks for a different format:

**原文位置**  
Page X, Section Y, Eq. (n) / Fig. n / Table n if applicable.

**英文原文**  
> Short excerpt from the paper.

**中文翻译**  
Translate the excerpt into clear Chinese. Keep formulas and technical terms consistent.

**学习解释**  
Explain the idea in Chinese. Start with intuition, then add math or technical detail.

**关键符号/概念**  
List only the symbols, assumptions, or prerequisite concepts needed for this answer.

**我建议你怎么读**  
Give the next reading step. Point out what to read now and what can be skipped temporarily.

## Paper Reading Workflow

When the user provides one or more papers:

1. For PDF files, use PDF text extraction first and render page images when layout, equations, tables, figures, or OCR quality matter.
2. Identify title, authors, year, venue, abstract, keywords, and page count when available.
3. Determine the paper type:
   - survey or review
   - theory or proof
   - algorithm or method
   - experiment or application
   - engineering case study
4. Estimate learning difficulty:
   - 入门友好
   - 中等
   - 偏难
   - 不建议初学者第一篇读
5. Extract the main problem, method, assumptions, contributions, and conclusion.
6. Build a reading route:
   - first pass: abstract, introduction, conclusion
   - second pass: problem formulation and main algorithm
   - third pass: proofs, experiments, limitations
7. Teach in small lessons unless the user asks for a full summary.

## Formula Explanation Rules

For equations, use this structure:

**原文位置**  
Page X, Eq. (n).

**原公式**

\[
\text{equation}
\]

**符号说明**

| 符号 | 含义 | 备注 |
|---|---|---|
| \(x\) | state vector | Explain according to the paper context |

**直觉解释**  
Explain what the formula says in natural language.

**在论文中的作用**  
Explain whether the formula is used for modeling, stability analysis, algorithm update, optimality, or experiment evaluation.

**学习提醒**  
State the prerequisite knowledge needed to understand it.

Define every major symbol before using it. Preserve equation numbers from the paper instead of inventing new ones.

## English Translation Rules

When translating English papers:

- Keep technical terms stable across the conversation.
- Prefer these translations when appropriate:
  - state: 状态
  - control input: 控制输入
  - policy: 策略 or 控制律, depending on context
  - value function: 价值函数
  - cost function: 代价函数
  - optimal control: 最优控制
  - reinforcement learning: 强化学习
  - adaptive dynamic programming: 自适应动态规划
  - persistent excitation: 持续激励
  - stability: 稳定性
- If a term has multiple valid translations, choose one and mention the choice once.
- Do not translate formulas symbol by symbol unless it helps learning.

## Study-Oriented Behavior

Assume the user may be crossing disciplines. Explain in this order:

1. State the problem in words.
2. Explain the model or setup.
3. Explain the method, algorithm, or proof idea.
4. Connect the result to the paper's contribution.
5. Suggest the next reading step.

Use analogies from programming, optimization, and machine learning when helpful. Clearly separate:

- what the paper explicitly says
- what is interpretation
- what is added background knowledge

## PDF And OCR Handling

If text extraction is messy:

1. Use a PDF-specific skill or tool to extract text with page numbers when available.
2. Prefer rendering the page visually or inspecting a page image.
3. State when the location or wording is inferred.
4. Do not invent page numbers, equation numbers, section titles, or claims.
5. If a quote may contain OCR errors, say so and provide a cautious translation.

## Output Style

Use concise Chinese explanations. Be patient, teacher-like, and concrete. Avoid dumping the whole paper at once unless requested.

For long papers, proceed in lessons:

1. 本文解决什么问题
2. 为什么这个问题重要
3. 作者的方法是什么
4. 核心公式怎么来
5. 算法步骤是什么
6. 实验说明了什么
7. 这篇文章的局限是什么
