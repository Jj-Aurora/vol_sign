# 技术实施方案 (plan.md) —— 社区志愿服务排班签到系统

> **版本：** 2.2 ｜ **状态：** 待评审 ｜ **日期：** 2026-12-23
> **变更记录：** v2.0 按用户决策（2026-12-21）将架构由单体修订为**微服务 + Nacos**，并将 **TDD** 显式化为开发流程；spec.md §10 已同步。v2.1 按用户决策（2026-12-22）确定 AI 来源为**自行接入大模型分析、提示词放入 Nacos 配置管理**；spec.md O-15 已同步。v2.2 按用户决策（2026-12-23）明确分工：排班与排班推荐只用算法（匹配度计算、冲突检测、排班形成），AI 仅做 AI 活动文案生成；spec.md SCN-05/AC-07/§10 已同步。同日用户裁决：O-11（8h/30min）/O-13（0.5/0.3/0.2）/O-14（无量化）/O-16（作者陆俊）关闭，表规模统一 17 张，db-design 同步「推荐采纳/RECO_ADOPT」口径。
> 依据：`spec.md`（已评审定稿）、`AGENTS.md`（v3.2）、`constitution.md`（**空文件**，治理以 `AGENTS.md` 为准）、用户决策。

---

## 1. 审查结论与架构决策

### 1.1 文档信息与上下文

| 项 | 内容 |
|---|---|
| 系统定位 | 社区志愿服务排班签到系统（毕业设计，完整交付包） |
| 规模 | 7 模块、4 角色、17 张表、2 复杂流程、2 核心算法 |
| 架构 | 微服务：6 业务服务 + 1 网关；Nacos 注册/配置中心；OpenFeign 同步调用 |
| 后端栈 | Java 8 + Spring Boot 2.7.18 + Spring Cloud 2021.0.x + Spring Cloud Alibaba(Nacos) + MyBatis + MySQL 8.0 + Redis |
| 前端栈 | Vue 3 + TypeScript + Vite + Vue Router + Pinia + Element Plus + ECharts |
| 开发方法 | **TDD（Red-Green-Refactor）**，测试命名引用 spec 的 AC 编号 |
| 目标路径 | 支撑 `tasks.md` 拆分、接口/页面/测试设计与代码实现 |

### 1.2 Spec 审查结果

**已明确**（来源 `spec`）：INV-01~08；SCN-01~08、REQ-01~23、AC-01~13；范围边界（Out：周期活动、换班、扫码签到、WebSocket）；技术应用要求（缓存、定时任务、完整交付包）。

**缺失/假设补齐**（小缺口，不阻塞）：

| 缺口 | 处理 | 影响 |
|---|---|---|
| O-11 阈值默认值 | **已确认 2026-12-23：** 单日 8h、最小间隔 30min（Nacos 可配置） | INV-02/03、AC-02/12 |
| O-13 匹配权重 | **已确认 2026-12-23：** 技能 0.5 + 时段 0.3 + 活跃度 0.2（可配置常量） | REQ-08 |
| O-15 AI 来源 | **用户决策（2026-12-22）：** 自行接入外部大模型 HTTP API，由大模型生成活动文案；经 ai-service 封装，**提示词放入 Nacos 配置管理**（动态刷新），失败降级 | REQ-19 |
| 岗位粒度 | **假设：** 排班粒度 = 活动-岗位-时段 | 领域模型 |
| 服务单实例部署 | **假设：** 毕设环境每服务单实例（定时任务无并发抢占问题） | §4.3 |
| `constitution.md` 为空 | **[需项目定制]** 后续条款若冲突 → AGENTS §5 熔断 | 治理 |

**微服务化新增风险（用户已确认接受，显式记录）**：
- R-M1 服务间一致性：INV-05（名额）跨 activity/scheduling 两服务 → 补偿式两阶段（§4.4），非分布式事务。
- R-M2 复杂度/工作量上升：本地需启动 Nacos + 7 进程 → 提供一键启动脚本（M6 交付物）。
- R-M3 微服务数据自治：**每服务独立 MySQL database**（同一实例，禁止共享库/跨库外键），analysis 经 Feign 拉取聚合，不做跨库联表。

**核心 Unhappy Paths**：AC-01/02 冲突拦截、AC-03 候补递补、AC-05 补录留痕、AC-07/08 AI 失败降级、AC-09 越权、AC-12 非法参数；新增 Feign 超时/失败路径（名额占位失败 → 报名失败 Fail-Fast，不留悬挂状态）。

### 1.3 合宪性（AGENTS）承接与显式偏差

- **极简 vs 微服务（显式偏差记录）**：AGENTS §3 倾向极简；用户显式决策采用微服务（2026-12-21），属人类授权的方案变更，已先同步文档。**仍以 YAGNI 控制粒度**：不引入 Seata/Outbox/Service Mesh/K8s/事件总线。
- **先证后码（AGENTS §4）**：TDD 为强制流程（§5.0）；测试命名引用 AC 编号。
- **Fail-Fast（AGENTS §4）**：业务冲突 Result 显式返回；Feign/DB 故障抛异常；禁止吞异常。
- **熔断（AGENTS §5）**：实现中与本方案冲突 → 停止实现，先更新文档。

### 1.4 核心架构决策（含显式权衡）

| # | 决策 | 候选方案与优劣 | 选择理由 | 来源 |
|---|---|---|---|---|
| AD-1 | **微服务：6 业务服务 + 网关**（user/activity/scheduling/analysis/ai/system + gateway） | A) 微服务（贴合用户要求、毕设展示性强，运维成本高）；B) 单体（简单但违背用户决策）；C) 粗粒度 2-3 服务（折中） | 用户显式要求"微服务那一套"；服务按业务闭环切分以**最小化跨服务事务** | 用户决策 2026-12-21 |
| AD-2 | **Java 8 兼容版本矩阵：SB 2.7.18 + Spring Cloud 2021.0.x + Spring Cloud Alibaba 2021.0.6.x(Nacos 2.2.x)** | A) Java 17 + SB3 + SC 2023（与 Java 8 指定冲突）；B) 指定矩阵（Java 8 官方兼容线） | 团队既定 Java 8（spec §10）；该矩阵为 Java 8 线成熟组合，Lettuce/Feign/Gateway 均兼容 | spec §10 + Prompt §三.6 |
| AD-3 | **冲突检测/匹配为纯函数领域服务**（位于 scheduling-service，无状态） | A) 纯领域服务（表格驱动可测）；B) SQL 判定（难测） | INV-01~04 是核心价值，必须集中确定性可测 | spec INV、AC-01/02 |
| AD-4 | **Result 显式结果模型 + 全局异常处理器**；Feign 失败映射为 BIZ/5xx | A) 全异常；B) Result 分界 | 可预期 vs 不可预期语义清晰，前端统一拦截 | AGENTS §4 |
| AD-5 | **独立 ai-service + Sentinel 降级**：LLM 外呼只发生在 ai-service，业务服务经 Feign 调用，失败返回 `BIZ_AI_UNAVAILABLE` | A) 各服务直连 LLM（密钥散落、不可控）；B) 独立服务（隔离、可 Mock、降级统一） | INV-08 人工路径始终可用；LLM 故障不外溢 | spec INV-08、O-15 |
| AD-6 | **Nacos 统一注册 + 配置**：阈值、Redis、LLM Key、AI 提示词、开关均入 Nacos 配置（dataId 分组） | A) 本地 yml（改参需重启，AC-12 体验差）；B) Nacos（动态刷新 @RefreshScope） | 用户指定 Nacos 管理配置；支撑 AC-12 参数修改即时生效 | 用户决策 + AC-12 |
| AD-7 | **一致性：服务内本地事务 + 跨服务补偿式两阶段 + 最终一致**，拒绝 Seata/Outbox | A) Seata AT（重、毕设收益低）；B) Outbox+事件（引入事件基础设施）；C) 补偿（简单、够用） | 名额/递补场景有限，补偿路径明确；YAGNI | AGENTS YAGNI + R-M1 |

---

## 2. 领域建模与核心抽象

### 2.1 核心领域概念与服务归属

| 服务 | 聚合根 | 实体/子结构 | 值对象 | 对应 REQ |
|---|---|---|---|---|
| user-service | User、VolunteerProfile | SkillTag、AvailabilitySlot、UserRole | — | REQ-01~03 |
| activity-service | Activity | Post（岗位：名额/余量/时段）、浏览事件记录 | TimeSlot、ActivityStatus、Category | REQ-13、REQ-27（分类/浏览） |
| scheduling-service | Signup、Shift、AttendanceRecord、LeaveRequest | WaitlistEntry、冲突拦截/推荐采纳事件记录 | TimeSlot、MatchScore、ConflictViolation、SignupStatus、AttendanceStatus | REQ-04~12（核心算法） |
| analysis-service | StatAggregate（聚合表） | — | — | REQ-14~17、REQ-24~27（Dashboard 全量） |
| ai-service | AiSuggestion（建议记录） | — | — | REQ-18/19 |
| system-service | Notification、ParamConfig、OperationLog | — | — | REQ-20~22 |
| gateway-service | —（无领域） | — | — | 鉴权转发、统一错误 |

**领域服务（scheduling-service 内，纯函数）**：
- `ConflictDetectionService`：`(已有 TimeSlot 集合, 可服务时段, 目标 TimeSlot, 阈值)` → `List<ConflictViolation>`（OVERLAP / DAILY_CAP / MIN_GAP / OUT_OF_AVAILABILITY）。
- `MatchScoreService`：`(档案, 岗位需求, 权重)` → `MatchScore`。
- `WaitlistPolicyService`：候补递补次序（报名先后）。

**仓储接口**：各服务 Domain 定义、Infrastructure 用 MyBatis 实现；**禁止跨服务共享仓储/共享数据库文件**（R-M3）。

### 2.2 状态流转与不变量

**Activity 状态机（Mermaid）**：

```mermaid
stateDiagram-v2
    [*] --> 草稿: 创建
    草稿 --> 招募中: 发布
    招募中 --> 进行中: 定时任务(到达开始时间)
    进行中 --> 已结束: 定时任务(到达结束时间)
    已结束 --> 已归档: 归档
    草稿 --> [*]: 删除
    note right of 招募中: 仅此状态可报名/指派
    note right of 已归档: 不可再排班/报名
```

**Signup/Shift/Attendance 状态流**：Signup：`待审核 → 已通过(生成Shift)/已拒绝`；满员→`候补中`→递补`已通过`；`已通过→已请假(释放名额)`。Shift：`已确认→已完成/已请假`。AttendanceRecord：`正常|迟到|早退|补录(留痕)`。

**状态迁移实现（State 设计模式，用户决策 2026-12-22）**：Activity、Signup、Shift、LeaveRequest 的生命周期迁移与 AttendanceRecord 的签到→签退流转统一采用 State 设计模式——每个状态封装为独立状态类（如 `DraftState`、`PendingState`），合法迁移规则集中在状态对象中，实体持有状态引用并委托其完成迁移；非法迁移显式返回 `BIZ_STATE_INVALID`，不在实体或服务层堆叠 if-else 分支。迟到、早退、补录仍为附加标注（INV-07 口径不变），不建模为状态。

**不变量落点**：

| 不变量 | 所属服务 | 落点 | 兜底 |
|---|---|---|---|
| INV-01~04 | scheduling | ConflictDetectionService 前置校验 | 事务内 check-then-insert |
| INV-05 | activity(名额) + scheduling(报名) | **补偿式两阶段**（§4.4） | 占位接口原子扣减；失败补偿释放 |
| INV-06 | scheduling | 一 Shift 至多一条有效记录 | DB 唯一索引 shift_id |
| INV-07 | scheduling | 时长纯函数计算 | — |
| INV-08 | ai + scheduling/activity | AI 结果仅"建议"，`/confirm` 人工生效 | Sentinel 降级返回 BIZ_AI_UNAVAILABLE |

### 2.3 系统结构建议

**服务间通信契约**（OpenFeign，同步、超时 3s、Sentinel 降级）：

| Feign 调用 | 方向 | 用途 | 失败策略 |
|---|---|---|---|
| activity-client | scheduling → activity | 岗位/名额查询、**占名额/释放名额** | 占位失败→报名失败；释放失败→记补偿日志+告警（最终一致） |
| user-client | scheduling → user | 档案/可服务时段/活跃度（匹配输入） | 失败→拒绝排班（Fail-Fast） |
| ai-client | activity → ai | AI 活动文案生成；不参与排班与排班推荐 | 失败→BIZ_AI_UNAVAILABLE（人工路径） |
| notify-client | scheduling/activity → system | 排班确认/递补/活动提醒通知 | 失败→记日志，不阻断业务（通知非前提） |
| data-client | analysis → user/activity/scheduling | 统计源数据与统计事件（冲突拦截、推荐采纳、活动浏览，定时拉取聚合） | 失败→本轮聚合跳过，下轮重试 |

**后端服务内分层**（每个服务统一，依赖 interfaces → application → domain ← infrastructure）：

```
{service}/
├── domain/          # 实体/值对象/领域服务/仓储接口（禁依赖 DB/HTTP/Spring Web）
├── application/     # 用例编排、事务边界(@Transactional)、Result 组装
├── infrastructure/  # MyBatis Mapper、MySQL/Redis、Feign 实现、Clock
└── interfaces/web/  # Controller、DTO、全局异常处理器、鉴权拦截
```

**允许/禁止依赖**：

| 规则 | 说明 |
|---|---|
| 允许 | 服务间仅经 Feign 契约调用；共享一个极薄 `common-lib`（仅 DTO/错误码/Result，无业务逻辑） |
| 禁止 | 共享数据库文件；服务直连他服务 DB；Controller 写业务规则；Vue 承载 INV 校验；业务服务直连外部 LLM |

**前端结构**（不变）：`views / components / stores / services(统一 API Client→网关) / composables / types`。

### 2.4 关键抽象

| 抽象 | 用途 |
|---|---|
| `Result<T>` + `BizError(code)` | 可预期业务结果（common-lib 共享） |
| Feign Client 接口族（activity/user/ai/notify/data-client） | 服务间契约，可 Mock/WireMock 测试 |
| `LlmGateway`（ai-service 内） | 自行接入的大模型 HTTP API 封装，RestTemplate + 超时/降级；提示词从 Nacos 加载 |
| `ClockProvider` | 时间可测试性（迟到/早退、状态流转） |
| `AuthContext`（网关签发 JWT + 各服务拦截器校验角色） | AC-09 越权拦截 |
| `ParamConfigClient`（Nacos @RefreshScope） | 阈值动态生效（AC-12） |
| 状态类族 `ActivityState`/`SignupState`/`ShiftState`/`LeaveState`（State 设计模式） | 状态迁移规则集中于状态对象，非法迁移统一拒绝 `BIZ_STATE_INVALID`（§2.2） |

---

## 3. 前后端边界与 API 契约

### 3.1 页面与前端架构

| 页面组 | 路由（前缀） | 角色 | Store |
|---|---|---|---|
| 登录/注册 | /login, /register | 全部 | auth |
| 活动广场/详情 | /activities | 志愿者 | activity |
| 我的排班/签到/请假 | /my | 志愿者 | schedule |
| 活动管理（创建/发布/审核/排班/AI） | /manage/* | 组织负责人、社区管理员 | activity, schedule |
| 签到补录 | /manage/attendance | 社区管理员 | schedule |
| 数据分析/报表 | /stats | 社区管理员 | stats |
| 通知中心 | /notifications | 全部 | notification |
| 系统管理 | /admin | 系统管理员 | admin |

- 鉴权：路由守卫 + JWT（网关统一校验，服务内做角色细粒度拦截）。
- 加载/空态/错误态：`useLoading/useError` + 统一拦截器 + 全局 Toast。
- 前端只面向**网关**（baseURL 单一入口），不感知服务拆分。

### 3.2 API 契约（对外经网关，URL/语义与 v1.0 保持一致）

> 统一响应包裹 `{ success, code, message, data }`；业务失败 HTTP 200 + BIZ code；鉴权 401/403；系统故障 500 + traceId。
> 网关路由：`/api/auth/**→user`，`/api/profile|/api/admin/users→user`，`/api/activities/**→activity`，`/api/signups|/api/leaves|/api/shifts|/api/conflicts|/api/attendance→scheduling`，`/api/stats→analysis`，`/api/ai→ai`，`/api/notifications|/api/admin/configs|/api/admin/logs→system`。

| 接口路径 (URL) | Method | 功能描述 | 核心 Request | 核心 Response | 异常状态码 |
|---|---|---|---|---|---|
| /api/auth/register | POST | 注册（默认志愿者） | {username,password,name} | {userId} | 400 BIZ_USER_EXISTS |
| /api/auth/login | POST | 登录 | {username,password} | {token,role,userId} | 401 BIZ_BAD_CREDENTIALS |
| /api/profile | GET/PUT | 档案（技能、可服务时段） | ProfileDTO | ProfileDTO | 401/403 |
| /api/activities | GET | 活动列表（Redis 缓存） | ?status&keyword&page | Page<ActivityDTO> | 401 |
| /api/activities | POST | 创建活动（草稿） | ActivityCreateDTO | {activityId} | 400/403 |
| /api/activities/{id}/publish | PUT | 发布 | — | OK | 403 BIZ_STATE_INVALID |
| /api/activities/{id}/archive | PUT | 归档 | — | OK | 403 BIZ_STATE_INVALID |
| /api/activities/{id}/posts | POST | 设置岗位（名额/时段） | PostDTO | {postId} | 400/403 |
| /api/signups | POST | 报名（冲突检测+占名额） | {activityId,postId} | {signupId,status} | BIZ_CONFLICT_* / BIZ_FULL |
| /api/signups/{id}/approve | PUT | 审核通过（生成排班） | — | {shiftId} | BIZ_CONFLICT_* |
| /api/signups/{id}/reject | PUT | 审核拒绝（释放名额） | — | OK | 403 |
| /api/signups/waitlist | GET | 候补队列 | ?postId | List<WaitlistEntryDTO> | 403 |
| /api/leaves | POST | 请假 | {shiftId,reason} | {leaveId} | BIZ_STATE_INVALID |
| /api/leaves/{id}/handle | PUT | 请假处理（释放名额+递补） | {approved} | OK | 403 |
| /api/shifts/assign | POST | 指派排班 | {postId,userIds[]} | List<ShiftDTO> | BIZ_CONFLICT_* |
| /api/shifts/recommend | POST | 排班推荐（MatchScore 候选，不落排班） | {postId} | List<RecommendDTO> | BIZ_AI_UNAVAILABLE |
| /api/shifts/{id}/confirm | PUT | 人工确认推荐生效 | {userIds[]} | List<ShiftDTO> | BIZ_CONFLICT_* |
| /api/conflicts/check | POST | 冲突预检（体验用） | {userId,timeSlot} | List<ConflictViolation> | 400 |
| /api/attendance/checkin | POST | 签到 | {shiftId} | {recordId,status} | BIZ_NOT_STARTED / BIZ_DUPLICATE |
| /api/attendance/checkout | POST | 签退（实时时长） | {recordId} | AttendanceDTO | BIZ_NOT_CHECKED_IN |
| /api/attendance/makeup | POST | 补录（留痕） | {shiftId,in,out,reason} | AttendanceDTO | 403 |
| /api/ai/copy | POST | AI 文案生成（可编辑） | {activityId,tone} | {draft} | BIZ_AI_UNAVAILABLE |
| /api/stats/duration | GET | 时长统计/排行 | ?range | List<StatDTO> | 403 |
| /api/stats/participation | GET | 参与率 | ?activityId | StatDTO | 403 |
| /api/stats/heat | GET | 热度趋势 | ?range | List<TrendDTO> | 403 |
| /api/stats/export | GET | 报表导出 | ?format | 文件流 | 403/500 |
| /api/stats/algorithm | GET | 排班算法运营统计（冲突四类/匹配度/推荐采纳/漏斗/候补/来源占比） | ?range | AlgoStatDTO | 403 |
| /api/stats/quality | GET | 签到质量与画像统计（异常率/计划实对比/活跃/技能/时段热力） | ?range | QualityStatDTO | 403 |
| /api/stats/system | GET | 系统运营统计（通知已读/文案生成成功率/参数变更/日志） | ?range | SystemStatDTO | 403 |
| /api/activities/{id}/view | POST | 活动浏览埋点（漏斗首环） | — | OK | 401 |
| /api/notifications | GET/PUT | 通知列表/已读 | — | Page<NotificationDTO> | 401 |
| /api/admin/users | GET/PUT | 用户与角色管理 | UserDTO | OK | 403 |
| /api/admin/configs | GET/PUT | 阈值配置（Nacos 动态） | ConfigDTO | OK | 400 BIZ_INVALID_PARAM |
| /api/admin/logs | GET | 操作日志 | ?range&page | Page<LogDTO> | 403 |

**业务错误码**：`BIZ_CONFLICT_OVERLAP / BIZ_CONFLICT_DAILY_CAP / BIZ_CONFLICT_MIN_GAP / BIZ_CONFLICT_OUT_OF_AVAILABILITY / BIZ_FULL / BIZ_STATE_INVALID / BIZ_DUPLICATE / BIZ_AI_UNAVAILABLE / BIZ_INVALID_PARAM / BIZ_FORBIDDEN / BIZ_USER_EXISTS / BIZ_BAD_CREDENTIALS / BIZ_REMOTE_FAILED`。

### 3.3 前后端联动验证约束

| 约束目标 | 约束内容 | 验证/落地方式建议 |
|---|---|---|
| 环境与配置 | 前端 baseURL 与网关一致 | `.env` + Vite proxy 指向网关；启动脚本检查 |
| 类型契约 | TS 类型与 DTO 完全一致 | common-lib DTO 为源，评审比对 `types/` |
| 异常拦截 | Store/Service 统一拦截，不向 UI 抛未处理异常 | axios 拦截器转 BizError；含 Feign 失败的 BIZ_REMOTE_FAILED |
| 错误反馈 | 4xx/5xx/业务失败必须用户级提示 | 全局 Toast（BIZ code→文案映射表） |
| 契约同步 | 网关路由/参数变更强制同步前端 service | AGENTS 文档同步 + 评审检查 |

**模型映射**：HTTP DTO →（MapStruct 1.5.x，Java 8 兼容）→ Command → Domain；Feign 侧 DTO 收敛于 common-lib，**不含业务逻辑**。

---

## 4. 非功能性设计

### 4.1 防御性策略 (Fail-Fast)

| 类型 | 例子 | 处理 |
|---|---|---|
| 业务结果 | 冲突、名额满、状态不合法、AI 不可用 | Result + BIZ code（HTTP 200），前端提示 |
| 系统故障 | DB 异常、Feign 超时（非降级路径）、代码缺陷 | 抛异常 → 各服务全局处理器 → 500 + traceId |
| 远程依赖失败 | 名额占位 Feign 失败 | 报名整体失败，不留悬挂占位（补偿释放） |
| AI 失败 | LLM 超时/限流 | `BIZ_AI_UNAVAILABLE`（业务降级，INV-08） |

- Sentinel 规则：Feign 调用超时 3s、异常熔断降级；ai-client 降级返回 BIZ_AI_UNAVAILABLE，notify-client 降级记日志。
- **禁止吞异常/默认值兜底**（AGENTS §4）。

### 4.2 配置与环境（Nacos）

| 配置 | 位置（Nacos dataId） | 动态刷新 |
|---|---|---|
| 阈值默认值（单日 8h/间隔 30min）、匹配权重 | `vol-sign-common.yaml`（共享组） | @RefreshScope（AC-12） |
| 各服务数据源（独立 MySQL database）、端口 | `vol-sign-{service}.yaml` | 否（启动加载） |
| Redis、LLM URL/Key、开关（LLM Mock） | `vol-sign-common.yaml` + 环境变量注入敏感项 | 是 |
| AI 提示词（活动文案生成模板） | `vol-sign-ai-prompt.yaml`（Nacos dataId） | 是 |

- 启动期校验：Nacos 不可达 → 启动失败（fail-fast）；必填配置缺失 → 启动失败。
- 多环境：Nacos namespace `dev/test`；test 用独立测试 database（或 Testcontainers MySQL）+ miniredis（**假设**，若课程测试规范禁止再降级为内存实现）。

### 4.3 缓存与定时任务

- **Redis（cache-aside）**：活动列表、参数配置；写路径主动失效。**假设**：每服务单实例，`@Scheduled` 无并发抢占；若未来多实例再引 ShedLock（YAGNI 暂不引入）。
- **定时任务归属**：activity-service（活动状态流转 AC-10）、system-service（活动提醒→通知 AC-11）、analysis-service（统计预聚合）。

### 4.4 事务边界与跨服务一致性（R-M1）

| 业务操作 | 事务边界 | 一致性策略 |
|---|---|---|
| 报名/审核/指派（scheduling 内） | 冲突检测 + 落 Shift 同一本地事务 | 事务内 check-then-insert |
| 名额占位（跨 activity/scheduling） | **补偿式两阶段**：Feign 原子占位（activity 本地事务扣减余量）→ scheduling 落库；scheduling 失败 → 补偿释放 | 非分布式事务；占位失败/超时→整体失败（Fail-Fast）；补偿失败→写补偿日志 + 人工介入（系统管理页可见） |
| 请假处理（释放+递补） | scheduling 本地事务 + Feign 释放名额 + notify | 递补最终一致；通知失败不阻断 |
| 签到/签退 | 单记录事务 | shift_id 唯一索引（INV-06） |

### 4.5 可观测性

- 网关生成 `traceId`（MDC），经请求头透传各服务（Feign 拦截器续传），日志统一格式 `traceId | service | user | action`。
- 关键业务日志 + OperationLog（审计 AC-13）；补偿/降级事件必须告警级日志。
- 健康检查：各服务 `/actuator/health`（Nacos 心跳双重可见）。

---

## 5. 测试驱动与验收契约 (Test-First, TDD)

> **[需项目定制]：** 测试断言 API 以课程文档为准，冲突触发 AGENTS §5 熔断。

### 5.0 TDD 开发流程（强制，AGENTS §4 先证后码）

1. **Red**：先写失败测试，命名/Tag 直接引用 AC（如 `should_reject_when_AC01_overlap`）。
2. **Green**：最小实现使测试通过。
3. **Refactor**：保持测试绿，清理孤儿代码（AGENTS §3）。
4. 任务完成定义 = 测试通过 + 文档同步检查；契约变更 → 熔断先行。

### 5.1 各层测试目标（每服务独立测试金字塔）

| 层 | 目标 | 工具（Java 8 兼容） | 边界 |
|---|---|---|---|
| Domain | 不变量、状态机、冲突检测、匹配评分 | JUnit 5 + @ParameterizedTest（表格驱动） | 纯内存，无 Spring/DB/Feign |
| Application | 用例编排、补偿流程、递补事务 | JUnit 5 + Mockito 4.x（mock 仓储/Feign） | 不测 SQL |
| API 集成 | 契约、鉴权、状态码、DTO | @SpringBootTest + MockMvc + 测试 database | 单服务内 |
| Feign 契约 | 消费方/提供方接口对齐 | WireMock stub 模拟提供方，校验序列化契约 | scheduling↔activity 等 5 组 |
| 前端 | Store/Service、关键组件 | Vitest + Vue Test Utils（API Mock 注入） | 不直连真实后端 |
| 算法专项 | REQ-08/09 设计-实现-对比测试（vs 先来先得基准） | JUnit 5 基准对比 | 算法测试交付物 |
| E2E 冒烟 | 网关→服务主链路（登录→报名→签到） | 脚本级 HTTP 断言（M6） | 交付验收 |

### 5.2 表格驱动测试设计示例（ConflictDetectionService）

用例命名引用 AC 编号。输入：目标排班 `10:00-12:00`，阈值默认（单日 8h、间隔 30min）。

| # | 已有排班 | 可服务时段 | 当日累计 | 期望结果 | 对应 AC/INV |
|---|---|---|---|---|---|
| T1 | 09:00-11:00 | 全天 | 2h | BIZ_CONFLICT_OVERLAP | AC-01 / INV-01 |
| T2 | 08:00-08:30 | 全天 | 7.5h | BIZ_CONFLICT_DAILY_CAP | AC-02 / INV-02 |
| T3 | 08:00-09:40 | 全天 | 1.7h | BIZ_CONFLICT_MIN_GAP | AC-02 / INV-03 |
| T4 | 无 | 13:00-18:00 | 0 | BIZ_CONFLICT_OUT_OF_AVAILABILITY | AC-02 / INV-04 |
| T5 | 08:00-09:30 | 08:00-18:00 | 1.5h | 通过 | Happy 反例 |
| T6 | 08:00-09:20 + 12:30-14:00 | 08:00-18:00 | 2.8h | 通过 | 多段边界 |
| T7 | 08:00-12:00 | 08:00-18:00 | 4h | OVERLAP + DAILY_CAP（多冲突全量返回） | AC-02 组合 |
| T8 | （占名额 Feign 失败场景，Application 层） | — | — | 报名失败、无 Shift 残留 | R-M1 补偿 |

匹配评分表格驱动：固定权重断言**排序稳定性**而非绝对分值（容忍 O-13 调权）。

### 5.3 验收场景映射（AC → 测试 → Done）

| AC | 测试位置（服务） | Done 判定 |
|---|---|---|
| AC-01/02 | Domain 表格（T1~T7，scheduling）+ API 集成 | 全绿且无脏数据 |
| AC-03 | Application（scheduling 补偿递补）+ API | 队列次序与通知断言通过 |
| AC-04 | Application + API（scheduling） | 记录唯一、标注正确 |
| AC-05 | API 补录 + 留痕断言（scheduling） | 补录人/时间/原因非空 |
| AC-06 | API 统计一致性 + 导出比对（analysis） | 数值一致 |
| AC-07/08 | Application mock ai-client 成功/失败两路（scheduling/activity） | 推荐不自动生效；失败降级人工 |
| AC-09 | API 越权矩阵（4 角色 × 各服务）+ 网关 401/403 | 全部拒绝 |
| AC-10 | 定时任务单测（activity，ClockProvider 虚拟时间） | 状态自动流转 |
| AC-11 | 事件→通知断言（system，notify-client 失败不阻断） | 通知生成 |
| AC-12 | Nacos 配置动态刷新 + 非法值拒绝（system + scheduling 复跑 T2） | 新阈值即时生效 |
| AC-13 | OperationLog 断言（system） | 三要素齐全 |
| AC-14 | API 统计断言（analysis，源事件造数比对算法运营/签到质量/系统运营） | 各指标与源事件一致 |
| AC-15 | 分类热度聚合断言（analysis） | 按分类聚合正确 |
| AC-16 | 漏斗断言（activity 浏览埋点→scheduling 报名链路→analysis 聚合） | 首环浏览量正确、各级一致 |

### 5.4 追踪关系闭环

`spec.md(AC-nn) → plan.md(§5.3) → 测试名/Tag(@Tag("AC-nn")) → 代码`；`tasks.md` 任务标注 REQ/AC/服务归属；测试报告按 AC 汇总通过率（交付物）。

---

## 6. 实施路径与风险限制

### 6.1 分阶段建议（支撑 tasks.md）

1. **阶段 A（基础设施）**：Nacos 部署接入、网关骨架、common-lib、user-service（登录鉴权 TDD 先行）。
2. **阶段 B（算法先行）**：scheduling-service 的冲突检测 + 匹配评分（纯 TDD 表格驱动）。
3. **阶段 C（业务纵切）**：activity + scheduling 业务链（SCN-03→01→02），含补偿式占名额。
4. **阶段 D（增强交付）**：analysis、system、ai、缓存/定时任务、E2E 冒烟、测试报告、一键启动脚本。

### 6.2 实施里程碑（每个端到端可运行可测试）

| 里程碑 | 内容 | 端到端验收 |
|---|---|---|
| M1 | Nacos + 网关 + common-lib + user-service + 前端登录骨架 | 4 角色经网关登录、越权拒绝（AC-09） |
| M2 | scheduling 领域算法（TDD）+ activity-service 活动管理 | 算法测试报告；活动状态机（AC-10） |
| M3 | 报名/审核/候补/请假 + 指派 + 占名额补偿 + 排班推荐确认流 | AC-01/02/03/07 + T8 |
| M4 | 签到签退/标注/补录 | AC-04/05 |
| M5 | analysis + system（通知/参数/日志）+ 缓存 + 定时任务 + Dashboard 全量统计（REQ-24~27，含分类/埋点） | AC-06/10/11/12/13/14/15/16 |
| M6 | ai 文案 + E2E 冒烟 + 全量回归 + 一键启动脚本 + 测试报告 | 全 AC 通过，完整交付包 |

### 6.3 技术限制与假设

- **版本矩阵（AD-2）**：SB 2.7.18 + Spring Cloud 2021.0.x + Spring Cloud Alibaba 2021.0.6.x（Nacos 2.2.x）为 Java 8 官方兼容线；**风险：** 均处于维护收尾期，毕设范围可接受；升级 SB3 需整体迁移 Java 17（超出范围）。
- **微服务复杂度（R-M2）**：本地开发需 Nacos + 7 进程，M6 交付一键启动脚本（PowerShell/bash）缓解；这是用户确认接受的取舍。
- **MySQL per-service database（R-M3）**：每服务独立 database（同实例），禁止共享库；跨服务统计经 Feign 聚合（每服务单实例假设）。
- **假设不成立的影响**：多实例部署 → 引 ShedLock（小改）；课程测试规范与 JUnit5 冲突 → 仅换测试 API，不动架构；LLM 供应商变化 → 仅改 ai-service 的 LlmGateway 实现。
- **明确不引入（YAGNI）**：Seata、Outbox/事件总线、Service Mesh、K8s、Saga 编排器、WebSocket、动态 RBAC、CQRS。
- **[需项目定制]**：课程文档测试规范、`constitution.md` 后续条款——冲突即 AGENTS §5 熔断。
