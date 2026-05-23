# Agent Skill 体系

## 什么是 Skill

Skill 是写给 AI Agent 的 enabling guidance，让 Agent 在特定领域达到专家级表现。

**不是**：操作手册、SOP、教程
**是**：方向指引 + 验收标准 + 已知陷阱

## 设计哲学

三条铁律：

1. **结果确定性优先于过程确定性** — 告诉 Agent "交付物长什么样"比"步骤 1234"更有效
2. **Context window 是稀缺资源** — 每一行文字都要"值回票价"
3. **已知陷阱是 ROI 最高的内容** — 一条踩坑记录胜过十段方法论

## 当前 Skill 目录

| Skill | 功能 | 状态 |
|-------|------|------|
| [课程设计师](./catalog/course-designer.md) | 设计 6 小时企业家 AI 内训课程 | ✅ 稳定 |
| [业务教练](./catalog/business-coach.md) | 引流→转化→交付→复购全流程教练 | ✅ 稳定 |
| [营销推广](./catalog/marketing-strategist.md) | 反向设计课程推广方案 | ✅ 稳定 |
| [海报设计](./catalog/poster-designer.md) | A4 培训海报设计 | ✅ 稳定 |
| [场景拆解](./catalog/scene-to-skill.md) | 两层拆解法自动化落地 | ✅ 稳定 |

## Skill 之间的协作关系

```
                    业务教练 (方向判断)
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
     课程设计师      营销推广        场景拆解
          │              │              │
          ▼              ▼              │
     海报设计         文案产出          │
                                       ▼
                                  企业案例库
```

业务教练是"路由器"——根据用户需求引导到具体的产出型 Skill。

## 质量保障

- [Skill 写作规范](./writing-guide.md)
- [六维度审计框架](./quality-framework/six-dimension-audit.md)
- [写作反模式](./quality-framework/anti-patterns.md)
