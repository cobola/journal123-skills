# <img src="journal123.png" width="36" alt=""> Journal123 · 科研选刊工具箱

[Journal123](https://journal123.com/zh/ai) · [English API guide](https://journal123.com/en/ai) · [综合选刊助手 / General journal finder](https://github.com/momo2029/journal123-skill)

“我有一万元经费，投稿报价是 1,500 美元，打八折后还要加税，够不够？”如果只想算预算，安装费用计算器就够了。已有期刊名单时，可先用 Excel 工具补齐资料，再比较候选。

## 按需安装 · Install one skill

```sh
npx skills add cobola/journal123-skills --skill journal123-apc-budget
```

Replace the skill name above with any entry below. Each directory is self-contained. Use Python 3.9+ from that directory. Excel requires `openpyxl>=3.1,<4`.

| Skill | 适用问题 | What you get |
|---|---|---|
| [journal123-free-apc](skills/journal123-free-apc/SKILL.md) | 有哪些免 APC 的开放获取期刊？ | Separate zero fees from waivers and unknowns |
| [journal123-sci-check](skills/journal123-sci-check/SKILL.md) | 如何区分 SCIE 和 ESCI？ | Check identity and dated Clarivate evidence, not a proxy metric |
| [journal123-verify](skills/journal123-verify/SKILL.md) | 邮件里的投稿地址与登记入口一致吗？ | Compare public links without opening the suspect URL |
| [journal123-apc-budget](skills/journal123-apc-budget/SKILL.md) | 税费、折扣和汇率算完还差多少？ | Local invoice and budget calculator |
| [journal123-compare](skills/journal123-compare/SKILL.md) | 几本候选刊优先考虑哪本？ | Compare requirements and keep unknowns visible |
| [journal123-excel](skills/journal123-excel/SKILL.md) | 按 ISSN 补全工作簿并标出异常行 | Enrich a copy of an Excel list |
| [journal123-manuscript](skills/journal123-manuscript/SKILL.md) | 标题或摘要与哪些期刊主题接近？ | Interpret matching evidence with per-request consent |

## 数据与授权 · Privacy

基础查询向 Journal123 发送所需的公开检索条件；表格只查询经确认的刊名或刊号列。费用计算可离线使用。收录核查需要访问 [Clarivate](https://mjl.clarivate.com/home) 或提供官方记录；目录匹配不证明网站真伪。请在投稿前核对出版方最新要求。

Basic searches send public query fields to Journal123. Workbook files stay local. Manuscript matching requires a read-only member token in `JOURNAL123_TOKEN`, a private input channel and explicit permission for each redacted title and optional abstract. Never share tokens in chat. No skill submits a paper or payment.

[MIT](LICENSE) covers the client and instructions, not the database, hosted services or third-party data.
