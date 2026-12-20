> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# 量化笔试面试指南

**6 个专题，588 道题。** 面向国内量化私募研究岗实习与校招。每个专题都配有讲解和题库，答案默认折叠，方便先独立推导，再对照解析。

[在线阅读](https://jqw2006.github.io/quant-interview-guide/)　·　[认识量化行业](docs/industry.md)　·　[从一道概率题开始](#先试一题)

## 按专题复习

点击专题名读讲解，点击题数直接做题。

| 专题 | 覆盖内容 | 题库 |
| --- | --- | ---: |
| [概率论](docs/probability/notes.md) | 条件概率、期望、马尔可夫链 | [110 题](docs/probability/problems.md) |
| [统计与计量](docs/statistics/notes.md) | 假设检验、回归、时间序列 | [90 题](docs/statistics/problems.md) |
| [编程与算法](docs/programming/notes.md) | 数据结构、Python、C++ | [102 题](docs/programming/problems.md) |
| [数学与智力题](docs/math/notes.md) | 线性代数、优化、费米估算 | [104 题](docs/math/problems.md) |
| [机器学习](docs/machine-learning/notes.md) | 正则化、树模型、时序验证 | [99 题](docs/machine-learning/problems.md) |
| [金融常识](docs/finance/notes.md) | 交易制度、因子、期权定价 | [83 题](docs/finance/problems.md) |

## 先试一题

一副 54 张的扑克牌，含大王和小王。洗匀后平均分成三份，大小王在同一份的概率是多少？

<details>
<summary>展开答案与思路</summary>

**17/53。** 固定大王的位置。小王可能落在剩下的 53 个位置中的任何一个，其中 17 个和大王在同一份。

把问题推广到任意张数时，也可以先固定一张牌，再数另一张牌能落下的位置。见[概率论题库 A3](docs/probability/problems.md)。

</details>

## 怎么用这份指南

初次了解量化行业，可以先读[行业与岗位介绍](docs/industry.md)。准备笔试时，按难度挑题限时作答。准备面试时，试着先口述假设、推导和边界条件，再展开答案。

题目用以下标签标明来源和难度。

- `往年·公司名`：公开面经中记录的往年笔试或面试题，题干经过整理；
- `经典·书名`：出自面试书或教材，书名缩写见各题库开头；
- `押题`：依据往年考点整理的高频题型；
- `基础` `中等` `困难`：难度。

各文件末尾列有参考来源。内容如有错误，欢迎提交 Issue 或 Pull Request。

## 本地预览

需要 Python 3.10 及以上版本。

```bash
pip install -r requirements.txt
mkdocs serve
```

浏览器打开 <http://127.0.0.1:8000>。修改 `docs/` 下的文件后页面自动刷新；修改 `mkdocs.yml` 或 `hooks/` 后需重启。

## 编写约定

文件按 GitHub 的 Markdown 写法编写，网站构建时由 `hooks/markdown.py` 转换。

- 题目标题：``### A1. 题名 `中等` `经典·绿皮书` ``，难度在前，来源标签在后；
- 答案：`<details>` 与 `<summary>答案与解析</summary>`，内部为普通 Markdown；
- 公式：`$…$`、`$$…$$`；表格内的竖线写作 `\lvert`。

构建开启了严格模式，断链、锚点失效等警告都会使构建失败：

```bash
mkdocs build
```

## 目录结构

```
docs/
├── <专题>/notes.md      讲解
├── <专题>/problems.md   题库
├── industry.md          认识量化行业
├── index.md             首页
└── assets/              样式、脚本、KaTeX
hooks/markdown.py        构建时的语法转换
overrides/               搜索 worker 补丁
```

`overrides/assets/javascripts/workers/search.*.min.js` 修正了 Material 搜索对中文查询的分词：原文件循环条件为 `o<t.length`，会漏掉查询的最后一个字，已改为 `o<=t.length`。`requirements.txt` 固定了 Material 版本；升级后构建会提示补丁不匹配，此时删除旧文件，从新版 `material/templates/assets/javascripts/workers/` 复制 `search.*.min.js` 并做同样修改。

## 部署

推送到 `main` 分支后，GitHub Actions（`.github/workflows/deploy.yml`）自动构建并发布到 GitHub Pages。

## 许可

本仓库内容采用 [知识共享 署名-非商业性使用-相同方式共享 4.0 国际许可协议](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)（CC BY-NC-SA 4.0）。引用的书籍与面经题目版权归原作者所有。


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
