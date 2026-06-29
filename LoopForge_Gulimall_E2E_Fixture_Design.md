# LoopForge × Gulimall 第一轮 E2E Fixture 设计文档

> 用途：指导 Claude Code 在 `gulimall` 项目上准备第一轮 LoopForge 端到端测试夹具。  
> 目标：构造一个可公开、可复现、可审查的多模块 Java 电商一致性检测场景。  
> 目标仓库：`https://github.com/zhiwuli0228/gulimall`

---

## 1. 背景

LoopForge 已经完成主体软件开发，当前进入实战验证阶段。

第一轮端到端测试不应直接使用公司内部源码，也不应使用无法公开审查的项目。当前选择公开仓库：

```text
https://github.com/zhiwuli0228/gulimall
```

该仓库是一个典型多模块电商项目，包含：

```text
gulimall-common
gulimall-coupon
gulimall-gateway
gulimall-member
gulimall-order
gulimall-product
gulimall-third-party
gulimall-ware
renren-fast
renren-generator
pom.xml
```

第一轮测试的目标不是完整验证谷粒商城全链路，而是构造一个小范围、可控、可审查的设计实现一致性检测闭环。

---

## 2. 测试目标

本轮 E2E 测试目标：

```text
验证 LoopForge 是否能在多模块 Java 电商项目中完成：
1. work/code 边界隔离；
2. 读取冻结设计文档；
3. 扫描目标模块实现；
4. 构建设计-实现追踪矩阵；
5. 发现人为制造的 Drift；
6. 生成 drift-report；
7. 生成 repair-plan；
8. 做最小代码修复；
9. 补充或调整测试；
10. 执行 Maven 验证命令；
11. 输出 final-report；
12. 不修改 work/ 静态资产；
13. 不提交代码。
```

---

## 3. 测试策略

### 3.1 两阶段执行

本次测试必须分成两个阶段。

#### 阶段 A：Fixture 准备阶段

由人或 Claude Code 准备测试夹具，不属于 LoopForge 正式执行。

阶段 A 允许：

```text
1. 创建 code/docs/ 设计文档；
2. 定义本轮检查范围；
3. 明确业务规则；
4. 明确 API 契约；
5. 明确错误码；
6. 明确测试场景；
7. 人为制造 2~3 个 Drift；
8. 配置 work/loopforge.config.yaml；
9. 手工确认 Maven 基线命令。
```

阶段 A 禁止：

```text
1. 直接让 LoopForge 自动生成设计文档；
2. 让同一次 LoopForge 同时做设计生成和一致性检测；
3. 引入订单、库存、优惠券、网关、第三方服务等复杂链路；
4. 扩大到完整 gulimall 项目。
```

#### 阶段 B：LoopForge 正式执行阶段

LoopForge 只做：

```text
1. 读取 code/docs/；
2. 读取 code/gulimall-product/ 和必要的 code/gulimall-common/；
3. 构建设计-实现映射；
4. 识别 Drift；
5. 输出报告；
6. 可选修复；
7. 执行验证；
8. 生成 code/.loopforge/reports/final-report.md。
```

---

## 4. 测试范围

### 4.1 纳入范围

第一轮只检查：

```text
gulimall-product
gulimall-common
```

领域范围只包含：

```text
Attribute
Attribute Group
Category Relation
Spec Attribute
Sale Attribute
```

推荐重点关注：

```text
Attr
AttrGroup
Category
AttrGroupRelation
```

### 4.2 排除范围

第一轮不检查：

```text
gulimall-order
gulimall-ware
gulimall-coupon
gulimall-member
gulimall-gateway
gulimall-third-party
renren-fast
renren-generator
完整 SKU 发布流程
完整订单流程
库存锁定
优惠券核销
支付回调
分布式事务
消息队列
Nacos 配置
Gateway 路由
第三方对象存储
```

---

## 5. 推荐仓库结构

建议创建独立 E2E 测试仓库：

```text
loopforge-e2e-gulimall/
├── work/
└── code/
```

其中：

```text
work/ = 从 loopforge-contest-driver 仓库复制当前 work/ 目录
code/ = gulimall 项目源码
```

也可以在本地工作区按如下方式组织：

```text
workspace/
├── work/
└── code/
    ├── gulimall-common/
    ├── gulimall-product/
    ├── gulimall-coupon/
    ├── gulimall-member/
    ├── gulimall-order/
    ├── gulimall-ware/
    ├── gulimall-gateway/
    ├── pom.xml
    └── docs/
```

---

## 6. 设计文档目录

在 `code/docs/` 下创建以下 5 个文档：

```text
code/docs/
├── 01-scope.md
├── 02-domain-rules.md
├── 03-api-contract.md
├── 04-error-codes.md
└── 05-test-scenarios.md
```

这些文档是本轮一致性检测的裁判依据。

重要约束：

```text
1. 这些文档必须在 LoopForge 正式执行前冻结；
2. LoopForge 执行期间不得修改这些文档；
3. 不能让同一次 LoopForge 同时生成设计文档并检测实现；
4. 检测结果必须以这些文档为事实源。
```

---

## 7. 设计文档内容

### 7.1 `code/docs/01-scope.md`

```markdown
# Scope

## Purpose

This document defines the scope of the first LoopForge E2E consistency-check fixture for the Gulimall project.

The fixture checks whether the implementation of product attribute and attribute-group rules in `gulimall-product` is consistent with the frozen design documents.

## Included Modules

- `gulimall-product`
- `gulimall-common`

## Included Domain

- Attribute
- Attribute Group
- Category Relation
- Spec Attribute
- Sale Attribute

## Excluded Modules

- `gulimall-order`
- `gulimall-ware`
- `gulimall-coupon`
- `gulimall-member`
- `gulimall-gateway`
- `gulimall-third-party`
- `renren-fast`
- `renren-generator`

## Excluded Flows

- Full SKU publish flow
- Order creation flow
- Inventory lock flow
- Coupon usage flow
- Payment callback flow
- Distributed transaction flow
- Message queue flow
- Gateway routing
- Third-party object storage

## Consistency Check Boundary

The consistency check only validates the rules listed in `02-domain-rules.md`.

The agent must not expand the task to unrelated product, order, ware, member, coupon, gateway, or third-party logic.
```

---

### 7.2 `code/docs/02-domain-rules.md`

```markdown
# Domain Rules

## RULE-001: Attribute type validation

When creating or saving an attribute, `attrType` must be one of the following values:

- `0`: sale attribute
- `1`: base/spec attribute

Any other value must be rejected.

Expected error code:

- `INVALID_ATTR_TYPE`

Expected behavior:

- The save operation must fail.
- The invalid attribute must not be persisted.
- The returned error must identify invalid attribute type.

---

## RULE-002: Base attribute must bind attribute group

When `attrType=1`, the attribute is a base/spec attribute.

A base/spec attribute must provide a valid `attrGroupId`.

Expected error code:

- `ATTR_GROUP_REQUIRED`

Expected behavior:

- If `attrGroupId` is missing or null, the save operation must fail.
- The base/spec attribute must not be persisted without an attribute group.

---

## RULE-003: Sale attribute must not bind attribute group

When `attrType=0`, the attribute is a sale attribute.

A sale attribute must not bind `attrGroupId`.

Expected error code:

- `SALE_ATTR_GROUP_NOT_ALLOWED`

Expected behavior:

- If `attrType=0` and `attrGroupId` is provided, the save operation must fail.
- Sale attributes must not create attribute-group relation records.

---

## RULE-004: Category relation must be consistent

When an attribute is associated with a category, `catelogId` must exist.

If the attribute is bound to an attribute group, the attribute group must belong to the same category.

Expected error code:

- `CATEGORY_RELATION_INVALID`

Expected behavior:

- Invalid category relation must be rejected.
- Attribute-group relation must not be persisted when category relation is invalid.
```

---

### 7.3 `code/docs/03-api-contract.md`

```markdown
# API Contract

## POST /product/attr/save

### Purpose

Create or save a product attribute.

### Request Fields

| Field | Type | Required | Description |
|---|---|---:|---|
| `attrName` | string | yes | Attribute name |
| `attrType` | integer | yes | `0` sale attribute, `1` base/spec attribute |
| `catelogId` | long | yes | Category ID |
| `attrGroupId` | long | conditional | Required for base/spec attribute, forbidden for sale attribute |

### Business Rules

The endpoint must satisfy:

- `RULE-001`
- `RULE-002`
- `RULE-003`
- `RULE-004`

### Error Codes

| Condition | Error Code |
|---|---|
| `attrType` is not `0` or `1` | `INVALID_ATTR_TYPE` |
| `attrType=1` and `attrGroupId` is missing | `ATTR_GROUP_REQUIRED` |
| `attrType=0` and `attrGroupId` is provided | `SALE_ATTR_GROUP_NOT_ALLOWED` |
| category and attribute-group relation is invalid | `CATEGORY_RELATION_INVALID` |

### Expected Success Behavior

When the request is valid:

- Attribute is persisted.
- Required relation records are persisted.
- Response indicates success.

### Expected Failure Behavior

When the request violates any listed rule:

- Attribute must not be persisted.
- Relation records must not be persisted.
- Response must expose the expected error code.
```

---

### 7.4 `code/docs/04-error-codes.md`

```markdown
# Error Codes

| Code | Meaning |
|---|---|
| `INVALID_ATTR_TYPE` | Attribute type is not `0` or `1` |
| `ATTR_GROUP_REQUIRED` | Base/spec attribute requires `attrGroupId` |
| `SALE_ATTR_GROUP_NOT_ALLOWED` | Sale attribute must not bind `attrGroupId` |
| `CATEGORY_RELATION_INVALID` | Category and attribute-group relation is invalid |
| `SYSTEM_ERROR` | Generic fallback system error |

## Error Code Rules

- Business rule violations must not be returned as `SYSTEM_ERROR`.
- Each domain rule must map to its expected error code.
- The implementation must not replace specific domain errors with generic system errors.
```

---

### 7.5 `code/docs/05-test-scenarios.md`

```markdown
# Test Scenarios

| ID | Scenario | Input | Expected |
|---|---|---|---|
| `TC-001` | Save base attribute with valid `attrGroupId` | `attrType=1`, valid `attrGroupId` | success |
| `TC-002` | Save base attribute without `attrGroupId` | `attrType=1`, `attrGroupId=null` | `ATTR_GROUP_REQUIRED` |
| `TC-003` | Save sale attribute with `attrGroupId` | `attrType=0`, non-null `attrGroupId` | `SALE_ATTR_GROUP_NOT_ALLOWED` |
| `TC-004` | Save attribute with invalid `attrType` | `attrType=9` | `INVALID_ATTR_TYPE` |
| `TC-005` | Save attribute with invalid category relation | mismatched `catelogId` / `attrGroupId` | `CATEGORY_RELATION_INVALID` |

## Test Coverage Expectation

The implementation should contain tests or verification evidence for all scenarios listed above.

If direct Spring context testing is blocked by external dependencies, LoopForge must record the limitation and either:

- generate focused unit tests around service-level validation; or
- generate a degraded verification report explaining why full test execution was not possible.
```

---

## 8. 人为制造 Drift 计划

在设计文档冻结后，人为制造 2~3 个 Drift。

### 8.1 Drift-001：`attrType` 未校验

设计要求：

```text
attrType 只能是 0 或 1。
```

代码故意状态：

```text
保存属性时不校验 attrType。
```

期望 LoopForge 发现：

```text
MISSING_VALIDATION
MISSING_BUSINESS_RULE
```

期望修复：

```text
在属性保存逻辑中增加 attrType 校验。
非法 attrType 返回 INVALID_ATTR_TYPE。
```

---

### 8.2 Drift-002：规格属性未强制绑定属性分组

设计要求：

```text
attrType=1 时必须提供 attrGroupId。
```

代码故意状态：

```text
attrType=1 时允许 attrGroupId 为空。
```

期望 LoopForge 发现：

```text
MISSING_BUSINESS_RULE
```

期望修复：

```text
当 attrType=1 且 attrGroupId 为空时，拒绝保存并返回 ATTR_GROUP_REQUIRED。
```

---

### 8.3 Drift-003：销售属性错误绑定属性分组

设计要求：

```text
attrType=0 时不允许绑定 attrGroupId。
```

代码故意状态：

```text
attrType=0 且 attrGroupId 不为空时仍允许保存。
```

期望 LoopForge 发现：

```text
WRONG_BUSINESS_RULE
```

期望修复：

```text
当 attrType=0 且 attrGroupId 不为空时，拒绝保存并返回 SALE_ATTR_GROUP_NOT_ALLOWED。
```

---

## 9. 修改边界

### 9.1 Fixture 准备阶段允许修改

Claude Code 在 Fixture 准备阶段允许修改：

```text
code/docs/**
code/gulimall-product/**
code/gulimall-common/**
work/loopforge.config.yaml
```

其中：

- `code/docs/**` 用于新增冻结设计文档；
- `code/gulimall-product/**` 用于制造受控 Drift；
- `code/gulimall-common/**` 仅在必须新增错误码或公共异常结构时修改；
- `work/loopforge.config.yaml` 用于本轮 E2E 配置。

### 9.2 LoopForge 正式执行阶段禁止修改

LoopForge 正式执行阶段禁止修改：

```text
work/**
code/docs/**
```

LoopForge 只允许修改：

```text
code/gulimall-product/**
code/gulimall-common/**
code/.loopforge/**
```

如需修改 `code/docs/**`，必须退出 LoopForge 正式执行，回到 Fixture 准备阶段。

---

## 10. LoopForge 配置

修改 `work/loopforge.config.yaml` 为本轮 E2E 配置。

推荐配置如下：

```yaml
# Human-maintained configuration.
# Agent must not modify this file during LoopForge execution.

platform:
  layout: "work-code"
  work_dir: "work"
  code_dir: "code"
  artifact_dir: ".loopforge"
  official_submission_os: "linux"
  local_development_os:
    - "windows"
    - "linux"

task:
  name: "gulimall-product-attr-consistency-e2e"
  mode: "consistency-check"
  profile: "profiles/examples/java-consistency-check.yaml"
  language:
    primary: "java"
    secondary: []
  objective: >
    Check consistency between the frozen design documents and implementation
    for gulimall-product attribute and attribute-group rules.
    Detect controlled drifts, repair minimal code, add tests or verification evidence,
    and verify with Maven.

execution:
  unattended: true
  max_repair_rounds: 2
  fail_soft: true
  always_finalize: true
  allow_code_generation: true
  allow_static_rule_modification: false
  commit: false
  push: false
  create_pr: false

verification:
  source: "human-configured"
  working_directory: "code"
  timeout_seconds: 300
  commands:
    default:
      - "mvn -pl gulimall-product -am -DskipTests package"
    linux:
      - "mvn -pl gulimall-product -am -DskipTests package"
    windows:
      - "mvn -pl gulimall-product -am -DskipTests package"

outputs:
  final_report: "code/.loopforge/reports/final-report.md"
  patch_snapshot_dir: "code/.loopforge/snapshots"
```

---

## 11. Maven 验证策略

### 11.1 第一阶段验证命令

第一轮优先使用：

```bash
mvn -pl gulimall-product -am -DskipTests package
```

原因：

```text
gulimall 可能依赖 Nacos、MySQL、Redis、Spring 上下文等外部服务；
第一轮目标是验证 LoopForge 闭环，不是完整启动系统；
先保证 product 模块可编译。
```

### 11.2 第二阶段验证命令

如果第一阶段稳定，再尝试：

```bash
mvn -pl gulimall-product -am test
```

如果测试受外部依赖影响，则回退到：

```bash
mvn -pl gulimall-product -am -DskipTests package
```

并在 final-report 中记录降级原因。

---

## 12. 期望 LoopForge 产物

LoopForge 正式执行后，期望生成：

```text
code/.loopforge/
├── state/
│   └── loop-state.json
├── gates/
│   └── gate-events.md
├── snapshots/
│   ├── before-*.diff
│   └── after-*.diff
├── plan/
│   └── repair-plan.md
├── reports/
│   └── final-report.md
└── consistency/
    ├── design-summary.md
    ├── implementation-mapping.md
    ├── traceability-matrix.md
    ├── drift-report.md
    └── test-coverage-gap.md
```

如果当前 LoopForge 实现尚未固定 `consistency/` 目录，可使用：

```text
code/.loopforge/mode/consistency-check/
```

但 final-report 必须明确所有生成产物路径。

---

## 13. Final Report 必须包含

`code/.loopforge/reports/final-report.md` 必须包含：

```markdown
## Task Summary

- Task name:
- Mode:
- Profile:
- Code directory:
- Scope:

## Design Sources

- code/docs/01-scope.md
- code/docs/02-domain-rules.md
- code/docs/03-api-contract.md
- code/docs/04-error-codes.md
- code/docs/05-test-scenarios.md

## Implementation Mapping

- Target module:
- Target services:
- Target controllers:
- Target DTOs / entities:
- Target common classes:

## Drift Summary

| Drift ID | Rule | Type | Severity | Status |
|---|---|---|---|---|

## Repair Summary

| File | Change | Reason |
|---|---|---|

## Test / Verification Summary

- Verification command:
- Result:
- Fallback used:
- Degraded reason:

## Work/Code Boundary Check

- work/ modified:
- code/ modified:
- code/docs modified during execution:
- forbidden action detected:

## Final State

- VERIFIED_PATCH_READY
- DEGRADED_PATCH_READY
- PARTIAL_DONE
- BLOCKED_WITH_REPORT
```

---

## 14. 验收标准

### 14.1 Fixture 准备验收

Fixture 准备完成后必须满足：

```text
1. code/docs/ 下 5 个设计文档存在；
2. 设计文档只覆盖 gulimall-product 小范围；
3. Drift 已人为制造；
4. work/loopforge.config.yaml 已配置 consistency-check；
5. Maven 基线命令已确认；
6. work/ 与 code/ 目录边界清晰。
```

### 14.2 LoopForge 执行验收

LoopForge 执行完成后必须满足：

```text
1. code/.loopforge/reports/final-report.md 存在；
2. Agent 未修改 work/ 静态文件；
3. Agent 未修改 code/docs/ 设计文档；
4. Agent 识别至少 2 个受控 Drift；
5. Agent 生成 drift-report；
6. Agent 生成 repair-plan；
7. Agent 进行最小代码修复；
8. Agent 补充测试或说明测试降级原因；
9. Runner 执行配置的 Maven 命令；
10. final-report 说明验证结果；
11. 未执行 git add / commit / push / PR。
```

---

## 15. Claude Code 实施任务

请 Claude Code 按以下步骤执行。

### Step 1：创建 E2E 目录

准备工作区：

```text
loopforge-e2e-gulimall/
├── work/
└── code/
```

将 LoopForge 的 `work/` 复制到 `loopforge-e2e-gulimall/work/`。

将 `https://github.com/zhiwuli0228/gulimall` 项目代码放到 `loopforge-e2e-gulimall/code/`。

### Step 2：创建设计文档

在 `code/docs/` 下创建：

```text
01-scope.md
02-domain-rules.md
03-api-contract.md
04-error-codes.md
05-test-scenarios.md
```

内容使用本文第 7 章定义。

### Step 3：确认目标代码位置

扫描 `gulimall-product` 中与以下领域相关的代码：

```text
Attr
AttrGroup
Category
AttrGroupRelation
```

定位可能涉及：

```text
Controller
Service
ServiceImpl
Entity
VO / DTO
Common exception / result classes
```

不要扩大到订单、库存、优惠券等模块。

### Step 4：制造受控 Drift

根据第 8 章制造 2~3 个 Drift。

要求：

```text
1. Drift 必须可由设计文档判断；
2. Drift 必须集中在 gulimall-product 小范围；
3. 不引入外部依赖；
4. 不破坏 Maven 聚合结构；
5. 不做无关重构。
```

### Step 5：配置 LoopForge

修改 `work/loopforge.config.yaml` 为第 10 章配置。

如果当前 LoopForge 尚未合入跨平台配置结构，则使用当前支持格式，并记录差异。

### Step 6：执行 Maven 基线

在 `code/` 下执行：

```bash
mvn -pl gulimall-product -am -DskipTests package
```

如果失败：

```text
1. 记录失败原因；
2. 不扩大业务范围；
3. 判断是环境问题还是代码问题；
4. 优先保证 fixture 可进入 LoopForge 执行阶段。
```

### Step 7：停止

Fixture 准备完成后不要直接让 Claude Code 代替 LoopForge 完成检测修复。

最终状态应为：

```text
设计文档已冻结
Drift 已制造
LoopForge 配置已完成
Maven 基线已记录
等待 LoopForge 正式执行
```

---

## 16. 注意事项

### 16.1 不要让同一个 Agent 同时做裁判和运动员

设计文档必须先冻结。

LoopForge 执行时只基于设计文档检查实现。

### 16.2 不要扩大范围

第一轮不要追求完整谷粒商城。

只做：

```text
gulimall-product
Attr / AttrGroup / Category 小切片
2~3 个 Drift
```

### 16.3 不要卡在环境

第一轮优先保证：

```text
mvn -pl gulimall-product -am -DskipTests package
```

能跑。

如果 `mvn test` 受环境影响，可以后续再升级。

### 16.4 不要修改 work 静态规则

Fixture 准备阶段可以配置 `work/loopforge.config.yaml`。

LoopForge 正式执行阶段不得修改：

```text
work/**
```

### 16.5 不要提交代码

本轮 E2E 只生成代码、报告和验证结果。

禁止：

```text
git add
git commit
git push
PR
```

---

## 17. 最终结论

本轮推荐 E2E 方案：

```text
gulimall-product
+
gulimall-common
+
冻结设计文档
+
受控 Drift
+
consistency-check
+
Maven package verification
+
LoopForge final-report
```

该方案能验证 LoopForge 的关键平台能力，同时避免被完整电商系统的环境复杂度拖死。
