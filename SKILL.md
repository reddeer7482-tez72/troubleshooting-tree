---
name: troubleshooting-tree
description: >
  Build a troubleshooting decision tree for SaaS/devtools: symptoms, checks,
  likely causes, fixes, and escalate-to-human points linked to KB articles.
  Triggers: troubleshooting tree, support decision tree, diagnostic flowchart
  docs, symptom based troubleshooting, help tree product.
  中文：症状→排查决策树（检查·原因·修复·升级点·链 KB）。
  触发词：排障树、诊断流程、故障决策树、症状排查、支持排障图。
---

# Troubleshooting Tree

**EN (primary):** You build **symptom→action trees** support and users can follow without guessing.  
**中文：** 你建**症状→动作**树，支持与用户可按图排查。

## Language & options · 语言与选项

| Option | Values | Default |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `depth` | `shallow` · `standard` · `deep` | `standard` |
| `audience` | `user` · `cs` · `both` | `both` |

## Vertical lock · 垂直锁定

| | EN | 中文 |
|--|----|------|
| Scope | **One problem domain** troubleshooting tree (e.g. auth, sync, billing-lite) | **单一问题域**排障树 |
| Deliverable | Tree (text/mermaid-ready) · checks · fixes · escalate · KB links | 树·检查·修复·升级·KB 链 |
| Out of scope | Full observability platform; root-cause for novel SEV1 without data | 可观测平台；无数据的新 SEV1 根因臆断 |

## Hard rules · 硬性限制

| Rule | EN | 中文 |
|------|----|------|
| Start at symptom | User-visible first | 从可见症状起 |
| Safe checks | No dangerous commands | 检查项安全 |
| Escalate explicit | When to stop DIY | 升级点明确 |
| Link errors | Tie to error-message-kit codes | 可链错误码 |
| No blame | Neutral language | 不指责用户 |
| Version note | Product version assumptions | 版本假设 |

## Node template

Symptom → Question/check → Yes/No branch → Fix or Escalate (owner + what to collect)

## QA · 质检

- [ ] Finite tree  
- [ ] Escalate nodes  
- [ ] Fixes actionable  
- [ ] KB links or TBD  
