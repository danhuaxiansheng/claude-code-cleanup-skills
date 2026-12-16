---
name: code-necessity-cleanup
description: >-
  按权威路径清理仍被使用但不必要的代码与零消费者死代码：wrapper、兼容壳、legacy
  redirect、prefs 迁移、薄转发、双路径 barrel、模块级假防御。用于清理兼容、意义不大、
  必要性、死代码、零引用、薄壳、双路径。页面 SoT／生命周期用 page-flow-cleanup；
  保行为搬家用 safe-refactor；文案面用 copy-surface-cleanup。
---

# 代码必要性清理

## 原则

优化目标是「当前是否必要」，不是「是否还有引用」。有调用方仍可能只是包装、兼容面、假防御或陈旧入口。

以合并／迁移后的**权威路径**为唯一真相（路由、模块、prefs／schema 字段、公开 subpath）。双轨与旧入口默认判为兼容面，不默认保留。

同包实现互引走定义文件；仅转发的 barrel／容器壳在清理中主动拆掉。禁止为删旧抽象而造新抽象。

不要删除真实运行约束：loading、empty、error、permission、lifecycle、浏览器／SSR、配额、外部输入、合法领域可空。

注释不是清理目标；仅当错误、误导，或因代码删除而孤立时才改。

用户指定的目录／功能必须同轮扫完作用域再停；不要因第一批明显项就收工。用户说「继续」才扩域。

## 路由

### 用本技能

- wrapper／facade／仅转发壳
- legacy redirect、双路径、旧 prefs／schema 剥除与魔数迁移
- 有调用但不必要的 helper／布尔别名／薄类型
- 已证明零消费者的文件／导出
- **模块／包边界**上的假防御（恒真参数、不可能分支、过期格式 guard）

用户明确「不要兼容／砍薄壳／意义不大／清死代码」时，即使用户口头说 refactor，也走本技能而非 `safe-refactor`。

### 改用其它技能

| 场景 | 技能 |
|------|------|
| 页面／功能流的多余 SoT、query／mutation 生命周期、**用户可见**假防御 UI | `page-flow-cleanup` |
| 保行为的搬家／抽模块，且用户未要求砍兼容 | `safe-refactor` |
| 标语、提示、次要标签等文案拐杖 | `copy-surface-cleanup` |

### 与 `page-flow-cleanup` 的硬分工

同一句「删防御代码」按对象分流，不要两技能各砍一半却边界不清：

- **本技能**：导出、helper、配置、兼容层、包入口上的假防御与薄壳
- **`page-flow-cleanup`**：页面组件里为 loading／empty／error／permission／lifecycle／SoT 服务的分支与重复状态源

若候选同时像薄壳又挂在页面态上：先定权威路径与 SoT；壳／死导出归本技能，态／query 归 `page-flow-cleanup`。

## 基线

开始时收集：

- `git status --short --untracked-files=all`
- `git diff --name-status -- <scope>` 与 `git diff --cached --name-status -- <scope>`
- 作用域文件清单（`rg --files` 或等价）
- 导入／导出、公共入口、直接消费者；有 codegraph 时先 `codegraph_explore`

不要假设 dirty／staged 是自己造成的；不要回滚无关变更。

## 定权威路径

编辑前用一两句话写清作用域内的唯一真相，例如：

- 深链只认当前 query／canonical route，旧独立 path 不再重定向
- 类型／解析权威在共享 derive／domain 模块，旁路入口只共显
- prefs／schema 只认当前形状，不做旧默认改写

凡与权威路径并行的入口、别名、迁移分支，优先归入「兼容面」。

## 候选分类

对作用域内每个有意义文件、导出、helper、配置字段、分支归类：

| 类别 | 处置 |
|------|------|
| 当前必要 | 保留 |
| 真实约束 | 保留（并在报告说明为何不是假防御） |
| 可直接替代 | 调用方直连 primitive 后删壳 |
| 兼容面 | 删（旧导出、redirect、prefs 剥除／魔数、别名类型） |
| 假防御 | 删（恒真／不可能状态、过期格式 guard） |
| 假设性能力 | 删 |
| 重复来源 | 合并到权威源后删第二份 |
| 疑似死代码 | 先做零消费者证明，再删 |
| 仅文档 | 除非过期／孤立，否则保留 |

## 零消费者证明（技能内阶段）

自动化 unused 结果只是候选，不是证明。`scripts/find-unused-export-candidates.mjs` 仅作候选生成器。

删除前须同时成立：

1. 结构检查 + 字面搜索（符号名、文件 stem、import path、别名）无真实消费者
2. 排除：框架入口、副作用模块、生成物、`package.json` exports 要求的公开面、动态字符串／注册表引用、同文件聚合使用
3. 请求作用域允许删除
4. 编辑外科式：候选 + 直连 export + 新孤立 import／type

公共类型／推断消费者依赖时，无直接 import 也不够删。

## 有消费者时的必要性问题

每个可删候选编辑前回答：

1. 当前产品／运行时是否仍需要这个行为？
2. 调用方是否需要这层抽象，还是可直连已有 primitive？
3. 保护的是真实状态，还是历史兼容／假设？
4. 无需向后兼容时，公共类型／导出／配置能否删？
5. 删除是否改变产品行为？是否符合用户意图？
6. 删后哪些 import／测试／文档会孤立？

用户若要删的是真实约束，明确反驳并保留。

## 清理顺序

1. 兼容层、redirect、prefs／schema 迁移、仅转发壳
2. 调用方改为直连权威模块／primitive
3. 删除新孤立的方法、export、类型、测试断言
4. 删除因代码变更而孤立或误导的注释／文档表述
5. 删除模块级假防御分支
6. 每批后重新做残留搜索；发现新孤立则回到分类

## 证据

优先顺序：

1. **codegraph**（可用时）：`codegraph_explore` 取调用路径与 blast radius；把返回源码当作已 Read
2. 文件清单、import／export、`package.json` exports、框架约定
3. `rg`：删除的 stem／符号／旧 path；兼容词 `legacy`／`deprecated`／`compat`／`redirect`／`旧`／`已废弃`／`重定向`；防御模式 `as any`、恒定布尔参数

每个改过的公共 helper 至少看一个代表调用点；按真实导入图选下游 typecheck，不只查定义包。

## 验证

跑覆盖改动边界的最窄检查：

- 删除符号与旧 import path 的残留 `rg`
- 相关窄测试或 package／下游 typecheck（用项目既有命令）
- `git diff --check -- <scope>`（有 staged 则加 cached）

广义失败时说明是否与本次清理相关。

## 报告

简洁报告三块：

- **已删除**：兼容面、wrapper、死导出、直替项（附关键证据）
- **已保留**：真实约束／刻意公开 API，以及为何不是无意义代码
- **已验证**：命令、结果、残留搜索、无关 dirty 或无关失败

同域未扫完不要报「没有更多」。
