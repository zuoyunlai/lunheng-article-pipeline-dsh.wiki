# 论衡 · Code Wiki

> **本 wiki 是派生视图（derived view）**：`lunheng-article-pipeline-dsh` 的**仓库才是唯一权威真源**（本页对应当前 `master` = v18.47.0）。本 wiki 只给**结论 + 指针**，**不复制**仓库里易变的计数、阈值、清单与超时值 —— 任何与仓库不一致之处，**以仓库为准**。

## 这是什么

论衡（`lunheng-article-pipeline`）是一个 **DeepSeek Harness（DSH）bundle 插件**：把「长文/论文生产」拆成 **9 个互不可替代的角色 T1–T9 + 主控 T0**，跨 6 个阶段用 DSH `subagent` 编排，产出**带证据底座 + 反方审查 + 独立审计 + 人在环节点**的成品。

一句话定位：**它不是文本生成器，是一条写作流水线**。证据（文献 `[Lxx]` / 数据 `[Dxx]` / 案例 `[Cxx]`）先行，审计与写手分离，四个节点必须主人过目。

| 维度 | 结论 | 权威真源 |
|---|---|---|
| 它是什么 | DSH bundle：声明式 patch 层 + JS 包入口 + 技能体 | [`package.json`](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/master/package.json)、[`cordis.patch.yml`](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/master/cordis.patch.yml) |
| 怎么被装上 | `dsh plugin add lunheng-article-pipeline` → 入口注册**两个技能** | [`lib/index.js`](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/master/lib/index.js)、[`docs/installation.md`](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/master/docs/installation.md) |
| 怎么跑一篇 | 4 个环节点 + 2 道阶段闸门 + M 门 exit 0 | [`skills/lunheng-article-pipeline/SKILL.md`](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/master/skills/lunheng-article-pipeline/SKILL.md) |
| 质量怎么保证 | 三层防御：M 门（形式）+ F 模式（失败模式）+ G 清单（审计） | [`skills/lunheng-article-pipeline/references/deliverables.md`](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/master/skills/lunheng-article-pipeline/references/deliverables.md) |
| 怎么证明它没坏 | 4 道发布门 + 回归测试网 + CI 六 job | [`.github/workflows/ci.yml`](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/master/.github/workflows/ci.yml) |

## 三层结构（读文档前先记住这张图）

```text
① bundle 层   package.json (#main, dsh.bundle.patch) + cordis.patch.yml
              └─ 自注册行是「承重行」：loader 按包名 import 本包，入口不跑 = 技能不存在
② 入口层      lib/index.js  apply(ctx, config)
              ├─ ctx.skills.register()   注册主技能 + 内嵌子技能 lunheng-commands
              ├─ lib/tools.js            3 个只读原生工具（M 门 / 字数 / 交接门）
              ├─ lib/guard.js            机制文件写保护（全局 guard，只收紧）
              └─ lib/commands.js         /lunheng-status · /lunheng-stats（不产生模型消息）
③ 技能体层    skills/lunheng-article-pipeline/  （SKILL.md + references/** + scripts/**）
              └─ resourceBase = 该目录 → 相对引用在任意 cwd 下可解析；按需加载（渐进披露）
```

要点：**入口不 import 宿主包**（零第三方依赖、`inject` 只声明 `skills`），可选的工具/命令走 `ctx.get('tools')` / `ctx.get('commands')` **有则装、无则退** —— 这是为了不让「某个 profile 缺一个服务」升级成「技能也不注册」。

## 页面导航

| 页 | 回答什么问题 |
|---|---|
| [01 架构总览](01-架构总览) | 整体架构、角色与阶段、数据流、三层防御 |
| [02 目录与模块职责](02-目录与模块职责) | 仓库每个目录/文件干什么；哪些随包、哪些不随包 |
| [03 插件入口与关键函数](03-插件入口与关键函数) | `lib/*.js` 的导出与关键函数、三条可选能力的实现契约 |
| [04 角色与产物](04-角色与产物) | T0–T9 各自职责、产物路径、铁律与边界 |
| [05 门禁与机检体系](05-门禁与机检体系) | 闸门 / M 门 / G 清单 / F 模式 / G14 / 退出码契约 |
| [06 脚本与命令参考](06-脚本与命令参考) | 随包脚本、`_lib` 共享真源、原生工具、斜杠命令 |
| [07 依赖关系与宿主契约](07-依赖关系与宿主契约) | 依赖什么、消费宿主哪些服务、有哪些开关 |
| [08 安装部署与运行方式](08-安装部署与运行方式) | 装/验/跑/开发/发版的完整路径 |
| [09 工程治理与安全边界](09-工程治理与安全边界) | 单一真源、零写盘、CI 权限拆分、信任边界 |
| [10 单一真源路由表](10-单一真源路由表) | 「我想知道 X → 读哪个文件」—— 本 wiki 的骨干表 |

## 三十秒上手

```sh
dsh plugin --profile <profile> add lunheng-article-pipeline@<版本>   # 务必钉版本
dsh --profile <profile> --dump-config | grep -A4 'lunheng'          # 应看到自注册行
```

然后在会话里说「加载 lunheng-article-pipeline 技能」并给出主题 —— 主控会先走 **Phase 0 定题确认**（人在环），确认后才派发。

## 本 wiki 的写作纪律（为什么这么写）

- **不复制易变事实**：角色数、脚本数、模板数、门项数、阈值、超时、文件大小等，一律**只给指针**。两份计数必然分叉，而这正是一个以「一致性门」自我约束的仓库最忌讳的。
- **保留仓库词汇**：闸门 / 承重墙 / 三角验证 / 筛选器 vs 判别器 / A 轨 B 轨等术语按仓库定义使用，不另起名字（术语定义见 [`skills/lunheng-article-pipeline/references/glossary.md`](https://github.com/zuoyunlai/lunheng-article-pipeline-dsh/blob/master/skills/lunheng-article-pipeline/references/glossary.md) §十二）。
- **链接一律绝对**：wiki 是另一个 git 仓库，仓库相对路径会 404。
- **未经验证的机制不写成教条**：本 wiki 内容全部来自仓库文件；文中标「未接线 / 仅配方 / 未实测」的地方，就是仓库自己如此声明的。
