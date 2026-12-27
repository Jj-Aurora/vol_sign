# 任务清单 (tasks.md) —— 社区志愿服务排班签到系统

> **版本：** 1.0 ｜ **状态：** 待评审 ｜ **日期：** 2026-12-21
> **依据：** `spec.md`（REQ-01~27 / INV-01~08 / AC-01~16）、`plan.md` v2.0（AD-1~7 / §2~§6）、`db-design.md`（TABLE-01~17）、`AGENTS.md` v3.2（TDD 先证后码、熔断、Fail-Fast）。
> **用途：** 可直接指导 AI 编程助手/开发者逐步实施；初始状态统一 `[ ]`，执行 Agent 完成后标记 `[x]`。

---

## 0. 预检结论与全局约定

**预检结论**：spec ↔ plan 一致，可拆解；表规模表述漂移（14~15 vs 15~17 vs 实际 17）由 T164 文档同步收口；分类热度并入 `/api/stats/heat`（REQ-16 分类对比），无独立端点。

**本轮裁决（2026-12-21 用户确认）**：
1. **O-DB-2 = param_config 表权威**：`/api/admin/configs` 读写 `param_config` 表，写后失效 Redis 缓存即时生效（AC-12）；Nacos 管基础设施配置与 AI 提示词（数据源/Redis/LLM Key/提示词/开关），阈值运行时经 `ParamConfigClient`（DB + 缓存）读取。
2. **目录布局 = `backend/` + `frontend/` + `db/` + `deploy/`**：`backend/` 为 Maven 聚合工程（common-lib、gateway-service、user/activity/scheduling/analysis/ai/system-service 七模块）；`frontend/` 为 Vue 工程；`db/` 为 DDL 脚本；`deploy/` 为 Nacos 配置与一键启动脚本。Java 包根 `com.volsign`（T001 落定）。

**标签约定**：`[REQ-*]/[AC-*]/[SCN-*]` 来自 spec.md；`[ARCH-*]` 来自 plan.md 标识（AD-1~7 → `ARCH-AD-n`；R-M1~3 → `ARCH-R-Mn`；章节 → `ARCH-2.3/3.2/3.3/4.1/4.4/4.5`）。测试类任务必带 `[AC-*]`（`@Tag("AC-nn")`）；无独立 AC 的 REQ（REQ-01 登录、REQ-08 评分）挂最近验收链 AC 并附 REQ，测试命名双编号引用。`[P]` = 可与相邻任务并行。

**TDD 成对规则**：每组功能 = 测试设计/失败测试任务在前，实现任务紧随其后；Phase 1 纯配置/骨架豁免 TDD。**Size 禁 L**：过大即拆。

**Phase ↔ 里程碑**：Phase 1→M1 基础；Phase 2→M2 算法领域；Phase 3→M2~M4/M5 后端主链路；Phase 4/5→前端（贯穿 M3~M5）；Phase 6→契约/鉴权补强；Phase 7→M6 交付。

---

## Phase 1：基础骨架与公共约束（对应阶段 A / M1；豁免 TDD）

- [ ] T001 [ARCH-AD-2] [Phase 1] [Size: M] 创建 Maven 聚合工程与七模块骨架（common-lib、gateway-service、user/activity/scheduling/analysis/ai/system-service），锁定 Java 8 + SB 2.7.18 + SC 2021.0.x + SCA 2021.0.6.x 版本矩阵与包根 `com.volsign`。 依赖：无。 文件：`backend/pom.xml`、`backend/*/pom.xml`。 验证：`mvn -q verify` 全模块编译通过。 完成判据：七模块就位，依赖矩阵与 plan AD-2 逐项一致、无版本漂移。 来源：`plan.md#AD-2、§2.3`。
- [ ] T002 [ARCH-AD-4] [Phase 1] [Size: M] 实现 common-lib 公共契约：`Result<T>`、`BizError`、plan §3.2 全量 13 个 `BIZ_*` 错误码常量、Feign 共享 DTO 骨架、`ClockProvider` 接口。 依赖：T001。 文件：`backend/common-lib/src/main/java/com/volsign/common/**`。 验证：编译通过 + 错误码清单与 plan §3.2 逐一比对。 完成判据：13 个 BIZ 码齐全；common-lib 仅 DTO/错误码/Result，零业务逻辑（plan §2.3 允许/禁止表）。 来源：`plan.md#2.4、§3.2、§3.3`。
- [ ] T003 [ARCH-AD-6] [Phase 1] [Size: M] 接入 Nacos 注册与配置中心：`vol-sign-common.yaml` / `vol-sign-{service}.yaml` 写入基础设施配置与假设默认值（单日 8h、间隔 30min、权重 0.5/0.3/0.2、LLM 开关），启动期 Nacos 不可达 fail-fast。 依赖：T001。 文件：`deploy/nacos/vol-sign-common.yaml`、`deploy/nacos/vol-sign-{service}.yaml`、`backend/*/src/main/resources/bootstrap.yml`。 验证：Nacos 停止时服务启动失败退出；配置可拉取。 完成判据：必填配置缺失即启动失败；假设值集中可改；业务参数（阈值）不在此权威存储（裁决 1）。 来源：`plan.md#AD-6、§4.2`；假设 O-11/O-13。
- [ ] T004 [ARCH-AD-1] [Phase 1] [Size: M] 实现 gateway-service：plan §3.2 九组路由转发、JWT 校验过滤器、统一错误响应、traceId 生成与请求头透传。 依赖：T002、T003。 文件：`backend/gateway-service/src/main/java/com/volsign/gateway/**`。 验证：curl 无 token 访问受保护路由返回 401 统一 JSON；响应头含 traceId。 完成判据：路由表与 plan §3.2 网关路由行逐条一致；错误响应为 `{success,code,message,data}` 包裹。 来源：`plan.md#3.2、§4.5、AD-1`。
- [ ] T005 [ARCH-4.5] [Phase 1] [Size: S] 实现 traceId/MDC 日志链路：统一格式 `traceId | service | user | action`、Feign `RequestInterceptor` 续传、MDC 清理过滤器。 依赖：T002。 文件：`backend/common-lib/src/main/java/com/volsign/common/trace/**`。 验证：两服务串调（Feign）日志 traceId 一致、线程复用无残留。 完成判据：Feign 调用不丢 traceId；MDC 在请求结束必清理。 来源：`plan.md#4.5`。
- [ ] T006 [ARCH-R-M3] [Phase 1] [Size: M] 编写 6 个 MySQL database 初始化 DDL（17 表、25 索引、UNIQUE/CHECK/FK 约束）并落库验证。 依赖：T001。 文件：`db/init/vol_user.sql`、`db/init/vol_activity.sql`、`db/init/vol_scheduling.sql`、`db/init/vol_ai.sql`、`db/init/vol_system.sql`、`db/init/vol_analysis.sql`、`db/init/all.sql`。 验证：执行 all.sql 后查 `information_schema` 核对表/索引/约束数量。 完成判据：与 db-design §5/§5.7/§6 逐项一致（17 表、CONSTRAINT-01~08 全落地；库内 FK ON DELETE RESTRICT）。 来源：`db-design.md#5、#5.7、#6`；`plan.md#R-M3`。
- [ ] T007 [ARCH-4.1] [Phase 1] [Size: M] 实现六服务统一骨架：全局异常处理器（系统故障 500+traceId / 业务失败 HTTP 200+BIZ / 鉴权 401/403）、Result 包装、`AuthContext` 角色拦截器骨架、`/actuator/health`。 依赖：T002、T003。 文件：`backend/*-service/src/main/java/com/volsign/**/interfaces/**`。 验证：各服务 @SpringBootTest 启动；伪造异常返回 500+traceId。 完成判据：错误三分法与 plan §4.1 矩阵一致；Controller 不写业务规则（plan §2.3）。 来源：`plan.md#AD-4、§4.1、§2.3`。
- [ ] T008 [Phase 1] [Size: M] 搭建测试基建：JUnit 5 + Mockito 4.x + WireMock + 测试 profile（独立测试 database + 内存 Redis），预留 `[需项目定制]` 课程测试 API 适配层。 依赖：T001、T006。 文件：`backend/pom.xml`(test 依赖)、`backend/*/src/test/resources/application-test.yml`、`backend/common-lib/src/test/java/com/volsign/common/testkit/**`。 验证：样例测试在 test profile 全绿且不连生产库。 完成判据：断言 API 集中适配层，课程规范冲突时仅换适配层（AGENTS §5 熔断预案）。 来源：`plan.md#5.1、§4.2`。
- [ ] T009 [Phase 1] [Size: S] 搭建前端工程骨架：Vite + Vue3 + TS + Router + Pinia + Element Plus + ECharts、axios 拦截器（BIZ code→Toast 文案映射骨架）、`.env` 指向网关。 依赖：无 [P]。 文件：`frontend/package.json`、`frontend/src/main.ts`、`frontend/src/services/http.ts`、`frontend/.env`。 验证：`npm run dev` 启动；`npm run test` 空转绿。 完成判据：baseURL 单一入口指向网关；拦截器不向 UI 抛未处理异常（plan §3.3）。 来源：`plan.md#3.1、§3.3`。

---

## Phase 2：核心领域模型与领域测试（对应阶段 B / M2；TDD 成对）

> 纯域测试：无 Spring/DB/Feign（plan §5.1 Domain 层边界）；表格驱动优先（plan §5.2）。

- [ ] T010 [REQ-09] [AC-01] [AC-02] [Phase 2] [Size: M] [P] 编写 `ConflictDetectionService` 表格驱动域测试：plan §5.2 T1~T8 八用例（OVERLAP/DAILY_CAP/MIN_GAP/OUT_OF_AVAILABILITY/多冲突全量返回/边界通过），命名引用 AC。 依赖：无。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/domain/ConflictDetectionServiceTest.java`。 验证：测试运行呈 Red。 完成判据：T1~T8 每行独立断言，AC-01/AC-02 异常分支全覆盖、多冲突一次性全量返回。 来源：`spec.md#INV-01~04、AC-01/02`；`plan.md#5.2`。
- [ ] T011 [REQ-09] [AC-01] [AC-02] [Phase 2] [Size: M] 实现 `ConflictDetectionService` 纯函数（`TimeSlot`、`ConflictViolation` 值对象、四类规则）通过 T010。 依赖：T010。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/domain/**`。 验证：T010 全绿。 完成判据：纯函数无框架依赖；阈值为入参（非硬编码），支撑 AC-12 换阈值复跑。 来源：`plan.md#AD-3、§2.1`。
- [ ] T012 [REQ-08] [AC-07] [Phase 2] [Size: S] [P] 编写 `MatchScoreService` 表格驱动域测试（技能 0.5/时段 0.3/活跃度 0.2），断言候选**排序稳定性**而非绝对分值。 依赖：无。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/domain/MatchScoreServiceTest.java`。 验证：Red。 完成判据：排序断言容忍 O-13 权重微调（plan §5.2 要求）。 来源：`spec.md#REQ-08、A-02`；`plan.md#5.2`。
- [ ] T013 [REQ-08] [AC-07] [Phase 2] [Size: S] 实现 `MatchScoreService` 通过 T012。 依赖：T012。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/domain/MatchScoreService.java`、`MatchScore.java`。 验证：T012 全绿。 完成判据：权重为可配置常量（默认 0.5/0.3/0.2，假设 O-13）。 来源：`plan.md#AD-3`；假设 O-13。
- [ ] T014 [REQ-05] [AC-03] [Phase 2] [Size: S] [P] 编写 `WaitlistPolicyService` 域测试：报名先后递补次序（W1 先于 W2）、PROMOTED/EXITED 流转、空队列边界。 依赖：无。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/domain/WaitlistPolicyServiceTest.java`。 验证：Red。 完成判据：AC-03 队列次序断言成立。 来源：`spec.md#REQ-05、AC-03、A-01`；`plan.md#2.1`。
- [ ] T015 [REQ-05] [AC-03] [Phase 2] [Size: S] 实现 `WaitlistPolicyService` 通过 T014。 依赖：T014。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/domain/WaitlistPolicyService.java`。 验证：T014 全绿。 完成判据：递补次序 = seq 升序，状态迁移显式建模。 来源：`plan.md#2.1`。
- [ ] T016 [REQ-13] [AC-10] [Phase 2] [Size: S] [P] 编写 Activity 状态机域测试：合法迁移 5 条（草稿→招募中→进行中→已结束→已归档）+ 非法迁移拒绝 + 草稿可删。 依赖：无。 文件：`backend/activity-service/src/test/java/com/volsign/activity/domain/ActivityStatusTest.java`。 验证：Red。 完成判据：迁移矩阵与 plan §2.2 状态图逐边一致。 来源：`spec.md#REQ-13、AC-10`；`plan.md#2.2`。
- [ ] T017 [REQ-13] [AC-10] [Phase 2] [Size: S] 实现 Activity 状态机（State 设计模式：`ActivityState` 状态类族集中迁移规则 + `ClockProvider` 时间判定）通过 T016。 依赖：T016。 文件：`backend/activity-service/src/main/java/com/volsign/activity/domain/Activity.java`、`ActivityStatus.java`、`domain/state/**`。 验证：T016 全绿。 完成判据：非法迁移显式返回 `BIZ_STATE_INVALID`；迁移规则仅存在于状态对象，实体/服务层不写迁移分支。 来源：`plan.md#2.2、§2.4`。
- [ ] T018 [REQ-10] [REQ-11] [AC-04] [Phase 2] [Size: S] [P] 编写签到签退域测试：实计时长（INV-07）、迟到/早退/迟到+早退/漏签标注、重复签到拒绝（INV-06 语义）；含 AC-04 场景（09:05/11:35 vs 计划 09:00-11:30 → 150 分钟 + 迟到早退标注）。 依赖：无。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/domain/AttendancePolicyTest.java`。 验证：Red。 完成判据：AC-04 独立用例 + 标注不改计时口径断言。 来源：`spec.md#INV-06/07、AC-04`。
- [ ] T019 [REQ-10] [REQ-11] [AC-04] [Phase 2] [Size: S] 实现 `AttendancePolicy`（时长纯函数 + 异常标注）与 `AttendanceRecord` 签到→签退状态流转（State 设计模式）通过 T018。 依赖：T018。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/domain/AttendancePolicy.java`、`AttendanceRecord.java`、`domain/state/**`。 验证：T018 全绿。 完成判据：`duration = check_out - check_in`，标注仅附加状态（不建模为状态类）。 来源：`plan.md#2.2`。
- [ ] T020 [REQ-04] [AC-03] [Phase 2] [Size: S] [P] 编写 Signup/Shift/LeaveRequest 实体域测试：报名状态流（PENDING→APPROVED/REJECTED/WAITLISTED→LEFT）、Shift 生成条件、请假状态流、非法迁移拒绝。 依赖：无。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/domain/SignupTest.java`、`ShiftTest.java`。 验证：Red。 完成判据：状态迁移矩阵全覆盖。 来源：`spec.md#SCN-01、REQ-04~07`；`plan.md#2.2`。
- [ ] T021 [REQ-04] [AC-03] [Phase 2] [Size: S] 实现 Signup/Shift/WaitlistEntry/LeaveRequest 实体与状态流（State 设计模式：`SignupState`/`ShiftState`/`LeaveState` 状态类族）通过 T020。 依赖：T020。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/domain/*.java`、`domain/state/**`。 验证：T020 全绿。 完成判据：状态字段语义与 db-design ENUM 逐值一致；迁移规则仅存在于状态对象。 来源：`plan.md#2.1/2.2`；`db-design.md#5.3`。
- [ ] T022 [REQ-03] [AC-02] [Phase 2] [Size: S] [P] 编写 VolunteerProfile/AvailabilitySlot 域测试：可服务时段合法性（weekday 1~7、end>start）、技能标签去重。 依赖：无。 文件：`backend/user-service/src/test/java/com/volsign/user/domain/VolunteerProfileTest.java`。 验证：Red。 完成判据：非法时段拒绝断言与 db-design CHECK 语义一致。 来源：`spec.md#REQ-03、INV-04`；`db-design.md#5.1`。
- [ ] T023 [REQ-03] [AC-02] [Phase 2] [Size: S] 实现 VolunteerProfile/AvailabilitySlot/SkillTag 域模型通过 T022。 依赖：T022。 文件：`backend/user-service/src/main/java/com/volsign/user/domain/**`。 验证：T022 全绿。 完成判据：域校验与 DB CHECK 双保险一致。 来源：`plan.md#2.1`。
- [ ] T024 [REQ-21] [AC-12] [Phase 2] [Size: S] [P] 编写 ParamConfig 域测试：非法值拒绝（负数、零间隔）、合法范围校验（AC-12 Sad Path 独立用例）。 依赖：无。 文件：`backend/system-service/src/test/java/com/volsign/system/domain/ParamConfigTest.java`。 验证：Red。 完成判据：非法值被拒且返回 `BIZ_INVALID_PARAM` 语义断言。 来源：`spec.md#REQ-21、AC-12`。
- [ ] T025 [REQ-21] [AC-12] [Phase 2] [Size: S] 实现 ParamConfig 域模型与校验规则通过 T024。 依赖：T024。 文件：`backend/system-service/src/main/java/com/volsign/system/domain/ParamConfig.java`。 验证：T024 全绿。 完成判据：校验失败显式 `BIZ_INVALID_PARAM`。 来源：`plan.md#3.2`。
- [ ] T026 [REQ-18] [REQ-19] [AC-07] [AC-08] [Phase 2] [Size: S] [P] 编写 AiSuggestion 域测试：PENDING→ADOPTED/REJECTED/FAILED 状态流；断言不存在"生成即生效"路径（INV-08 不变量）。 依赖：无。 文件：`backend/ai-service/src/test/java/com/volsign/ai/domain/AiSuggestionTest.java`。 验证：Red。 完成判据：INV-08 以不变量断言而非单用例覆盖。 来源：`spec.md#INV-08、AC-07/08`。
- [ ] T027 [REQ-18] [REQ-19] [AC-07] [AC-08] [Phase 2] [Size: S] 实现 AiSuggestion 实体与状态流通过 T026。 依赖：T026。 文件：`backend/ai-service/src/main/java/com/volsign/ai/domain/AiSuggestion.java`。 验证：T026 全绿。 完成判据：status 默认 PENDING（db-design TABLE-13 一致）。 来源：`db-design.md#5.4`。

---

## Phase 3：应用层与后端主链路（对应阶段 B/C/D / M2~M5；TDD 成对）

> 顺序：数据层 → user → activity → scheduling（Feign 契约 → 业务流）→ system → ai → analysis。Application 测试 mock 仓储/Feign（plan §5.1）；Feign 契约用 WireMock。

### 3.1 数据层（MyBatis Mapper + 仓储实现）

- [ ] T028 [REQ-01] [REQ-03] [Phase 3] [Size: S] [P] 实现 user-service 数据层：user_account/volunteer_profile/availability_slot 三表 Mapper 与仓储实现。 依赖：T006。 文件：`backend/user-service/src/main/java/com/volsign/user/infrastructure/**`。 验证：测试库集成用例 CRUD 通过。 完成判据：字段与 db-design TABLE-01~03 逐列一致。 来源：`db-design.md#5.1`；`plan.md#2.1`。
- [ ] T029 [REQ-13] [REQ-27] [Phase 3] [Size: S] [P] 实现 activity-service 数据层：activity/post/view_event 三表 Mapper 与仓储实现。 依赖：T006。 文件：`backend/activity-service/src/main/java/com/volsign/activity/infrastructure/**`。 验证：测试库集成用例通过。 完成判据：与 db-design TABLE-04~06 一致（含 remaining_quota 计数列）。 来源：`db-design.md#5.2`。
- [ ] T030 [REQ-04] [Phase 3] [Size: M] [P] 实现 scheduling-service 数据层：signup/waitlist_entry/shift/attendance_record/leave_request/stat_event 六表 Mapper 与仓储实现。 依赖：T006。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/infrastructure/**`。 验证：测试库集成用例通过；uk_attendance_shift/uk_shift_signup 唯一约束被触发验证。 完成判据：与 db-design TABLE-07~12 一致。 来源：`db-design.md#5.3`。
- [ ] T031 [REQ-20] [Phase 3] [Size: S] [P] 实现 system-service 数据层：notification/param_config/operation_log 三表 Mapper 与仓储实现。 依赖：T006。 文件：`backend/system-service/src/main/java/com/volsign/system/infrastructure/**`。 验证：测试库集成用例通过。 完成判据：与 db-design TABLE-14~16 一致。 来源：`db-design.md#5.5`。
- [ ] T032 [REQ-18] [Phase 3] [Size: S] [P] 实现 ai-service 数据层：ai_suggestion 表 Mapper 与仓储实现。 依赖：T006。 文件：`backend/ai-service/src/main/java/com/volsign/ai/infrastructure/**`。 验证：测试库集成用例通过。 完成判据：与 db-design TABLE-13 一致。 来源：`db-design.md#5.4`。
- [ ] T033 [REQ-14] [Phase 3] [Size: S] [P] 实现 analysis-service 数据层：stat_aggregate 表 Mapper 与仓储实现（uk_stat_agg 组合唯一）。 依赖：T006。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/infrastructure/**`。 验证：测试库集成用例通过。 完成判据：与 db-design TABLE-17 一致。 来源：`db-design.md#5.6`。

### 3.2 user-service API

- [ ] T034 [REQ-01] [AC-09] [Phase 3] [Size: S] 编写注册/登录 API 契约/集成测试：注册 Happy + 重复注册 `BIZ_USER_EXISTS`；登录 Happy（token+role+userId）+ 错误凭证 401 `BIZ_BAD_CREDENTIALS`。 依赖：T028。 文件：`backend/user-service/src/test/java/com/volsign/user/interfaces/AuthApiTest.java`。 验证：MockMvc 断言全绿（Red→Green）。 完成判据：状态码/错误码与 plan §3.2 行一致，命名引用 REQ-01/AC-09。 来源：`spec.md#REQ-01`；`plan.md#3.2`。
- [ ] T035 [REQ-01] [AC-09] [Phase 3] [Size: S] 实现注册/登录（密码哈希、JWT 签发含角色载荷、`AuthContext` 装配）通过 T034。 依赖：T034。 文件：`backend/user-service/src/main/java/com/volsign/user/interfaces/AuthController.java`、`application/AuthService.java`。 验证：T034 全绿。 完成判据：默认角色=志愿者；越权由拦截器拒绝（AC-09 前置）。 来源：`plan.md#2.4、§3.2`。
- [ ] T036 [REQ-03] [AC-02] [AC-09] [Phase 3] [Size: S] 编写档案 GET/PUT API 测试：技能标签/可服务时段读写；非法时段拒绝；志愿者仅可改本人档案。 依赖：T028。 文件：`backend/user-service/src/test/java/com/volsign/user/interfaces/ProfileApiTest.java`。 验证：全绿。 完成判据：覆盖 AC-02 输入数据面 + AC-09 本人边界。 来源：`spec.md#REQ-03、INV-04`；`plan.md#3.2`。
- [ ] T037 [REQ-03] [AC-02] [Phase 3] [Size: S] 实现档案 GET/PUT 通过 T036。 依赖：T036。 文件：`backend/user-service/src/main/java/com/volsign/user/**/Profile*.java`。 验证：T036 全绿。 完成判据：ProfileDTO 与前端 types 契约字段一致。 来源：`plan.md#3.2、§3.3`。
- [ ] T038 [REQ-01] [AC-09] [AC-13] [Phase 3] [Size: S] 编写 /api/admin/users 测试：用户列表/角色分配；非系统管理员 403；角色变更写操作日志。 依赖：T028。 文件：`backend/user-service/src/test/java/com/volsign/user/interfaces/AdminUserApiTest.java`。 验证：全绿。 完成判据：越权矩阵一角（AC-09）+ 日志三要素断言（AC-13）。 来源：`spec.md#REQ-01/02、AC-09`；`plan.md#3.2`。
- [ ] T039 [REQ-01] [AC-09] [AC-13] [Phase 3] [Size: S] 实现 /api/admin/users 通过 T038。 依赖：T038。 文件：`backend/user-service/src/main/java/com/volsign/user/**/AdminUser*.java`。 验证：T038 全绿。 完成判据：角色分配即时影响路由守卫所需 role 载荷（下次登录/刷新生效）。 来源：`plan.md#3.2`。

### 3.3 activity-service API

- [ ] T040 [REQ-13] [AC-09] [Phase 3] [Size: S] [P] 编写活动列表/创建 API 测试：分页筛选（status/keyword）、创建落草稿；越权创建被拒（志愿者 403）。 依赖：T029。 文件：`backend/activity-service/src/test/java/com/volsign/activity/interfaces/ActivityApiTest.java`。 验证：全绿。 完成判据：列表返回 Page<ActivityDTO>；AC-09 活动侧断言成立。 来源：`spec.md#REQ-13、AC-09`；`plan.md#3.2`。
- [ ] T041 [REQ-13] [AC-09] [Phase 3] [Size: M] 实现活动列表（Redis cache-aside 命中/写路径失效）/创建通过 T040。 依赖：T040。 文件：`backend/activity-service/src/main/java/com/volsign/activity/**/Activity*.java`、`infrastructure/cache/**`。 验证：T040 全绿 + 二次请求命中缓存（日志断言）、创建后列表缓存失效。 完成判据：缓存仅覆盖列表查询；失效在写路径事务后触发（plan §4.3）。 来源：`plan.md#3.2、§4.3`；spec §9 技术应用。
- [ ] T042 [REQ-13] [AC-10] [Phase 3] [Size: S] 编写发布/归档 API 测试：发布→招募中、归档→已归档；非法状态迁移 403 `BIZ_STATE_INVALID`（已结束才可归档等）。 依赖：T029。 文件：`backend/activity-service/src/test/java/com/volsign/activity/interfaces/ActivityStateApiTest.java`。 验证：全绿。 完成判据：与 T016 状态机矩阵行为一致（AC-10 API 面）。 来源：`spec.md#REQ-13、AC-10`；`plan.md#3.2`。
- [ ] T043 [REQ-13] [AC-10] [Phase 3] [Size: S] 实现发布/归档通过 T042。 依赖：T042。 文件：`backend/activity-service/src/main/java/com/volsign/activity/**/ActivityState*.java`。 验证：T042 全绿。 完成判据：仅招募中可报名/指派的前置条件在服务层强制。 来源：`plan.md#2.2`。
- [ ] T044 [REQ-13] [AC-03] [Phase 3] [Size: S] [P] 编写岗位设置 API 测试：posts 创建（名额/时段/技能要求）、quota>0 校验、remaining_quota 初值=quota。 依赖：T029。 文件：`backend/activity-service/src/test/java/com/volsign/activity/interfaces/PostApiTest.java`。 验证：全绿。 完成判据：INV-05 名额约束的数据面成立（AC-03 前置）。 来源：`spec.md#REQ-13、INV-05`；`plan.md#3.2`。
- [ ] T045 [REQ-13] [AC-03] [Phase 3] [Size: S] 实现岗位设置 API 通过 T044。 依赖：T044。 文件：`backend/activity-service/src/main/java/com/volsign/activity/**/Post*.java`。 验证：T044 全绿。 完成判据：CHECK(quota>0、0≤remaining≤quota) 与 db-design CONSTRAINT-05 一致。 来源：`db-design.md#6`。
- [ ] T046 [REQ-27] [AC-16] [Phase 3] [Size: S] [P] 编写活动浏览埋点 API 测试：POST /api/activities/{id}/view 落 view_event 且 view_count 递增；匿名浏览 viewer_id 为空。 依赖：T029。 文件：`backend/activity-service/src/test/java/com/volsign/activity/interfaces/ViewEventApiTest.java`。 验证：全绿。 完成判据：AC-16 漏斗首环数据源成立，view_event 与 view_count 对账一致。 来源：`spec.md#REQ-27、AC-16`；`plan.md#3.2`。
- [ ] T047 [REQ-27] [AC-16] [Phase 3] [Size: S] 实现浏览埋点 API 通过 T046。 依赖：T046。 文件：`backend/activity-service/src/main/java/com/volsign/activity/**/ViewEvent*.java`。 验证：T046 全绿。 完成判据：埋点为异步容忍失败？否——同步落库失败显式报错（Fail-Fast，统计口径以源事件为准）。 来源：`spec.md#REQ-27`。

### 3.4 scheduling-service：Feign 契约

- [ ] T048 [AC-03] [ARCH-2.3] [ARCH-4.4] [Phase 3] [Size: S] [P] 编写 activity-client Feign 契约测试（WireMock）：占名额成功/满员/超时、释放名额；断言序列化契约与超时 3s。 依赖：T002。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/infrastructure/feign/ActivityClientContractTest.java`。 验证：WireMock 全绿。 完成判据：plan §2.3 activity-client 行的失败策略（占位失败→报名失败）可断言。 来源：`plan.md#2.3、§5.1`。
- [ ] T049 [AC-03] [ARCH-2.3] [Phase 3] [Size: S] 实现 activity-client（接口 + Sentinel 降级 + 补偿日志）通过 T048。 依赖：T048。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/infrastructure/feign/ActivityClient.java`、`common-lib` Feign DTO。 验证：T048 全绿。 完成判据：降级路径显式记告警级日志（plan §4.5）；不含业务逻辑。 来源：`plan.md#2.3、§4.1`。
- [ ] T050 [AC-02] [ARCH-2.3] [Phase 3] [Size: S] [P] 编写 user-client Feign 契约测试（WireMock）：档案/可服务时段/活跃度查询成功与失败。 依赖：T002。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/infrastructure/feign/UserClientContractTest.java`。 验证：WireMock 全绿。 完成判据：失败→拒绝排班（Fail-Fast）语义可断言。 来源：`plan.md#2.3`。
- [ ] T051 [AC-02] [ARCH-2.3] [Phase 3] [Size: S] 实现 user-client 通过 T050。 依赖：T050。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/infrastructure/feign/UserClient.java`。 验证：T050 全绿。 完成判据：查询失败抛异常拒绝排班，不吞异常。 来源：`plan.md#2.3、§4.1`。

### 3.5 scheduling-service：业务主链路

- [ ] T052 [REQ-04] [REQ-09] [AC-01] [AC-03] [Phase 3] [Size: M] [P] 编写报名用例应用层测试：Happy（占名额成功→PENDING）、满员→WAITLISTED、四类冲突拦截（BIZ_CONFLICT_*）、占名额 Feign 失败（plan §5.2 T8）→整体失败无 Shift/Signup 残留。 依赖：T011、T049。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/application/SignupServiceTest.java`。 验证：mock 仓储/Feign 全绿。 完成判据：T8 补偿断言成立（无悬挂状态）；AC-01/AC-03 命名引用。 来源：`spec.md#REQ-04/05/09、AC-01/03`；`plan.md#4.4、#5.2`。
- [ ] T053 [REQ-04] [AC-01] [AC-03] [Phase 3] [Size: M] 实现报名用例（冲突检测前置 + 补偿式两阶段占名额编排 + 事务边界）通过 T052。 依赖：T052。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/application/SignupService.java`、`interfaces/SignupController.java`。 验证：T052 全绿。 完成判据：check-then-insert 同事务；占位失败/超时→报名整体失败（Fail-Fast，ARCH-4.4）。 来源：`plan.md#AD-7、§4.4`。
- [ ] T054 [REQ-04] [AC-01] [AC-03] [Phase 3] [Size: S] [P] 编写审核 approve/reject 测试：approve 生成 Shift（冲突复检通过/拦截）、reject 释放名额。 依赖：T052。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/application/SignupReviewTest.java`。 验证：全绿。 完成判据：approve 的冲突复检覆盖 AC-01；reject 后余量回补断言成立。 来源：`spec.md#REQ-04、AC-01/03`；`plan.md#3.2`。
- [ ] T055 [REQ-04] [AC-01] [Phase 3] [Size: S] 实现审核 approve/reject 通过 T054。 依赖：T054。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/**/SignupReview*.java`。 验证：T054 全绿。 完成判据：Shift 与 Signup 1:1（uk_shift_signup），INV-06 前置数据成立。 来源：`db-design.md#5.3`。
- [ ] T056 [REQ-05] [AC-03] [Phase 3] [Size: S] [P] 编写候补队列查询 API 测试（GET /api/signups/waitlist?postId 按 seq 排序）。 依赖：T030。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/interfaces/WaitlistApiTest.java`。 验证：全绿。 完成判据：次序断言与 AC-03 一致。 来源：`spec.md#REQ-05、AC-03`；`plan.md#3.2`。
- [ ] T057 [REQ-05] [AC-03] [Phase 3] [Size: S] 实现候补队列查询 API 通过 T056。 依赖：T056。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/**/Waitlist*.java`。 验证：T056 全绿。 完成判据：DTO 与 WaitlistEntryDTO 契约一致。 来源：`plan.md#3.2`。
- [ ] T058 [REQ-05] [REQ-06] [AC-03] [AC-11] [Phase 3] [Size: M] [P] 编写请假处理与递补应用层测试：通过→释放名额（Feign）→按 seq 递补→notify 调用；拒绝→不释放；notify 失败→不阻断业务。 依赖：T049、T015。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/application/LeaveServiceTest.java`。 验证：mock Feign 全绿。 完成判据：AC-03 递补次序 + AC-11 通知失败不阻断双断言。 来源：`spec.md#REQ-05/06、AC-03/11`；`plan.md#4.4`。
- [ ] T059 [REQ-05] [REQ-06] [AC-03] [AC-11] [Phase 3] [Size: M] 实现请假处理与递补（本地事务 + Feign 释放 + 递补 + 通知编排）通过 T058。 依赖：T058。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/application/LeaveService.java`、`interfaces/LeaveController.java`。 验证：T058 全绿。 完成判据：递补最终一致；释放失败→补偿日志+告警（plan §2.3）。 来源：`plan.md#2.3、§4.4`。
- [ ] T060 [REQ-07] [AC-01] [AC-02] [Phase 3] [Size: S] [P] 编写指派排班 API 测试：多人指派逐人冲突检测（BIZ_CONFLICT_* 具体原因）、全通过生成多 Shift。 依赖：T011。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/application/AssignServiceTest.java`。 验证：全绿。 完成判据：AC-01/AC-02 指派路径的拦截与提示原因断言成立。 来源：`spec.md#REQ-07、AC-01/02`；`plan.md#3.2`。
- [ ] T061 [REQ-07] [AC-01] [AC-02] [Phase 3] [Size: S] 实现指派排班 API 通过 T060。 依赖：T060。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/**/Assign*.java`。 验证：T060 全绿。 完成判据：指派与报名共用统一冲突前置校验（spec SCN-01）。 来源：`spec.md#SCN-01`。
- [ ] T062 [AC-07] [AC-08] [ARCH-2.3] [Phase 3] [Size: S] [P] 编写 ai-client Feign 契约测试（WireMock）：推荐/文案成功与失败降级 `BIZ_AI_UNAVAILABLE`。 依赖：T002。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/infrastructure/feign/AiClientContractTest.java`。 验证：WireMock 全绿。 完成判据：降级返回 BIZ_AI_UNAVAILABLE 断言成立（INV-08 数据面）。 来源：`plan.md#2.3、AD-5`。
- [ ] T063 [AC-07] [ARCH-2.3] [Phase 3] [Size: S] 实现 ai-client 通过 T062。 依赖：T062。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/infrastructure/feign/AiClient.java`。 验证：T062 全绿。 完成判据：失败降级不抛未处理异常、人工路径可用。 来源：`plan.md#AD-5`。
- [ ] T064 [REQ-08] [REQ-18] [AC-07] [Phase 3] [Size: M] [P] 编写推荐/确认流测试：/api/shifts/recommend 只出候选不落排班；/confirm 人工确认生成 Shift（冲突复检）；人工指派路径可用。 依赖：T062、T013。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/application/RecommendServiceTest.java`。 验证：候选排序与确认双路全绿。 完成判据：AC-07 Happy/Sad 双路断言；INV-08 不变量成立。 来源：`spec.md#REQ-08/18、AC-07、INV-08`；`plan.md#5.3`。
- [ ] T065 [REQ-08] [REQ-18] [AC-07] [Phase 3] [Size: M] 实现推荐/确认流（MatchScore 候选 → 人工确认 → Shift 落库）通过 T064。 依赖：T064。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/application/RecommendService.java`、`interfaces/ShiftController.java`。 验证：T064 全绿。 完成判据：source=RECOMMEND 落 Shift（REQ-24 来源占比统计）。 来源：`plan.md#3.2`；`db-design.md#5.3`。
- [ ] T066 [REQ-09] [AC-01] [AC-02] [Phase 3] [Size: S] [P] 编写冲突预检 API 测试（POST /api/conflicts/check 返回 List<ConflictViolation>）。 依赖：T011。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/interfaces/ConflictApiTest.java`。 验证：全绿。 完成判据：预检与正式拦截结论一致（同函数同源）。 来源：`spec.md#REQ-09`；`plan.md#3.2`。
- [ ] T067 [REQ-09] [AC-01] [AC-02] [Phase 3] [Size: S] 实现冲突预检 API 通过 T066。 依赖：T066。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/**/Conflict*.java`。 验证：T066 全绿。 完成判据：纯转发领域服务，不复制规则。 来源：`plan.md#AD-3`。
- [ ] T068 [REQ-10] [AC-04] [Phase 3] [Size: S] [P] 编写签到/签退 API 测试：checkin Happy/未开始 `BIZ_NOT_STARTED`/重复 `BIZ_DUPLICATE`；checkout 实计时长 + 标注（AC-04 150 分钟场景）。 依赖：T030、T019。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/application/AttendanceServiceTest.java`。 验证：全绿。 完成判据：INV-06 唯一记录 + INV-07 计时口径断言（AC-04）。 来源：`spec.md#REQ-10/11、AC-04、INV-06/07`。
- [ ] T069 [REQ-10] [AC-04] [Phase 3] [Size: S] 实现签到/签退 API 通过 T068。 依赖：T068。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/application/AttendanceService.java`、`interfaces/AttendanceController.java`。 验证：T068 全绿。 完成判据：uk_attendance_shift 兜底 + 业务双保险（db-design CONSTRAINT-04/05）。 来源：`db-design.md#6`。
- [ ] T070 [REQ-12] [AC-05] [Phase 3] [Size: S] [P] 编写补录 API 测试：补录生效、时长按补录实差、留痕三要素（操作人/时间/原因）非空断言。 依赖：T030。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/application/MakeupServiceTest.java`。 验证：全绿。 完成判据：AC-05 独立用例，留痕断言不含默认值兜底。 来源：`spec.md#REQ-12、AC-05`。
- [ ] T071 [REQ-12] [AC-05] [Phase 3] [Size: S] 实现补录 API 通过 T070。 依赖：T070。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/**/Makeup*.java`。 验证：T070 全绿。 完成判据：makeup=1、status=MAKEUP 落库（db-design TABLE-10）。 来源：`db-design.md#5.3`。
- [ ] T072 [AC-11] [ARCH-2.3] [Phase 3] [Size: S] [P] 编写 notify-client Feign 契约测试（WireMock）：通知发送成功/失败，失败不阻断断言。 依赖：T002。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/infrastructure/feign/NotifyClientContractTest.java`。 验证：WireMock 全绿。 完成判据：失败→记日志、业务继续（plan §2.3 notify-client 行）。 来源：`plan.md#2.3`。
- [ ] T073 [AC-11] [ARCH-2.3] [Phase 3] [Size: S] 实现 notify-client 通过 T072。 依赖：T072。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/infrastructure/feign/NotifyClient.java`。 验证：T072 全绿。 完成判据：降级仅记日志，无异常外溢。 来源：`plan.md#2.3、§4.1`。
- [ ] T074 [REQ-24] [AC-14] [Phase 3] [Size: S] [P] 编写统计事件落库测试：CONFLICT_BLOCK（四类 conflict_type 非空约束）/ RECO_ADOPT 事件写 stat_event。 依赖：T030。 文件：`backend/scheduling-service/src/test/java/com/volsign/scheduling/application/StatEventTest.java`。 验证：全绿。 完成判据：AC-14 源事件数据面成立；CHECK(event_type='CONFLICT_BLOCK' 时 conflict_type 非空) 断言。 来源：`spec.md#REQ-24、AC-14`；`db-design.md#5.3`。
- [ ] T075 [REQ-24] [AC-14] [Phase 3] [Size: S] 实现统计事件记录（冲突拦截/推荐采纳埋点，随业务事务落库）通过 T074。 依赖：T074。 文件：`backend/scheduling-service/src/main/java/com/volsign/scheduling/application/StatEventRecorder.java`。 验证：T074 全绿。 完成判据：事件与拦截/采纳动作同事务，统计值与源事件一致（AC-14）。 来源：`spec.md#REQ-24`；`db-design.md#DB-A2`。

### 3.6 system-service

- [ ] T076 [REQ-20] [AC-11] [Phase 3] [Size: S] [P] 编写通知 API 测试：列表分页、已读标记；按事件生成（排班确认/递补/活动提醒）类型正确。 依赖：T031。 文件：`backend/system-service/src/test/java/com/volsign/system/application/NotificationServiceTest.java`。 验证：全绿。 完成判据：AC-11 断言成立；通知失败不改变业务状态的语义在调用侧已验（T072）。 来源：`spec.md#REQ-20、AC-11`。
- [ ] T077 [REQ-20] [AC-11] [Phase 3] [Size: S] 实现通知 API 通过 T076。 依赖：T076。 文件：`backend/system-service/src/main/java/com/volsign/system/**/Notification*.java`。 验证：T076 全绿。 完成判据：notify-client 服务端接口与共享 DTO 一致。 来源：`plan.md#2.3、§3.2`。
- [ ] T078 [REQ-23] [AC-11] [Phase 3] [Size: S] [P] 编写活动提醒定时任务测试（ClockProvider 虚拟时间：到达提醒点生成通知、未到不生成）。 依赖：T031。 文件：`backend/system-service/src/test/java/com/volsign/system/application/RemindJobTest.java`。 验证：全绿。 完成判据：AC-11 提醒链路断言；虚拟时间可控无 sleep。 来源：`spec.md#REQ-23、AC-11`；`plan.md#4.3、§2.4`。
- [ ] T079 [REQ-23] [AC-11] [Phase 3] [Size: S] 实现活动提醒定时任务通过 T078。 依赖：T078。 文件：`backend/system-service/src/main/java/com/volsign/system/application/RemindJob.java`。 验证：T078 全绿。 完成判据：@Scheduled 单实例假设（plan §4.3）；重复提醒幂等。 来源：`plan.md#4.3`。
- [ ] T080 [REQ-21] [AC-12] [Phase 3] [Size: M] [P] 编写参数配置 API 测试（裁决 1：param_config 权威）：GET/PUT、非法值拒改 `BIZ_INVALID_PARAM`、修改后新阈值即时生效（scheduling 复跑 T10 的 DAILY_CAP 场景换阈值）。 依赖：T025、T031。 文件：`backend/system-service/src/test/java/com/volsign/system/application/ParamConfigServiceTest.java`。 验证：全绿。 完成判据：AC-12 Happy/Sad 双路；参数修改仅影响后续校验不追溯。 来源：`spec.md#REQ-21、AC-12`；裁决 1（O-DB-2）。
- [ ] T081 [REQ-21] [AC-12] [Phase 3] [Size: M] 实现参数配置 API + `ParamConfigClient`（DB 读 + Redis 缓存 + 写后失效）通过 T080。 依赖：T080。 文件：`backend/system-service/src/main/java/com/volsign/system/**/ParamConfig*.java`、`backend/common-lib/src/main/java/com/volsign/common/config/ParamConfigClient.java`。 验证：T080 全绿 + scheduling 侧阈值读取联调通过。 完成判据：param_config 为唯一权威源；Nacos 不存业务阈值（裁决 1）。 来源：`db-design.md#DB-A5`；裁决 1。
- [ ] T082 [REQ-22] [AC-13] [Phase 3] [Size: S] [P] 编写操作日志测试：审核/指派/补录/参数修改/角色分配写 operation_log，三要素（操作人/时间/动作与对象）断言；日志查询分页。 依赖：T031。 文件：`backend/system-service/src/test/java/com/volsign/system/application/OperationLogTest.java`。 验证：全绿。 完成判据：AC-13 三要素齐全；跨服务动作经 Feign notify/data 侧记录或本地切面（实现定）。 来源：`spec.md#REQ-22、AC-13`。
- [ ] T083 [REQ-22] [AC-13] [Phase 3] [Size: S] 实现操作日志切面 + /api/admin/logs 查询通过 T082。 依赖：T082。 文件：`backend/system-service/src/main/java/com/volsign/system/**/OperationLog*.java`。 验证：T082 全绿。 完成判据：日志写入失败显式告警（不吞异常）。 来源：`plan.md#4.5`。

### 3.7 ai-service

- [ ] T084 [REQ-19] [AC-08] [Phase 3] [Size: S] [P] 编写 AI 活动文案生成测试（mock 外部 LLM）：生成文案落 ai_suggestion（PENDING、内容快照）。 依赖：T032。 文件：`backend/ai-service/src/test/java/com/volsign/ai/application/CopyAiTest.java`。 验证：全绿。 完成判据：INV-08 数据面（生成≠生效）断言；快照可追溯。 来源：`spec.md#REQ-19、INV-08`；`db-design.md#5.4`。
- [ ] T085 [REQ-19] [AC-08] [Phase 3] [Size: S] 实现 LlmGateway（RestTemplate + 超时，提示词从 Nacos 加载）与 AI 活动文案生成通过 T084。 依赖：T084。 文件：`backend/ai-service/src/main/java/com/volsign/ai/**/LlmGateway.java`、`CopyAiService.java`。 验证：T084 全绿。 完成判据：LLM 外呼仅发生在 ai-service（AD-5）；外部失败不外溢。 来源：`plan.md#AD-5、§2.4`；假设 O-15。
- [ ] T086 [REQ-19] [AC-08] [Phase 3] [Size: S] [P] 编写文案生成测试：生成可编辑草稿（PENDING）；AI 失败人工撰写路径不受影响。 依赖：T032。 文件：`backend/ai-service/src/test/java/com/volsign/ai/application/CopyAiTest.java`。 验证：全绿。 完成判据：AC-08 Happy/Sad 双路断言。 来源：`spec.md#REQ-19、AC-08`。
- [ ] T087 [REQ-19] [AC-08] [Phase 3] [Size: S] 实现文案生成（/api/ai/copy）通过 T086。 依赖：T086。 文件：`backend/ai-service/src/main/java/com/volsign/ai/**/CopyAiService.java`、`interfaces/AiController.java`。 验证：T086 全绿。 完成判据：文案处于可编辑状态返回（不自动绑定活动）。 来源：`plan.md#3.2`。
- [ ] T088 [AC-07] [AC-08] [Phase 3] [Size: S] [P] 编写降级测试：LLM 超时/限流 → `BIZ_AI_UNAVAILABLE`，Sentinel 规则生效（mock 故障注入）。 依赖：T085。 文件：`backend/ai-service/src/test/java/com/volsign/ai/application/LlmFallbackTest.java`。 验证：全绿。 完成判据：降级为业务失败（HTTP 200 + BIZ），人工路径可用断言。 来源：`plan.md#AD-5、§4.1`。
- [ ] T089 [AC-07] [AC-08] [Phase 3] [Size: S] 实现 Sentinel 降级规则与 LLM 故障映射通过 T088。 依赖：T088。 文件：`backend/ai-service/src/main/resources/sentinel-rules.json`、`backend/ai-service/src/main/java/com/volsign/ai/**`。 验证：T088 全绿。 完成判据：超时/限流/异常三类故障均映射 BIZ_AI_UNAVAILABLE。 来源：`plan.md#4.1`。

### 3.8 analysis-service

- [ ] T090 [AC-06] [AC-14] [ARCH-2.3] [Phase 3] [Size: S] [P] 编写 data-client 契约测试（WireMock）：拉取 user/activity/scheduling 事实与统计事件（stat_event/view_event/ai_suggestion.status）成功与失败重试。 依赖：T002。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/infrastructure/feign/DataClientContractTest.java`。 验证：WireMock 全绿。 完成判据：失败→本轮跳过下轮重试（plan §2.3 data-client 行）断言。 来源：`plan.md#2.3`。
- [ ] T091 [AC-06] [ARCH-2.3] [Phase 3] [Size: S] 实现 data-client 及三服务数据接口（只读聚合端点）通过 T090。 依赖：T090。 文件：`backend/analysis-service/.../feign/DataClient.java`、`backend/*-service/.../interfaces/DataApiController.java`。 验证：T090 全绿。 完成判据：不做跨库联表（R-M3），仅 Feign 拉取。 来源：`plan.md#R-M3、§2.3`。
- [ ] T092 [REQ-14] [AC-06] [Phase 3] [Size: S] [P] 编写时长统计/排行 API 测试：与服务记录明细一致（AC-06）。 依赖：T033。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/application/DurationStatTest.java`。 验证：全绿。 完成判据：数值与 attendance_record 明细对账一致。 来源：`spec.md#REQ-14、AC-06`。
- [ ] T093 [REQ-14] [AC-06] [Phase 3] [Size: S] 实现时长统计/排行 API 通过 T092。 依赖：T092。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/**/DurationStat*.java`。 验证：T092 全绿。 完成判据：口径=实计时长（INV-07）。 来源：`spec.md#INV-07`。
- [ ] T094 [REQ-15] [AC-06] [Phase 3] [Size: S] [P] 编写参与率指标 API 测试（报名率/签到率/完成率，与报名/签到明细一致）。 依赖：T033。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/application/ParticipationStatTest.java`。 验证：全绿。 完成判据：AC-06 一致性断言。 来源：`spec.md#REQ-15、AC-06`。
- [ ] T095 [REQ-15] [AC-06] [Phase 3] [Size: S] 实现参与率指标 API 通过 T094。 依赖：T094。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/**/ParticipationStat*.java`。 验证：T094 全绿。 完成判据：分母口径明确（报名 vs 名额）并在 DTO 注释。 来源：`plan.md#3.2`。
- [ ] T096 [REQ-16] [REQ-27] [AC-06] [AC-15] [Phase 3] [Size: S] [P] 编写热度趋势+分类对比 API 测试：按分类聚合与源数据一致（AC-15）、趋势数值一致（AC-06）。 依赖：T033。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/application/HeatStatTest.java`。 验证：全绿。 完成判据：分类热度并入 TrendDTO 分类维度（预检约定）断言成立。 来源：`spec.md#REQ-16/27、AC-15`。
- [ ] T097 [REQ-16] [REQ-27] [AC-15] [Phase 3] [Size: S] 实现热度趋势+分类对比 API 通过 T096。 依赖：T096。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/**/HeatStat*.java`。 验证：T096 全绿。 完成判据：分类维度来自活动 category 字段+字典（用户确认方案）。 来源：`db-design.md#5.2`。
- [ ] T098 [REQ-17] [AC-06] [Phase 3] [Size: S] [P] 编写报表导出测试：导出内容与页面统计一致（AC-06 导出比对）。 依赖：T092、T094、T096。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/application/ExportTest.java`。 验证：全绿。 完成判据：导出数值与 API 响应逐项比对通过。 来源：`spec.md#REQ-17、AC-06`。
- [ ] T099 [REQ-17] [AC-06] [Phase 3] [Size: S] 实现报表导出（文件流）通过 T098。 依赖：T098。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/**/Export*.java`。 验证：T098 全绿。 完成判据：导出失败显式 500+traceId（plan §3.2 异常状态）。 来源：`plan.md#3.2`。
- [ ] T100 [REQ-24] [AC-14] [AC-16] [Phase 3] [Size: M] [P] 编写算法运营统计 API 测试：冲突四类分布/匹配度分布/推荐采纳率/报名漏斗（浏览→报名→审核通过→签到，首环=浏览）/候补转化率/指派报名占比，各值与源事件一致。 依赖：T033、T074。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/application/AlgoStatTest.java`。 验证：造数比对全绿。 完成判据：AC-14 + AC-16（漏斗首环）断言成立。 来源：`spec.md#REQ-24、AC-14/16`。
- [ ] T101 [REQ-24] [AC-14] [Phase 3] [Size: M] 实现算法运营统计 API（/api/stats/algorithm）通过 T100。 依赖：T100。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/**/AlgoStat*.java`。 验证：T100 全绿。 完成判据：AlgoStatDTO 字段与 plan §3.2 一致。 来源：`plan.md#3.2`。
- [ ] T102 [REQ-25] [AC-14] [Phase 3] [Size: M] [P] 编写签到质量与画像统计 API 测试：迟到/早退/漏签/补录率、计划 vs 实际时长、活跃/沉默志愿者、技能分布、可服务时段热力，与源事件一致。 依赖：T033。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/application/QualityStatTest.java`。 验证：造数比对全绿。 完成判据：AC-14 断言成立。 来源：`spec.md#REQ-25、AC-14`。
- [ ] T103 [REQ-25] [AC-14] [Phase 3] [Size: M] 实现签到质量与画像统计 API 通过 T102。 依赖：T102。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/**/QualityStat*.java`。 验证：T102 全绿。 完成判据：QualityStatDTO 与契约一致。 来源：`plan.md#3.2`。
- [ ] T104 [REQ-26] [AC-14] [Phase 3] [Size: S] [P] 编写系统运营统计 API 测试：通知已读率、文案生成成功率/降级率、参数变更频次、操作日志统计。 依赖：T033。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/application/SystemStatTest.java`。 验证：造数比对全绿。 完成判据：AC-14 断言成立（源事件=notification/ai_suggestion/operation_log/param 变更）。 来源：`spec.md#REQ-26、AC-14`。
- [ ] T105 [REQ-26] [AC-14] [Phase 3] [Size: S] 实现系统运营统计 API 通过 T104。 依赖：T104。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/**/SystemStat*.java`。 验证：T104 全绿。 完成判据：SystemStatDTO 与契约一致。 来源：`plan.md#3.2`。
- [ ] T106 [REQ-23] [AC-06] [AC-14] [Phase 3] [Size: S] [P] 编写统计预聚合定时任务测试：stat_aggregate 生成、失败本轮跳过下轮重试、聚合值与明细对账。 依赖：T033。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/application/AggregateJobTest.java`。 验证：全绿。 完成判据：uk_stat_agg 幂等（重复聚合不重复插入）。 来源：`spec.md#REQ-23`；`db-design.md#5.6`。
- [ ] T107 [REQ-23] [AC-06] [Phase 3] [Size: S] 实现统计预聚合定时任务通过 T106。 依赖：T106。 文件：`backend/analysis-service/src/main/java/com/volsign/analysis/application/AggregateJob.java`。 验证：T106 全绿。 完成判据：@Scheduled 单实例假设；重试有界、失败显式告警。 来源：`plan.md#4.3、§2.3`。

---

## Phase 4：前端 API 接入与 Mock（对应阶段 D；契约先行，Vitest 先测后写）

> 页面任务（Phase 5）依赖本阶段对应 Client/Store 就绪（依赖明确，契约先行）。

- [ ] T108 [ARCH-3.3] [Phase 4] [Size: S] [P] 编写 `types/` 类型定义单测（TS 编译期断言 + 样例校验）：DTO/Result/BizError/分页类型与 plan §3.2 字段一一对应。 依赖：T009。 文件：`frontend/tests/types/contract-types.test.ts`、`frontend/src/types/*.ts`。 验证：Vitest 红→绿。 完成判据：与后端 DTO 逐字段一致（AC-16 一致性前置）。 来源：`plan.md#3.2、§3.3`。
- [ ] T109 [ARCH-3.3] [Phase 4] [Size: S] [P] 编写 `services/http.ts` 拦截器测试：BIZ code→Toast 文案映射、401→跳登录、网络故障提示（BIZ_NETWORK）。 依赖：T009。 文件：`frontend/tests/services/http.test.ts`。 验证：Vitest 红→绿。 完成判据：错误文案表（plan §3.3）齐全；未处理异常不外溢 UI。 来源：`plan.md#3.3`。
- [ ] T110 [AC-09] [Phase 4] [Size: S] 实现 `types/` 与 `services/http.ts` 通过 T108/T109。 依赖：T108、T109。 文件：`frontend/src/types/*.ts`、`frontend/src/services/http.ts`。 验证：T108/T109 全绿。 完成判据：typecheck（vue-tsc）零错误。 来源：`plan.md#3.3`。
- [ ] T111 [REQ-01] [AC-09] [Phase 4] [Size: S] [P] 编写 authClient 测试：登录/登出/注册调用与响应映射（mock http）。 依赖：T110。 文件：`frontend/tests/services/authClient.test.ts`。 验证：Vitest 红→绿。 完成判据：命名引用 REQ-01/AC-09。 来源：`plan.md#3.2`。
- [ ] T112 [REQ-01] [AC-09] [Phase 4] [Size: S] [P] 编写 activityClient 测试：列表分页筛选/详情/创建/发布/归档/岗位设置/埋点。 依赖：T110。 文件：`frontend/tests/services/activityClient.test.ts`。 验证：红→绿。 完成判据：端点与 plan §3.2 逐行对应。 来源：`plan.md#3.2`。
- [ ] T113 [REQ-04] [AC-03] [Phase 4] [Size: S] [P] 编写 signupClient 测试：报名/审核/候补/请假。 依赖：T110。 文件：`frontend/tests/services/signupClient.test.ts`。 验证：红→绿。 完成判据：端点与契约一致。 来源：`plan.md#3.2`。
- [ ] T114 [REQ-10] [AC-04] [Phase 4] [Size: S] [P] 编写 shiftClient 测试：我的排班/签到签退/推荐候选/确认/冲突预检。 依赖：T110。 文件：`frontend/tests/services/shiftClient.test.ts`。 验证：红→绿。 完成判据：端点与契约一致。 来源：`plan.md#3.2`。
- [ ] T115 [REQ-14] [AC-06] [Phase 4] [Size: S] [P] 编写 statsClient 测试：趋势/热度/算法/质量/系统/导出。 依赖：T110。 文件：`frontend/tests/services/statsClient.test.ts`。 验证：红→绿。 完成判据：AC-16 数值一致性的前端取数通道成立。 来源：`plan.md#3.2`。
- [ ] T116 [REQ-20] [AC-11] [Phase 4] [Size: S] [P] 编写 systemClient 测试：通知/参数配置/操作日志。 依赖：T110。 文件：`frontend/tests/services/systemClient.test.ts`。 验证：红→绿。 完成判据：端点与契约一致。 来源：`plan.md#3.2`。
- [ ] T117 [REQ-19] [AC-08] [Phase 4] [Size: S] [P] 编写 aiClient 测试：文案生成/采用/拒绝/失败提示。 依赖：T110。 文件：`frontend/tests/services/aiClient.test.ts`。 验证：红→绿。 完成判据：BIZ_AI_UNAVAILABLE 提示文案断言。 来源：`plan.md#3.3`。
- [ ] T118 [Phase 4] [Size: M] 实现 8 个 client 通过 T111~T117。 依赖：T111~T117。 文件：`frontend/src/services/*.ts`。 验证：T111~T117 全绿。 完成判据：仅转发与映射，无业务逻辑（plan §3.3 边界）。 来源：`plan.md#3.3`。
- [ ] T119 [REQ-01] [AC-09] [Phase 4] [Size: S] [P] 编写 authStore 测试：登录后 token/role/userId 持久化、登出清理、401 状态重置。 依赖：T118。 文件：`frontend/tests/stores/authStore.test.ts`。 验证：红→绿。 完成判据：角色驱动路由守卫的数据源成立。 来源：`spec.md#REQ-01、AC-09`。
- [ ] T120 [REQ-13] [AC-03] [Phase 4] [Size: S] [P] 编写 activityStore 测试：列表状态/筛选/分页/创建后刷新。 依赖：T118。 文件：`frontend/tests/stores/activityStore.test.ts`。 验证：红→绿。 完成判据：状态可序列化（便于调试）。 来源：`plan.md#3.3`。
- [ ] T121 [REQ-04] [AC-03] [Phase 4] [Size: S] [P] 编写 signupStore/shiftStore 测试：报名流/审核流/我的排班/签到状态。 依赖：T118。 文件：`frontend/tests/stores/signupStore.test.ts`、`shiftStore.test.ts`。 验证：红→绿。 完成判据：乐观更新失败回滚断言（如做乐观更新）。 来源：`plan.md#3.3`。
- [ ] T122 [REQ-14] [AC-06] [Phase 4] [Size: S] [P] 编写 statsStore 测试：各统计数据装载/刷新/时间范围筛选。 依赖：T118。 文件：`frontend/tests/stores/statsStore.test.ts`。 验证：红→绿。 完成判据：AC-16 一致性取数入口。 来源：`spec.md#AC-16`。
- [ ] T123 [Phase 4] [Size: M] 实现 5 个 store 通过 T119~T122。 依赖：T119~T122。 文件：`frontend/src/stores/*.ts`。 验证：T119~T122 全绿。 完成判据：Pinia 结构与类型安全（TS 无 any 滥用）。 来源：`plan.md#3.1`。
- [ ] T124 [Phase 4] [Size: M] [P] 搭建 Mock（Vite dev proxy / MSW）与 32 端点 mock 数据集（覆盖 Happy/Sad/边界，含 BIZ 码样例）。 依赖：T108。 文件：`frontend/mock/**`、`frontend/vite.config.ts`。 验证：`npm run dev` 前端可脱离后端跑通主页面数据。 完成判据：mock 与 plan §3.2 契约一致，联调期可一键关闭。 来源：`plan.md#3.2、§6.2`。

---

## Phase 5：前端页面交互（对应阶段 E；依赖 Phase 4 对应 Store）

- [ ] T125 [REQ-01] [AC-09] [Phase 5] [Size: M] [P] 编写登录/注册页测试（Vue Test Utils）：表单校验、错误提示、登录后按角色跳转路由。 依赖：T123。 文件：`frontend/tests/pages/Login.test.ts`、`Register.test.ts`。 验证：红→绿。 完成判据：AC-09 角色路由跳转断言（志愿者→我的排班/管理员→活动管理）。 来源：`spec.md#REQ-01、AC-09`。
- [ ] T126 [REQ-01] [AC-09] [Phase 5] [Size: M] 实现登录/注册页 + 路由守卫（角色矩阵）通过 T125。 依赖：T125。 文件：`frontend/src/pages/Login.vue`、`Register.vue`、`src/router/index.ts`。 验证：T125 全绿。 完成判据：未登录拦截、角色越界跳转被拒。 来源：`plan.md#3.1`。
- [ ] T127 [REQ-13] [AC-16] [Phase 5] [Size: M] [P] 编写活动广场页测试：列表/筛选/分页/空态/详情跳转/浏览埋点触发。 依赖：T123。 文件：`frontend/tests/pages/ActivitySquare.test.ts`。 验证：红→绿。 完成判据：AC-16 漏斗首环前端触发断言。 来源：`spec.md#REQ-13、AC-16`。
- [ ] T128 [REQ-13] [AC-16] [Phase 5] [Size: M] 实现活动广场 + 详情页通过 T127。 依赖：T127。 文件：`frontend/src/pages/ActivitySquare.vue`、`ActivityDetail.vue`。 验证：T127 全绿。 完成判据：详情展示活动-岗位-时段结构（假设岗位粒度）。 来源：`plan.md#3.1`。
- [ ] T129 [REQ-04] [AC-03] [Phase 5] [Size: M] [P] 编写报名流程测试：提交报名、冲突提示（BIZ_CONFLICT_* Toast）、满员转候补提示、等待态。 依赖：T123。 文件：`frontend/tests/pages/SignupFlow.test.ts`。 验证：红→绿。 完成判据：四类冲突提示文案（plan §3.3 表）断言。 来源：`spec.md#REQ-04/09、AC-01/03`。
- [ ] T130 [REQ-04] [AC-03] [Phase 5] [Size: M] 实现报名流程页通过 T129。 依赖：T129。 文件：`frontend/src/pages/SignupFlow.vue`。 验证：T129 全绿。 完成判据：校验失败可修正重提，不留半提交态。 来源：`plan.md#3.3`。
- [ ] T131 [REQ-10] [AC-04] [Phase 5] [Size: M] [P] 编写我的排班/签到页测试：列表（计划 vs 实计）、签到/签退按钮状态机、迟到早退标注展示、请假入口。 依赖：T123。 文件：`frontend/tests/pages/MyShifts.test.ts`。 验证：红→绿。 完成判据：AC-04 标注+计时展示断言。 来源：`spec.md#REQ-10/11、AC-04`。
- [ ] T132 [REQ-10] [AC-04] [Phase 5] [Size: M] 实现我的排班/签到页通过 T131。 依赖：T131。 文件：`frontend/src/pages/MyShifts.vue`。 验证：T131 全绿。 完成判据：BIZ_NOT_STARTED/BIZ_DUPLICATE 提示接线。 来源：`plan.md#3.3`。
- [ ] T133 [REQ-13] [AC-10] [Phase 5] [Size: M] [P] 编写活动管理页测试：创建/编辑/发布/归档操作流、状态流转按钮可用性、非法操作错误提示。 依赖：T123。 文件：`frontend/tests/pages/ActivityManage.test.ts`。 验证：红→绿。 完成判据：AC-10 状态机前端呈现断言。 来源：`spec.md#REQ-13、AC-10`。
- [ ] T134 [REQ-13] [AC-10] [Phase 5] [Size: M] 实现活动管理 + 岗位设置页通过 T133。 依赖：T133。 文件：`frontend/src/pages/ActivityManage.vue`、`PostEdit.vue`。 验证：T133 全绿。 完成判据：名额/时段/技能要求表单校验与 DB CHECK 一致。 来源：`db-design.md#5.2`。
- [ ] T135 [REQ-07] [AC-01] [Phase 5] [Size: M] [P] 编写审核与指派排班页测试：报名列表（通过/拒绝）、指派表单、冲突预检提示、候补队列查看（seq 次序）。 依赖：T123。 文件：`frontend/tests/pages/ReviewAssign.test.ts`。 验证：红→绿。 完成判据：AC-01 提示含具体冲突原因断言；AC-03 队列次序断言。 来源：`spec.md#REQ-04/05/07、AC-01/03`。
- [ ] T136 [REQ-07] [AC-01] [Phase 5] [Size: M] 实现审核与指派排班页通过 T135。 依赖：T135。 文件：`frontend/src/pages/ReviewAssign.vue`。 验证：T135 全绿。 完成判据：操作后列表即时刷新。 来源：`plan.md#3.1`。
- [ ] T137 [REQ-08] [AC-07] [Phase 5] [Size: M] [P] 编写 AI 辅助页测试：推荐候选渲染、采纳/拒绝按钮状态流转、文案生成编辑保存、AI 失败提示与人工入口。 依赖：T123。 文件：`frontend/tests/pages/AiAssist.test.ts`。 验证：红→绿。 完成判据：AC-07/AC-08 双路断言（INV-08 前端面）。 来源：`spec.md#REQ-08/18/19、AC-07/08`。
- [ ] T138 [REQ-08] [AC-07] [Phase 5] [Size: M] 实现 AI 辅助页通过 T137。 依赖：T137。 文件：`frontend/src/pages/AiAssist.vue`。 验证：T137 全绿。 完成判据：采纳落 Shift 仅经 /api/shifts/confirm（无直改数据路径）。 来源：`spec.md#INV-08`。
- [ ] T139 [REQ-12] [AC-05] [Phase 5] [Size: S] [P] 编写补录页测试：补录表单、原因必填、结果时长展示、留痕提示。 依赖：T123。 文件：`frontend/tests/pages/Makeup.test.ts`。 验证：红→绿。 完成判据：AC-05 断言（含原因必填校验）。 来源：`spec.md#REQ-12、AC-05`。
- [ ] T140 [REQ-12] [AC-05] [Phase 5] [Size: S] 实现补录页通过 T139。 依赖：T139。 文件：`frontend/src/pages/Makeup.vue`。 验证：T139 全绿。 完成判据：提交前确认弹窗提示留痕不可改。 来源：`plan.md#3.1`。
- [ ] T141 [REQ-14] [REQ-15] [AC-06] [Phase 5] [Size: M] [P] 编写 Dashboard 基础统计视图测试：时长/排行/参与率图表渲染、时间范围筛选、空态。 依赖：T123。 文件：`frontend/tests/pages/DashboardBasic.test.ts`。 验证：红→绿。 完成判据：AC-06 一致性取数（store 层已验，此处渲染断言）。 来源：`spec.md#REQ-14/15、AC-06`。
- [ ] T142 [REQ-14] [REQ-15] [AC-06] [Phase 5] [Size: M] 实现 Dashboard 基础视图（ECharts）通过 T141。 依赖：T141。 文件：`frontend/src/pages/DashboardBasic.vue`、`src/components/charts/**`。 验证：T141 全绿。 完成判据：图表数据与 API 数值一致（AC-16 前端面）。 来源：`plan.md#3.1`。
- [ ] T143 [REQ-16] [REQ-27] [AC-15] [AC-16] [Phase 5] [Size: M] [P] 编写 Dashboard 热度与漏斗测试：热度趋势图、分类对比图（AC-15）、报名漏斗（浏览→报名→审核通过→签到，首环=浏览）。 依赖：T123。 文件：`frontend/tests/pages/DashboardHeat.test.ts`。 验证：红→绿。 完成判据：AC-15/AC-16 可视化断言（含首环数值来源注释）。 来源：`spec.md#REQ-16/27、AC-15/16`。
- [ ] T144 [REQ-16] [REQ-27] [AC-15] [Phase 5] [Size: M] 实现 Dashboard 热度与漏斗视图通过 T143。 依赖：T143。 文件：`frontend/src/pages/DashboardHeat.vue`。 验证：T143 全绿。 完成判据：分类维度渲染支持多分类对比。 来源：`plan.md#3.1`。
- [ ] T145 [REQ-24] [REQ-25] [AC-14] [Phase 5] [Size: M] [P] 编写 Dashboard 算法运营与签到质量视图测试：冲突四类分布/匹配度分布/推荐采纳率/指派报名占比/候补转化率；迟到早退漏签补录率、计划 vs 实际。 依赖：T123。 文件：`frontend/tests/pages/DashboardAlgo.test.ts`。 验证：红→绿。 完成判据：AC-14 断言（渲染与源数据一致口径）。 来源：`spec.md#REQ-24/25、AC-14`。
- [ ] T146 [REQ-24] [REQ-25] [AC-14] [Phase 5] [Size: M] 实现算法运营与签到质量视图通过 T145。 依赖：T145。 文件：`frontend/src/pages/DashboardAlgo.vue`。 验证：T145 全绿。 完成判据：导出报表按钮接 /api/stats/export。 来源：`spec.md#REQ-17`。
- [ ] T147 [REQ-26] [Phase 5] [Size: M] [P] 编写 Dashboard 系统运营与画像视图测试：通知已读率/文案生成成功率/参数变更频次/操作日志统计；活跃沉默志愿者、技能分布、时段热力。 依赖：T123。 文件：`frontend/tests/pages/DashboardSystem.test.ts`。 验证：红→绿。 完成判据：AC-14 断言。 来源：`spec.md#REQ-25/26`。
- [ ] T148 [REQ-26] [Phase 5] [Size: M] 实现系统运营与画像视图通过 T147。 依赖：T147。 文件：`frontend/src/pages/DashboardSystem.vue`。 验证：T147 全绿。 完成判据：ECharts 渲染稳定（resize 适配）。 来源：`plan.md#3.1`。
- [ ] T149 [REQ-17] [AC-06] [Phase 5] [Size: S] [P] 编写导出交互测试：导出触发、加载态、失败提示（与页面统计比对入口）。 依赖：T143、T145。 文件：`frontend/tests/pages/Export.test.ts`。 验证：红→绿。 完成判据：AC-06 导出比对交互入口断言。 来源：`spec.md#REQ-17、AC-06`。
- [ ] T150 [REQ-17] [AC-06] [Phase 5] [Size: S] 实现导出交互通过 T149。 依赖：T149。 文件：`frontend/src/components/ExportButton.vue`。 验证：T149 全绿。 完成判据：文件下载失败显式提示（不静默）。 来源：`plan.md#3.3`。
- [ ] T151 [REQ-20] [AC-11] [Phase 5] [Size: S] [P] 编写通知中心测试：通知列表/已读标记/类型筛选。 依赖：T123。 文件：`frontend/tests/pages/NotificationCenter.test.ts`。 验证：红→绿。 完成判据：AC-11 断言（未读数正确）。 来源：`spec.md#REQ-20、AC-11`。
- [ ] T152 [REQ-20] [AC-11] [Phase 5] [Size: S] 实现通知中心页通过 T151。 依赖：T151。 文件：`frontend/src/pages/NotificationCenter.vue`。 验证：T151 全绿。 完成判据：轮询/刷新策略不打崩后端（可 30s 轮询）。 来源：`plan.md#3.1`。
- [ ] T153 [REQ-21] [AC-12] [Phase 5] [Size: M] [P] 编写系统管理-参数配置测试：阈值/权重表单、非法值前端预校验 + 后端拒改提示、保存后提示"后续校验生效"。 依赖：T123。 文件：`frontend/tests/pages/ParamAdmin.test.ts`。 验证：红→绿。 完成判据：AC-12 双路断言（含"不追溯"文案）。 来源：`spec.md#REQ-21、AC-12`。
- [ ] T154 [REQ-21] [AC-12] [Phase 5] [Size: M] 实现参数配置页通过 T153。 依赖：T153。 文件：`frontend/src/pages/ParamAdmin.vue`。 验证：T153 全绿。 完成判据：仅系统管理员可进（路由守卫）。 来源：`spec.md#REQ-02`。
- [ ] T155 [REQ-01] [REQ-22] [AC-09] [AC-13] [Phase 5] [Size: S] [P] 编写用户管理与操作日志页测试：用户列表/角色分配/日志查询筛选。 依赖：T123。 文件：`frontend/tests/pages/AdminUsers.test.ts`。 验证：红→绿。 完成判据：AC-09/AC-13 断言。 来源：`spec.md#REQ-01/22`。
- [ ] T156 [REQ-01] [REQ-22] [AC-09] [AC-13] [Phase 5] [Size: S] 实现用户管理与操作日志页通过 T155。 依赖：T155。 文件：`frontend/src/pages/AdminUsers.vue`、`AuditLogs.vue`。 验证：T155 全绿。 完成判据：三要素展示（操作人/时间/动作与对象）。 来源：`spec.md#REQ-22`。
- [ ] T157 [Phase 5] [Size: S] [P] 实现全站布局与路由装配：侧边菜单（按角色显隐）、面包屑、全局 Toast、响应式基础适配。 依赖：T126。 文件：`frontend/src/layouts/MainLayout.vue`、`src/router/index.ts`。 验证：手动走查 + 既有组件测试回归绿。 完成判据：菜单权限矩阵与 AC-09 角色矩阵一致。 来源：`plan.md#3.1`。

---

## Phase 6：联调、鉴权与异常契约补强（对应阶段 F）

- [ ] T158 [REQ-01] [AC-09] [Phase 6] [Size: M] 编写越权矩阵集成测试（网关+各服务联调）：志愿者/组织管理员/系统管理员×受保护端点矩阵，未登录 401、越权 403/`BIZ_FORBIDDEN`。 依赖：T035、T039、T053。 文件：`backend/gateway-service/src/test/java/com/volsign/gateway/AuthMatrixIT.java`（或独立集成测试模块）。 验证：矩阵用例全绿。 完成判据：AC-09 矩阵逐格断言；测试命名引用 AC-09。 来源：`spec.md#REQ-01/02、AC-09`。
- [ ] T159 [REQ-09] [AC-01] [AC-02] [Phase 6] [Size: M] 编写冲突拦截错误码契约测试（前后端对齐）：四类 BIZ_CONFLICT_* 的 code/message/前端 Toast 文案一致。 依赖：T053、T110。 文件：`frontend/tests/contract/conflictCodes.test.ts`、`backend/.../ConflictApiTest`（补 message 断言）。 验证：前端契约测试绿 + 后端绿。 完成判据：文案表（plan §3.3）与实际响应一致。 来源：`plan.md#3.2、§3.3`。
- [ ] T160 [AC-07] [AC-08] [Phase 6] [Size: M] [P] 编写 AI 降级链路集成测试：LLM 故障注入 → BIZ_AI_UNAVAILABLE → 前端提示 + 人工路径可用（人工指派/撰写）。 依赖：T089、T138。 文件：`backend/ai-service/src/test/java/com/volsign/ai/DegradeIT.java`。 验证：链路全绿。 完成判据：INV-08 端到端不变量成立。 来源：`spec.md#INV-08、AC-07/08`。
- [ ] T161 [AC-16] [Phase 6] [Size: S] [P] 编写统计口径一致性核对测试：同一造数集下各统计 API 数值与明细/页面一致（对账脚本式断言）。 依赖：T101、T103、T105。 文件：`backend/analysis-service/src/test/java/com/volsign/analysis/ConsistencyIT.java`。 验证：全绿。 完成判据：AC-16 全部数值可复算一致。 来源：`spec.md#AC-16`。
- [ ] T162 [Phase 6] [Size: S] [P] 编写 traceId 全链路冒烟测试：网关→user→scheduling 串调，日志收集断言 traceId 一致、Feign 降级日志含 traceId。 依赖：T005、T053。 文件：`backend/gateway-service/src/test/java/com/volsign/gateway/TraceSmokeIT.java`。 验证：全绿。 完成判据：plan §4.5 可观测要求逐条断言。 来源：`plan.md#4.5`。

---

## Phase 7：E2E 冒烟、部署与收尾（对应阶段 G / M6）

- [ ] T163 [AC-03] [AC-04] [Phase 7] [Size: S] 编写 E2E 冒烟脚本（Playwright/HTTP 脚本，按可用性定）：登录→浏览→报名→审核→签到→统计查看主链路 Happy Path。 依赖：T157、T158。 文件：`frontend/e2e/smoke.spec.ts`。 验证：CI 可跑、全绿。 完成判据：主链路无阻断；失败输出截图/日志。 来源：`plan.md#6.2 M6`。
- [ ] T164 [Phase 7] [Size: S] 文档同步收口：表规模数字已统一为 17 张（2026-12-23 提前收口）；核对 spec/plan/db-design/tasks 四文档一致性并更新文档索引。 依赖：T006。 文件：`spec.md`、`plan.md`、`db-design.md`（仅数字表述行）。 验证：全文检索旧表述无残留。 完成判据：四文档表规模表述一致（17）。 来源：预检结论①。
- [ ] T165 [Phase 7] [Size: S] 编写测试报告模板与执行汇总（按 AC-01~16 逐条列出通过证据链接）。 依赖：T163。 文件：`docs/test-report.md`（若课程要求模板则用课程模板）。 验证：AC 矩阵全勾。 完成判据：每条 AC 有可复核证据（测试名/截图）。 来源：AGENTS §4 验证证据。
- [ ] T166 [Phase 7] [Size: M] 编写一键启动脚本（db 初始化→Nacos→6 服务→gateway→前端）与健康检查脚本（各 /actuator/health 探活、失败显式报错）。 依赖：T003、T004、T006。 文件：`deploy/start-all.ps1`、`deploy/health-check.ps1`。 验证：全新环境按 README 步骤跑通主链路。 完成判据：M6 判定成立；脚本任一步失败即终止并输出原因（Fail-Fast）。 来源：`plan.md#6.2 M6`。
- [ ] T167 [Phase 7] [Size: S] 模拟生产环境（独立 MySQL/Nacos 部署）执行 AC-01~16 验收回归并归档结果。 依赖：T163、T166。 文件：`docs/acceptance/`（结果归档目录）。 验证：AC-01~16 全部通过。 完成判据：spec AC 清单 100% 通过并留证。 来源：`spec.md#5、#11.2`；`plan.md#6.2`。

---

## 后续/待确认任务（假设项与外部约束；未经确认不展开为正式任务）

> 依据 AGENTS §1/§5：假设项先按 plan §1.2"先按假设落地"执行；下列项在实施中若被触发，先澄清再拆任务。

- [ ] O-11 [已确认 2026-12-23] 排班冲突阈值：单日 8h / 间隔 30min 经用户裁决确认（T003 集中配置）。
- [ ] O-13 [已确认 2026-12-23] 匹配度权重 0.5/0.3/0.2 经用户裁决确认。
- [ ] O-15 [已确认 2026-12-22] 自行接入外部大模型 HTTP API（LlmGateway 适配层），由大模型生成活动文案，提示词放入 Nacos 配置管理；失败降级 BIZ_AI_UNAVAILABLE（AD-5）。
- [ ] O-DB-1 [待确认] MySQL 小版本：统一对齐 8.0.x 同一小版本；CHECK 约束需 8.0.16+。
- [ ] O-DB-3 [待确认] 备份与保留边界：当前策略=全量保留+软删除；若课程要求备份/归档策略，补运维任务。
- [ ] O-E2E [需项目定制] 测试断言 API 以课程文档为准；T008 适配层已预留，规范到位后仅替换适配层实现。
- [ ] O-STAT-1 [待确认] 分类热度无独立端点（并入 /api/stats/heat 分类维度）；若要求独立 /api/stats/categories，补 1 对测试+实现任务（analysis-service）。
- [ ] O-OPS-1 [待确认] 多实例部署需 ShedLock/分布式锁（@Scheduled 幂等）；当前单实例假设（plan §4.3），触发条件=部署多实例。
- [ ] O-OPS-2 [待确认] 访问日志中间件（Nginx 可选）未展开为任务；触发条件=部署环境有反向代理需求。

---

## 任务统计

| 阶段 | 任务数 | 说明 |
| --- | --- | --- |
| Phase 1 | 9（T001~T009） | 骨架与公共约束（TDD 豁免） |
| Phase 2 | 18（T010~T027） | 领域 TDD 成对（9 组） |
| Phase 3 | 80（T028~T107） | 数据层 6 + user 6 + activity 8 + scheduling 28 + system 8 + ai 6 + analysis 18 |
| Phase 4 | 17（T108~T124） | 前端契约/Client/Store/Mock |
| Phase 5 | 33（T125~T157） | 前端页面 TDD 成对 |
| Phase 6 | 5（T158~T162） | 联调、鉴权、契约补强 |
| Phase 7 | 5（T163~T167） | E2E、部署、文档同步 |
| 合计 | **167** | 含 9 项待确认（不计入正式执行） |

