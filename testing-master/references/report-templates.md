# Report Templates

## High-Level Test Thought

Use this when the user asks for `测试思路`, `整体测试思路`, `这个项目怎么测`, or a high-level testing direction.

This is not the detailed `测试计划`.

### Recommended Structure

1. 测试目标
2. 测试类型
3. 测试流程
4. 测试范围层级
5. 主要风险方向
6. 预计产出
7. 方案确认问题

### Output Rules

- Stay at the overall-direction level.
- Do not expand into detailed test points, API lists, code files, field validations, or execution steps.
- Do not add irrelevant technical reference sections.
- The goal is to help the user confirm the testing direction first, not to replace the full test plan.

## Initial Testing Framework

Use this when the user says they are preparing to test, asks for a testing plan, or wants to start testing from scratch.

### Overall Framework

| 测试层级 | 目标 | 主要范围 | 推荐工具/资产 | 产出 |
| --- | --- | --- | --- | --- |
| 手动功能测试 | 验证业务功能、页面交互、角色权限、异常提示 | 核心模块、主流程、异常流、边界值、权限边界 | 需求、原型、测试环境、账号、测试用例表 | 测试点清单、手动测试用例、执行记录、缺陷报告 |
| 接口测试 | 验证接口功能、参数、响应、鉴权、权限边界 | 公共接口、登录态接口、游客接口、管理员接口 | 接口文档、抓包、源码、Postman/Apifox/requests | 接口测试清单、接口用例、接口问题记录 |
| 接口自动化（回归） | 固化高价值接口路径，支持版本回归 | 鉴权链路、核心业务接口、权限拦截、稳定高频路径 | pytest、requests、PyYAML、Allure | 自动化工程、测试数据、自动化报告、回归结论 |
| 性能测试 | 验证并发承载、稳定性、错误率、瓶颈链路 | 登录鉴权、核心查询接口、正式链路/源站链路 | JMeter、账号池、token 池、results.jtl、趋势报表 | 性能方案、执行结果、趋势报告、瓶颈分析、优化建议 |
| Web UI 自动化 | 固化稳定高频 UI 路径，降低重复回归成本 | 登录、核心查询、关键页面跳转、稳定表单 | Playwright 或项目既有 UI 自动化工具 | UI 自动化脚本、执行报告、截图或视频证据 |
| 基础安全测试 | 检查权限、越权、输入、敏感操作风险 | 登录态、管理员入口、受保护接口、高风险操作 | 浏览器、接口测试工具、日志、权限账号 | 安全测试点、风险记录、修复建议 |
| 系统验收 | 汇总测试结果，判断是否满足交付条件 | 功能、接口、自动化、性能、缺陷闭环、文档 | 全部测试资产和报告 | 验收结论、上线风险说明、后续建议 |

### Landing Plan Structure

For each testing layer, provide:

1. 测试目标
2. 测试范围
3. 前置输入
4. 测试方法
5. 执行步骤
6. 重点检查项
7. 通过/退出标准
8. 预计产出
9. 风险与依赖

### Expected Deliverables

List expected deliverables before writing detailed documents:

- `测试计划与规范.docx`
- `测试范围与模块矩阵.md/xlsx`
- `测试点清单.md/xlsx`
- `手动测试用例.xlsx`
- `接口测试用例.md/xlsx`
- `接口自动化测试方案.md`
- `接口自动化工程`
- `Allure 自动化测试报告`
- `性能测试方案.md/docx`
- `JMeter 测试脚本`
- `JMeter results.jtl`
- `性能趋势 HTML 报告`
- `性能测试报告.docx`
- `缺陷报告.xlsx`
- `缺陷截图目录`
- `回归测试清单.md/xlsx`
- `测试执行记录.md/xlsx`
- `测试总结报告.docx`
- `系统验收结论.md/docx`
- `上线风险说明.md`
- `后续优化建议.md`

### Progressive Document Writing Order

Recommended order:

1. 测试总体方案
2. 测试计划与规范
3. 测试范围与模块矩阵
4. 手动测试点清单
5. 手动测试用例
6. 接口测试设计
7. 接口自动化回归方案
8. 性能测试方案
9. 缺陷报告模板
10. 回归测试方案
11. 测试总结报告
12. 系统验收结论与后续建议

## Test Point List

| 模块 | 角色 | 测试点 | 优先级 | 风险点 | 预期关注 |
| --- | --- | --- | --- | --- | --- |
| `模块编码/名称` | `游客/普通用户/管理员` | `要验证的行为` | `P0/P1/P2` | `权限/状态/接口/性能/体验` | `可见结果或业务结果` |

## Manual Test Case

| 用例编号 | 模块 | 功能点 | 用例说明 | 优先级 | 前置条件 | 操作步骤 | 预期结果 | 测试结果 | 失败原因 | 回归结果 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `LOG-001` | `登录` | `正式登录` | `合法账号登录系统` | `P0` | `账号存在且环境可访问` | `1. 打开登录页 2. 输入账号密码 3. 点击登录` | `登录成功并进入首页，用户状态显示正确` | `待执行` | `` | `` |

Manual case rules:

- Use black-box wording.
- Do not write backend implementation details into expected results.
- Keep steps reproducible.
- Expected result should be visible, business-level, and verifiable.

## Defect Report

| 字段 | 内容 |
| --- | --- |
| `ID` | `缺陷编号` |
| 缺陷标题 | `简洁说明问题现象` |
| 功能模块 | `模块名称` |
| 功能点 | `具体功能点` |
| 严重程度 | `S1/S2/S3` |
| 当前状态 | `待修复/处理中/已修复/关闭` |
| 缺陷描述 | `一句话说明问题影响` |
| 重现步骤 | `按步骤列出可复现路径` |
| 期望结果 | `正确业务表现` |
| 实际结果 | `真实异常表现` |
| 图例 | `截图路径或截图说明` |
| 测试人员 | `测试人员` |
| 回归结果 | `待回归/通过/未通过` |
| 创建日期 | `YYYY-MM-DD` |

Optional evidence:

- Environment
- Account role
- API request or response
- Log excerpt
- Error type
- Related test case
- Related performance run ID

## Regression Conclusion

Use this structure:

1. 当前回归范围
2. 已回归缺陷数量与状态
3. 原问题是否消失
4. 相邻功能是否受影响
5. 剩余风险
6. 下一步建议

## API Automation Summary

Use this structure:

1. 测试目标
2. 版本边界
3. 工程结构
4. 鉴权策略
5. 覆盖模块
6. 数据驱动方式
7. 执行结果
8. 失败或 xfail 说明
9. 风险与后续建议

Key judgment rule:

- Permission tests pass when access is correctly rejected.
- Do not treat only `200` as success.

## Performance Summary

| 批次 | 链路 | 并发 | 样本数 | 吞吐量 | 错误率 | P95 | 主错误 | 判断 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| `run-id` | `正式域名/源站直连` | `40` | `1000` | `30 req/s` | `10%` | `1200ms` | `HTTP 520` | `进入失稳区` |

Analysis order:

1. Confirm actual request URL and target chain.
2. Separate Warmup, Load, and Stress phases.
3. Compare samples, throughput, error rate, and P95.
4. Identify main error type and first failure phase.
5. Check whether failures cluster on one API or spread across multiple APIs.
6. Distinguish auth failure, network or proxy failure, origin capacity issue, and application behavior.
7. State conclusion and boundary.

## Acceptance Or Final Test Report

Use this structure:

1. 测试目标
2. 测试范围
3. 测试资产
4. 执行过程
5. 覆盖结果
6. 缺陷统计
7. 自动化/性能专项结果
8. 当前风险
9. 验收建议
10. 后续建议

Style:

- Conclusion first.
- Evidence second.
- Recommendation third.
- Separate fact, inference, and recommendation.
