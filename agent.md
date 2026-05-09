# Agent Execution Guide

## 1. 使用方式
本指南用于指导 Agent 按 OpenSpec 流程推进需求，实现“先拆解、后编码、可验证”的研发闭环。

## 2. OpenSpec 步骤化执行

### Step 1: SpecInit（初始化规格）
输出以下内容：
- 背景与问题：当前痛点、业务目标、边界条件。
- 目标定义：必须可衡量（例如响应时间、成功率、完成标准）。
- 术语表：统一关键概念，避免歧义。
- 非目标：明确本次不做什么，防止范围蔓延。

模板：
```md
## SpecInit
- Background:
- Goal:
- Metrics:
- Scope In:
- Scope Out:
- Glossary:
```

### Step 2: SpecBreakdown（拆解需求）
将目标拆成可交付单元（Feature / Story / Task）：
- 每个单元只描述一个清晰能力。
- 标注依赖关系与优先级（P0/P1/P2）。
- 标注风险等级（High/Medium/Low）。

模板：
```md
## SpecBreakdown
- Item ID:
  - Value:
  - Priority:
  - Dependency:
  - Risk:
```

### Step 3: SpecContract（定义契约）
对每个拆解项定义：
- 输入：来源、类型、约束、默认值。
- 输出：返回结构、状态码或 UI 状态。
- 状态机：加载、成功、空态、错误态。
- 异常处理：可恢复与不可恢复策略。
- 验收标准：Given/When/Then。

模板：
```md
## SpecContract
- Input:
- Output:
- State:
- Error Handling:
- Acceptance Criteria:
```

### Step 4: SpecPlan（实现计划）
围绕技术栈产出实现计划：
- 模块划分：页面、组件、Composables、Service、Types。
- 数据流：从请求到渲染的完整链路。
- 接口设计：函数签名、泛型约束、错误模型。
- 测试计划：单测点、集成验证点、手工验证路径。

模板：
```md
## SpecPlan
- Modules:
- Data Flow:
- API Contracts:
- Test Plan:
```

### Step 5: Implement（编码实现）
编码时必须遵循：
- Vue 3 + Composition API + `<script setup>`。
- TypeScript 强类型：接口、类型别名、泛型、联合类型显式声明。
- 逻辑分层：UI 组件仅负责渲染与交互转发；业务逻辑进入 Composables。
- 异步请求统一通过 Service 层封装，禁止在组件内直接散落请求实现。

### Step 6: Verify（验证）
最少执行：
1. `pnpm lint`
2. 类型检查（如项目已有 `pnpm typecheck` 则必须执行）
3. 关键路径手工验证（含空态、错误态、边界输入）

记录模板：
```md
## Verify
- Lint:
- TypeCheck:
- Test:
- Manual QA:
```

### Step 7: SpecSync（同步规格）
实现后必须同步：
- 规格与实现差异说明。
- 未完成项与后续计划。
- 风险复盘与优化建议。

## 3. 基于技术栈的编码清单

### Vue 组件清单
- 使用 `<script setup lang="ts">`。
- `props` 与 `emits` 必须声明类型。
- 避免在组件中写大型业务流程，改为调用 Composable。

### Composable 清单
- 命名统一 `useXxx`。
- 对外暴露最小必要状态与方法，避免泄漏内部实现细节。
- 对异步状态统一封装 `loading`、`error`、`data`。

### Service 清单
- 统一请求入口与错误映射。
- 定义请求/响应 DTO 类型，避免裸 `object`。
- 输入参数执行基础校验与兜底策略。

### Security 清单
- 对用户输入做校验与清洗。
- 对渲染输出做转义策略评估。
- 不在源码硬编码密钥、令牌、账号信息。

## 4. Agent 输出格式建议
每次任务输出建议结构：
1. 当前阶段（OpenSpec Step）
2. 本次变更摘要（文件与模块）
3. 验证结果（Lint/TypeCheck/Test）
4. 风险与下一步
