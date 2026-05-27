# paper-search-review

一个用于 Codex 的文献检索与文献 review skill。

它用于在用户明确调用 `paper-search-review` 时，辅助完成可追溯的论文检索、筛选、相关性评分、摘要/全文 review，并在当前工程目录生成中文 HTML 报告和文献元数据文件。

## 特点

- 不内置固定学科、固定研究对象或固定关键词
- 每次从用户当前请求中动态提取主题、关键词、同义词和筛选标准
- 默认检索来源为 Google Scholar、PubMed、bioRxiv
- 支持 `fast`、`standard`、`deep` 三种 review 深度
- 对所有检索文献进行 1-5 分相关性评分
- 输出中文单文件 HTML 报告、metadata CSV、included CSV、BibTeX 或 DOI CSV、search log

## 目录结构

```text
paper-search-review/
├── SKILL.md
├── templates/
│   └── paper_review_template.html
└── references/
    └── review_criteria.md
```

## 安装

将本目录复制到 Codex skills 目录：

```bash
cp -R paper-search-review ~/.codex/skills/
```

如果已经在当前仓库目录中，可以执行：

```bash
cp -R . ~/.codex/skills/paper-search-review
```

## 调用方式

示例：

```text
/skills paper-search-review
帮我 standard review <research topic> 相关论文
```

或：

```text
使用 paper-search-review skill，deep review <research question>
```

## 默认输出

- `paper_review_results.html`
- `paper_metadata.csv`
- `included_papers.csv`
- `searched_papers.bib` 或 `included_papers.bib`
- `doi_list.csv`
- `search_log.md`

默认 HTML 报告使用中文撰写；论文题名、作者、期刊、DOI、PMID、URL、BibTeX 等元数据保持原文。
