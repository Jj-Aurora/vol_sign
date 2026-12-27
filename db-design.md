# 数据库设计文档 (db-design.md) —— 社区志愿服务排班签到系统

## 文档元信息

| 项 | 内容 |
|---|---|
| 状态 | 草案（待评审） |
| 作者 | 待确认（由 TRAE 数据库架构师角色生成，署名请用户确认） |
| 日期 | 2026-12-21 |
| 关联需求文档 | `spec.md`（2026-12-21 版：含 REQ-24~27 Dashboard 扩充、MySQL 技术栈变更） |
| 关联设计文档 | `plan.md` v2.0（微服务 + Nacos，R-M3 数据自治） |

---

## 1. 设计背景与目标

- **业务背景概述**：系统覆盖用户权限、活动、排班、签到、通知、数据分析、系统管理 7 大模块（REQ-01~27），核心不变量为时间冲突拦截（INV-01~04）、名额（INV-05）、服务记录唯一（INV-06）、实计时长（INV-07）、AI 人工确认（INV-08）。
- **设计目标与原则**：
  - 数据模型与 REQ/INV 严格一致、可追溯（ENTITY/REL/TABLE/FIELD 均标注来源）。
  - 微服务数据自治：每服务独立 database，库内用外键，跨库引用用业务校验（见 §5）。
  - 全局唯一 ID 支撑跨服务关联；全量保留 + 软删除支撑审计可追溯（REQ-22）。
  - 索引仅依据已识别查询路径设计，不臆造。

---

## 2. 术语表 (Glossary)

| 术语 | 数据模型含义 |
|---|---|
| 全局唯一 ID | 雪花型 BIGINT（19 位），跨服务仅存 ID 引用，不做跨库映射表（假设 DB-A4） |
| 库内外键 | 同一 service database 内的 FOREIGN KEY + 级联规则 |
| 跨服务引用 | 不同 service database 间的 ID 引用，物理上无外键，靠业务层校验（经 OpenFeign 同步调用）+ 补偿 + 巡检（用户确认：跨服务一律走 Feign） |
| 软删除 | `deleted` 标志 + `deleted_at` 时间，数据不物理删除（REQ-22 可追溯） |
| 统计事件 | 冲突拦截 / 推荐采纳 / 活动浏览 的事实记录（REQ-24~27），供 analysis 聚合 |
| 计数器列 | `remaining_quota` 等冗余计数值，事务内原子扣减（INV-05） |
| 字典值 | 以配置维护的可选值集合（活动分类），非独立表（假设 DB-A2） |

---

## 3. 数据库选型说明

| 项 | 内容 | 来源 |
|---|---|---|
| 数据库类型 | 关系型 | spec §10 |
| 引擎 / 方言 | MySQL（InnoDB） | 用户决策 2026-12-21（原 spec §10 SQLite，经用户授权变更，spec/plan 已同步） |
| 版本 | 8.0.x（假设 DB-A3：按 8.0 设计；CHECK 约束依赖 8.0.16+ 强制能力） | 用户选项确认"MySQL 8.0" |
| 部署形态 | 单实例；**每服务独立 database**（vol_user / vol_activity / vol_scheduling / vol_ai / vol_system / vol_analysis），禁止共享库 | 用户确认 2026-12-21；plan R-M3 |

- **采用前提**：上游指定技术栈（Java 8 + Spring Boot + MyBatis）经用户决策自 SQLite 变更为 MySQL 8.0；本文档不追溯"为何选 MySQL"，仅记录采用前提与适配约束。
- **适配约束与已知影响**：
  - 服务内引用完整性可用外键；跨库引用不可用外键 → §5 替代机制。
  - 字符集 utf8mb4（排序 utf8mb4_general_ci，假设 DB-A3）；枚举用 ENUM（字典可迁移 VARCHAR，见 §8 扩展性）。
  - Java 8 + MySQL 8.0 驱动兼容性由 plan AD-2 版本矩阵覆盖（mysql-connector-j 8.0.x）。

---

## 4. 概念数据模型 (CDM)

### 4.1 ERD 描述

```mermaid
erDiagram
    USER_ACCOUNT ||--o| VOLUNTEER_PROFILE : "1:1 档案"
    VOLUNTEER_PROFILE ||--o{ AVAILABILITY_SLOT : "1:N 可服务时段"
    USER_ACCOUNT ||--o{ SIGNUP : "1:N 报名(跨库)"
    ACTIVITY ||--o{ POST : "1:N 岗位"
    POST ||--o{ SIGNUP : "1:N 报名(跨库)"
    POST ||--o{ WAITLIST_ENTRY : "1:N 候补(跨库)"
    SIGNUP ||--o| SHIFT : "1:1 排班"
    SHIFT ||--o| ATTENDANCE_RECORD : "1:1 服务记录"
    SHIFT ||--o{ LEAVE_REQUEST : "1:N 请假"
    POST ||--o{ AI_SUGGESTION : "1:N AI建议(跨库)"
    ACTIVITY ||--o{ VIEW_EVENT : "1:N 浏览事件"
    USER_ACCOUNT ||--o{ NOTIFICATION : "1:N 通知(跨库)"
    USER_ACCOUNT ||--o{ OPERATION_LOG : "1:N 操作日志(跨库)"
```

> 实线关系（同库）为外键；标注"跨库"的关系物理上无外键，仅 ID 引用（REL-04/06/09/12 跨库部分）。

### 4.2 核心实体清单

| 标识 | 实体 | 所属服务/库 | 来源 |
|---|---|---|---|
| ENTITY-01 | 用户账号 (UserAccount) | user-service / vol_user | REQ-01 |
| ENTITY-02 | 志愿者档案 (VolunteerProfile) | user-service / vol_user | REQ-02 |
| ENTITY-03 | 可服务时段 (AvailabilitySlot) | user-service / vol_user | REQ-02、INV-04 |
| ENTITY-04 | 活动 (Activity) | activity-service / vol_activity | REQ-13 |
| ENTITY-05 | 岗位 (Post) | activity-service / vol_activity | REQ-13、INV-05 |
| ENTITY-06 | 报名 (Signup) | scheduling-service / vol_scheduling | REQ-04 |
| ENTITY-07 | 候补 (WaitlistEntry) | scheduling-service / vol_scheduling | REQ-06 |
| ENTITY-08 | 排班 (Shift) | scheduling-service / vol_scheduling | REQ-05/08、INV-01~04 |
| ENTITY-09 | 服务记录 (AttendanceRecord) | scheduling-service / vol_scheduling | REQ-11/12、INV-06/07 |
| ENTITY-10 | 请假 (LeaveRequest) | scheduling-service / vol_scheduling | REQ-07 |
| ENTITY-11 | 通知 (Notification) | system-service / vol_system | REQ-20 |
| ENTITY-12 | 系统参数 (ParamConfig) | system-service / vol_system | REQ-22、AC-12 |
| ENTITY-13 | 操作日志 (OperationLog) | system-service / vol_system | REQ-22 |
| ENTITY-14 | 统计事件 (StatEvent/ViewEvent) | scheduling / activity 库 | REQ-24~27 |
| ENTITY-15 | AI 建议 (AiSuggestion) | ai-service / vol_ai | REQ-18/19、INV-08 |
| ENTITY-16 | 统计聚合 (StatAggregate) | analysis-service / vol_analysis | REQ-14~17/24~27 |

### 4.3 实体关系清单

| 标识 | 关系 | 类型 | 外键 | 来源 |
|---|---|---|---|---|
| REL-01 | UserAccount 1—1 VolunteerProfile | 1:1 | 是（vol_user 内） | REQ-02 |
| REL-02 | VolunteerProfile 1—N AvailabilitySlot | 1:N | 是 | REQ-02、INV-04 |
| REL-03 | Activity 1—N Post | 1:N | 是（vol_activity 内） | REQ-13 |
| REL-04 | UserAccount 1—N Signup；Post 1—N Signup | 1:N / 1:N | **否（跨库）** | REQ-04 |
| REL-05 | Signup 1—1 Shift（审核通过生成；指派可无 Signup） | 1:1(0..1) | 是（vol_scheduling 内，可空） | REQ-05 |
| REL-06 | Post 1—N WaitlistEntry；Signup 1—1 WaitlistEntry | 1:N / 1:1 | Signup 是；Post/User 否（跨库） | REQ-06 |
| REL-07 | Shift 1—1 AttendanceRecord | 1:1 | 是（含唯一约束） | INV-06 |
| REL-08 | Shift 1—N LeaveRequest | 1:N | 是 | REQ-07 |
| REL-09 | UserAccount 1—N Notification | 1:N | **否（跨库）** | REQ-20 |
| REL-10 | Activity 1—N ViewEvent | 1:N | 是（vol_activity 内） | REQ-27 |
| REL-11 | Shift/Signup 1—N StatEvent | 1:N | 否（事件按业务 ID 关联） | REQ-24 |
| REL-12 | Post 1—N AiSuggestion | 1:N | **否（跨库）** | REQ-18 |
| REL-13 | StatAggregate 逻辑依赖各服务事实数据 | 引用（非 FK） | 否 | REQ-14~17/24~27 |

---

## 5. 逻辑数据模型 (LDM)

> 通用列约定（各表默认具备，表内不再重复）：`id BIGINT PRIMARY KEY`（全局唯一 ID，假设 DB-A4）；`created_at DATETIME NOT NULL`、`updated_at DATETIME NOT NULL`（来源：归纳）。软删除列 `deleted TINYINT(1) NOT NULL DEFAULT 0` + `deleted_at DATETIME NULL` 仅在下述**可删除实体**上设置（用户、档案、时段、活动、岗位）；事实/日志/事件类表**不设删除路径**（全量保留，用户确认）。

### 5.1 user-service（vol_user）

**TABLE-01 user_account（用户账号）** — ENTITY-01

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| id | BIGINT | PK | 全局唯一 ID | 假设 DB-A4 |
| username | VARCHAR(50) | NOT NULL, UNIQUE | 登录名 | REQ-01 |
| password_hash | VARCHAR(100) | NOT NULL | 密码哈希（不存明文） | REQ-01、假设 DB-A3 |
| real_name | VARCHAR(50) | NOT NULL | 姓名 | REQ-01 |
| role | ENUM('VOLUNTEER','ORGANIZER','COMMUNITY_ADMIN','SYS_ADMIN') | NOT NULL | 4 角色（spec §4） | REQ-01 |
| status | TINYINT | NOT NULL DEFAULT 1 | 1 正常 / 0 停用 | 归纳 |
| last_login_at | DATETIME | NULL | 最近登录 | 归纳 |
| deleted / deleted_at | — | 软删除 | — | 用户确认 |

**TABLE-02 volunteer_profile（志愿者档案）** — ENTITY-02

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| user_id | BIGINT | NOT NULL, UNIQUE, FK→user_account.id | 1:1（REL-01） | REQ-02 |
| phone | VARCHAR(20) | NULL | 联系方式（展示脱敏为逻辑层职责） | 归纳 |
| skills | JSON | NULL | 技能标签数组（REQ-25 画像来源） | REQ-02 |
| service_hours_cached | DECIMAL(10,2) | NOT NULL DEFAULT 0 | 累计服务时长缓存（权威值在 attendance，INV-07） | REQ-14 归纳 |
| activity_score | DECIMAL(5,2) | NOT NULL DEFAULT 0 | 活跃度评分（匹配维度，O-13） | REQ-08 |
| deleted / deleted_at | — | 软删除 | — | 用户确认 |

**TABLE-03 availability_slot（可服务时段）** — ENTITY-03

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| profile_id | BIGINT | NOT NULL, FK→volunteer_profile.id | 1:N（REL-02） | REQ-02 |
| weekday | TINYINT | NOT NULL, CHECK(1~7) | 星期 | REQ-02、INV-04 |
| start_time / end_time | TIME | NOT NULL, CHECK(end>start) | 时段 | REQ-02、INV-04 |

> 生命周期：随档案编辑**覆盖式更新**，不设软删除（归纳）。

### 5.2 activity-service（vol_activity）

**TABLE-04 activity（活动）** — ENTITY-04

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| title | VARCHAR(100) | NOT NULL | 标题 | REQ-13 |
| category | VARCHAR(32) | NOT NULL DEFAULT '' | 活动分类（字典值，Nacos/参数配置维护） | REQ-27、用户确认（字段+字典） |
| description | TEXT | NULL | 描述（可为 AI 生成文案落地） | REQ-19 |
| location | VARCHAR(200) | NULL | 地点 | REQ-13 |
| start_time / end_time | DATETIME | NOT NULL, CHECK(end>start) | 起止时间 | REQ-13 |
| status | ENUM('DRAFT','RECRUITING','ONGOING','FINISHED','ARCHIVED') | NOT NULL DEFAULT 'DRAFT' | 状态机（spec SCN-03） | REQ-13 |
| view_count | INT | NOT NULL DEFAULT 0 | 浏览计数（与 view_event 对账，REQ-27） | REQ-27 |
| created_by | BIGINT | NOT NULL | 创建人（跨库引用 user_id） | REQ-13 |
| deleted / deleted_at | — | 软删除（仅草稿可删，业务层控制） | — | 用户确认 |

**TABLE-05 post（岗位）** — ENTITY-05

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| activity_id | BIGINT | NOT NULL, FK→activity.id | 1:N（REL-03） | REQ-13 |
| name | VARCHAR(50) | NOT NULL | 岗位名 | REQ-13 |
| required_skills | JSON | NULL | 技能要求（匹配维度） | REQ-08 |
| quota | INT | NOT NULL, CHECK(quota>0) | 名额 | INV-05 |
| remaining_quota | INT | NOT NULL, CHECK(0<=remaining<=quota) | 余量计数器（事务内原子扣减） | INV-05 |
| post_start / post_end | DATETIME | NOT NULL, CHECK(end>start) | 岗位时段（排班粒度） | 假设（plan 岗位粒度） |
| deleted / deleted_at | — | 软删除 | — | 用户确认 |

**TABLE-06 view_event（活动浏览事件）** — ENTITY-14 部分

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| activity_id | BIGINT | NOT NULL, FK→activity.id | 1:N（REL-10） | REQ-27 |
| viewer_id | BIGINT | NULL | 浏览者（跨库引用，允许为空则计匿名） | REQ-27 归纳 |
| viewed_at | DATETIME | NOT NULL | 浏览时间 | REQ-27 |

> 全量保留，不设删除路径（用户确认）。

### 5.3 scheduling-service（vol_scheduling）

**TABLE-07 signup（报名）** — ENTITY-06

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| user_id | BIGINT | NOT NULL | 报名人（跨库引用，无 FK） | REQ-04 |
| post_id | BIGINT | NOT NULL | 报名岗位（跨库引用，无 FK） | REQ-04 |
| activity_id | BIGINT | NOT NULL | 冗余列（查询便利，经 post 校验一致） | 归纳 |
| status | ENUM('PENDING','APPROVED','REJECTED','WAITLISTED','LEFT','CANCELLED') | NOT NULL DEFAULT 'PENDING' | 状态流（spec SCN-01） | REQ-04~07 |
| UNIQUE(user_id, post_id) | — | 唯一约束 | 一人一岗位一次报名（防重复） | 归纳（REQ-04） |

> 状态表达生命周期（含 CANCELLED），不设软删除（归纳）。

**TABLE-08 waitlist_entry（候补）** — ENTITY-07

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| signup_id | BIGINT | NOT NULL, FK→signup.id, UNIQUE | 1:1（REL-06） | REQ-06 |
| post_id | BIGINT | NOT NULL | 岗位（跨库引用，冗余便于队列查询） | REQ-06 |
| user_id | BIGINT | NOT NULL | 候补人（跨库引用） | REQ-06 |
| seq | INT | NOT NULL | 排队次序（报名先后，递补依据） | REQ-06、A-01 |
| status | ENUM('WAITING','PROMOTED','EXITED') | NOT NULL DEFAULT 'WAITING' | 候补状态 | REQ-06 |

**TABLE-09 shift（排班）** — ENTITY-08

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| signup_id | BIGINT | NULL, FK→signup.id, UNIQUE | 1:1（REL-05）；指派可为空 | REQ-05 |
| user_id | BIGINT | NOT NULL | 志愿者（跨库引用；冲突检测/我的排班核心列） | REQ-05 |
| post_id / activity_id | BIGINT | NOT NULL | 跨库引用 + 冗余 | 归纳 |
| time_start / time_end | DATETIME | NOT NULL, CHECK(end>start) | 服务时段（INV-01~03 判定对象） | INV-01~03 |
| source | ENUM('SIGNUP','ASSIGN','RECOMMEND') | NOT NULL | 来源（REQ-24 占比统计） | REQ-24 归纳 |
| status | ENUM('CONFIRMED','COMPLETED','LEFT') | NOT NULL DEFAULT 'CONFIRMED' | 状态流 | REQ-05/07 |
| match_score | DECIMAL(5,2) | NULL | 匹配度（O-13 权重可调，仅记录值） | REQ-08 |

**TABLE-10 attendance_record（服务记录）** — ENTITY-09

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| shift_id | BIGINT | NOT NULL, FK→shift.id, **UNIQUE** | 一 Shift 至多一条有效记录 | INV-06 |
| check_in / check_out | DATETIME | NULL / NULL, CHECK(check_out>=check_in) | 签到/签退 | REQ-11 |
| duration_minutes | INT | NULL, CHECK(duration_minutes>=0) | 实计时长（=签退-签到，INV-07） | INV-07 |
| status | ENUM('NORMAL','LATE','EARLY','LATE_EARLY','MISSED','MAKEUP') | NOT NULL | 异常标注（REQ-25 统计来源） | REQ-12 |
| makeup | TINYINT(1) | NOT NULL DEFAULT 0 | 是否补录 | REQ-12 |
| makeup_operator_id | BIGINT | NULL | 补录人（跨库引用） | REQ-12 |
| makeup_reason | VARCHAR(200) | NULL | 补录原因（留痕） | REQ-12 |

> 全量保留，不设删除路径；补录留痕三要素（人/时间/原因）由业务层保证非空（AC-05）。

**TABLE-11 leave_request（请假）** — ENTITY-10

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| shift_id | BIGINT | NOT NULL, FK→shift.id | 1:N（REL-08） | REQ-07 |
| user_id | BIGINT | NOT NULL | 请假人（跨库引用） | REQ-07 |
| reason | VARCHAR(200) | NULL | 原因 | REQ-07 |
| status | ENUM('PENDING','APPROVED','REJECTED') | NOT NULL DEFAULT 'PENDING' | 处理状态 | REQ-07 |
| handled_by / handled_at | BIGINT / DATETIME | NULL | 处理人（跨库）/时间 | 归纳 |

**TABLE-12 stat_event（统计事件：冲突拦截 / 推荐采纳）** — ENTITY-14 部分

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| event_type | ENUM('CONFLICT_BLOCK','RECO_ADOPT') | NOT NULL | 事件类型 | REQ-24 |
| conflict_type | ENUM('OVERLAP','DAILY_CAP','MIN_GAP','OUT_OF_AVAILABILITY') | NULL，CHECK(event_type='CONFLICT_BLOCK' 时非空) | 冲突四类分布 | REQ-24、INV-01~04 |
| ref_user_id / ref_post_id | BIGINT | NULL | 业务关联（跨库引用） | REQ-24 归纳 |
| detail | JSON | NULL | 快照（时段、阈值等，供对账） | 归纳 |
| occurred_at | DATETIME | NOT NULL | 发生时间 | REQ-24 |

> 全量保留（用户确认）；推荐采纳亦可用 ai_suggestion.status 表达，本表为统计统一入口（假设 DB-A2，避免 analysis 跨多源拼装）。

### 5.4 ai-service（vol_ai）

**TABLE-13 ai_suggestion（AI 建议）** — ENTITY-15

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| biz_type | ENUM('SCHEDULE_RECOMMEND','COPY') | NOT NULL | 排班推荐 / 文案 | REQ-18/19 |
| ref_post_id / ref_activity_id | BIGINT | NULL | 业务关联（跨库引用） | REQ-18/19 |
| content | TEXT | NOT NULL | 建议内容快照（可追溯） | INV-08 |
| status | ENUM('PENDING','ADOPTED','REJECTED','FAILED') | NOT NULL DEFAULT 'PENDING' | 建议不直接生效（INV-08） | INV-08 |
| created_by / decided_at | BIGINT / DATETIME | NULL | 申请人（跨库）/确认时间 | 归纳 |

### 5.5 system-service（vol_system）

**TABLE-14 notification（通知）** — ENTITY-11

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| user_id | BIGINT | NOT NULL | 接收人（跨库引用） | REQ-20 |
| type | ENUM('SHIFT_CONFIRM','WAITLIST_PROMOTE','ACTIVITY_REMIND','LEAVE_RESULT','SYSTEM') | NOT NULL | 通知类型（REQ-26 已读率统计） | REQ-20/26 |
| title / content | VARCHAR(200) / TEXT | NOT NULL / NULL | 标题/内容 | REQ-20 |
| read_flag | TINYINT(1) | NOT NULL DEFAULT 0 | 已读标志 | REQ-20 |

**TABLE-15 param_config（系统参数）** — ENTITY-12

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| config_key | VARCHAR(50) | NOT NULL, UNIQUE | 参数键（阈值、分类字典等） | REQ-22、AC-12 |
| config_value | VARCHAR(500) | NOT NULL | 参数值（非法值拒改，AC-12） | AC-12 |
| description | VARCHAR(200) | NULL | 说明 | 归纳 |
| updated_by | BIGINT | NULL | 修改人（跨库引用） | REQ-22 |

**TABLE-16 operation_log（操作日志）** — ENTITY-13

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| operator_id | BIGINT | NOT NULL | 操作人（跨库引用） | REQ-22 |
| action | VARCHAR(50) | NOT NULL | 动作（审核/指派/补录/参数修改…） | REQ-22 |
| target_type / target_id | VARCHAR(30) / BIGINT | NOT NULL / NULL | 作用对象 | REQ-22 |
| detail | JSON | NULL | 细节快照 | 归纳 |

> 全量保留；三要素（人/时间/动作+对象）非空由库约束 + 业务层共同保证（AC-13）。

### 5.6 analysis-service（vol_analysis）

**TABLE-17 stat_aggregate（统计聚合）** — ENTITY-16

| 字段 | 类型 | 约束 | 说明 | 来源 |
|---|---|---|---|---|
| metric_code | VARCHAR(50) | NOT NULL | 指标码（service_hours / signup_funnel / conflict_block…） | REQ-14~17/24~27 |
| period_type | ENUM('DAY','WEEK','MONTH') | NOT NULL | 周期 | 归纳 |
| period_start | DATE | NOT NULL | 周期起点 | 归纳 |
| dim | VARCHAR(50) | NOT NULL DEFAULT '' | 维度（分类/冲突类型/角色，可空串） | REQ-24~27 |
| value | DECIMAL(20,2) | NOT NULL | 数值 | 归纳 |
| UNIQUE(metric_code, period_type, period_start, dim) | — | 唯一约束 | 重复聚合幂等覆盖 | 归纳 |

### 5.7 索引设计

> 依据来自 spec 查询路径（REQ 描述归纳）；无依据处标注"待确认"。

| 索引名 | 表 | 字段 | 类型 | 创建依据 | 来源 |
|---|---|---|---|---|---|
| uk_username | user_account | username | 唯一 | 登录/查重（REQ-01） | REQ-01 |
| idx_role | user_account | role | 普通 | 角色管理筛选（REQ-23） | 归纳 |
| uk_profile_user | volunteer_profile | user_id | 唯一 | REL-01 | REQ-02 |
| idx_slot_profile | availability_slot | profile_id | 普通 | INV-04 查询 | REQ-02 |
| idx_activity_status_time | activity | status, start_time | 复合 | 活动列表筛选+分页（REQ-13） | 归纳 |
| idx_activity_category | activity | category | 普通 | 分类热度（REQ-27） | REQ-27 |
| idx_post_activity | post | activity_id | 普通 | 岗位查询（REQ-13） | 归纳 |
| idx_view_event_act_time | view_event | activity_id, viewed_at | 复合 | 漏斗聚合（REQ-27） | REQ-27 |
| uk_signup_user_post | signup | user_id, post_id | 唯一 | 防重复报名 | 归纳 |
| idx_signup_post_status | signup | post_id, status | 复合 | 审核列表/候补判定（REQ-04/06） | 归纳 |
| idx_signup_user | signup | user_id | 普通 | 我的报名（REQ-04） | 归纳 |
| idx_waitlist_post_seq | waitlist_entry | post_id, seq | 复合 | 递补取队首（REQ-06） | REQ-06 |
| uk_shift_signup | shift | signup_id | 唯一（可空） | REL-05 1:1 | REQ-05 |
| idx_shift_user_time | shift | user_id, time_start | 复合 | 我的排班 + 冲突检测高频查询（INV-01~04） | INV-01~04 |
| idx_shift_post | shift | post_id | 普通 | 排班名单（REQ-05） | 归纳 |
| uk_attendance_shift | attendance_record | shift_id | 唯一 | INV-06 | INV-06 |
| idx_attendance_user | attendance_record | user_id | 普通 | 时长统计/排行（REQ-14） | REQ-14 |
| idx_leave_shift | leave_request | shift_id | 普通 | 请假处理（REQ-07） | 归纳 |
| idx_stat_event_type_time | stat_event | event_type, occurred_at | 复合 | 算法运营聚合（REQ-24） | REQ-24 |
| idx_suggest_ref | ai_suggestion | ref_post_id, ref_activity_id | 普通 | 建议查询（REQ-18） | 归纳 |
| idx_notify_user_read_time | notification | user_id, read_flag, created_at | 复合 | 通知列表/未读（REQ-20） | 归纳 |
| idx_log_operator_time | operation_log | operator_id, created_at | 复合 | 日志查询（REQ-22） | 归纳 |
| idx_log_target | operation_log | target_type, target_id | 复合 | 对象追溯（REQ-22） | 归纳 |
| uk_stat_agg | stat_aggregate | metric_code, period_type, period_start, dim | 唯一 | 幂等聚合 | 归纳 |

---

## 6. 数据完整性约束

| 约束标识 | 内容 | 手段 | 来源 |
|---|---|---|---|
| CONSTRAINT-01 | 全部主键唯一（全局唯一 ID） | PK | 假设 DB-A4 |
| CONSTRAINT-02 | 库内外键（REL-01/02/03/05/06(signup)/07/08/10） | FOREIGN KEY，级联策略：ON DELETE RESTRICT / ON UPDATE CASCADE（软删除为主，物理删除受限） | 用户确认"库内外键" |
| CONSTRAINT-03 | 跨服务引用（REL-04/06(post,user)/09/12、created_by/operator_id 等） | **业务层校验（经 OpenFeign 同步调用对应服务，禁止跨库联表/直连他库）+ 补偿（plan §4.4）+ 数据巡检（校验脚本，计划任务级，运维边界外）**；一致性风险见 §10 | 用户确认"跨服务业务校验"；用户确认"跨服务用 Feign"（2026-12-21） |
| CONSTRAINT-04 | 唯一性：username、profile.user_id、signup(user_id,post_id)、attendance.shift_id、shift.signup_id、param.config_key、stat_aggregate 组合 | UNIQUE | INV-06 等 / 归纳 |
| CONSTRAINT-05 | 业务检查：quota>0、0≤remaining_quota≤quota、end>start、check_out≥check_in、duration_minutes≥0、weekday 1~7、stat_event 冲突类型非空 | CHECK（MySQL 8.0.16+ 强制） | INV-05/07 等 |
| CONSTRAINT-06 | 名额原子扣减（INV-05） | 事务内 `UPDATE post SET remaining=remaining-1 WHERE remaining>0` + 计数列校验（双保险） | INV-05 |
| CONSTRAINT-07 | 软删除实体不物理删除；事实/日志/事件表无删除路径 | 业务层约定 + 权限（无 DELETE 接口） | 用户确认"全量保留+软删除" |
| CONSTRAINT-08 | 状态迁移合法性（活动/报名/排班/请假状态机） | 业务层（域状态机），DB 仅约束枚举域 | spec SCN-01/03、归纳 |

> 说明：状态机合法性属应用层职责（plan §2.2），数据库不做状态迁移级约束（避免双重规则来源）；数据库保证"值域 + 唯一 + 引用 + 数值边界"四类底线。

---

## 7. 数据字典

### 7.1 枚举值定义

| 枚举 | 值 | 含义 | 来源 |
|---|---|---|---|
| role | VOLUNTEER / ORGANIZER / COMMUNITY_ADMIN / SYS_ADMIN | 志愿者/组织负责人/社区管理员/系统管理员 | spec §4 |
| activity.status | DRAFT / RECRUITING / ONGOING / FINISHED / ARCHIVED | 草稿→招募中→进行中→已结束→已归档 | REQ-13 |
| signup.status | PENDING / APPROVED / REJECTED / WAITLISTED / LEFT / CANCELLED | 待审核/已通过/已拒绝/候补中/已请假/已取消 | REQ-04~07 |
| waitlist.status | WAITING / PROMOTED / EXITED | 等待/已递补/已退出 | REQ-06 |
| shift.status | CONFIRMED / COMPLETED / LEFT | 已确认/已完成/已请假 | REQ-05/07 |
| attendance.status | NORMAL / LATE / EARLY / LATE_EARLY / MISSED / MAKEUP | 正常/迟到/早退/迟到+早退/漏签/补录 | REQ-12 |
| leave.status | PENDING / APPROVED / REJECTED | 待处理/已批准/已拒绝 | REQ-07 |
| stat_event.event_type | CONFLICT_BLOCK / RECO_ADOPT | 冲突拦截/推荐采纳 | REQ-24 |
| stat_event.conflict_type | OVERLAP / DAILY_CAP / MIN_GAP / OUT_OF_AVAILABILITY | 四类冲突 | INV-01~04 |
| ai_suggestion.status | PENDING / ADOPTED / REJECTED / FAILED | 待确认/已采纳/已拒绝/生成失败 | INV-08 |
| notification.type | SHIFT_CONFIRM / WAITLIST_PROMOTE / ACTIVITY_REMIND / LEAVE_RESULT / SYSTEM | 排班确认/候补递补/活动提醒/请假结果/系统 | REQ-20 |
| stat_aggregate.period_type | DAY / WEEK / MONTH | 聚合周期 | 归纳 |

### 7.2 数据格式规范

- 字符集：utf8mb4 / 排序 utf8mb4_general_ci（假设 DB-A3）。
- 时间：DATETIME，格式 `YYYY-MM-DD HH:MM:SS`，时区 Asia/Shanghai（假设 DB-A3）；TIME 仅用于 availability_slot。
- ID：BIGINT（19 位全局唯一 ID，雪花型，假设 DB-A4）；跨服务字段一律存 ID 不存冗余业务数据（stat_aggregate/value 类统计列除外）。
- JSON 列（skills、required_skills、detail）：MySQL 8 JSON 类型，业务层保证结构（假设 DB-A3）。
- 布尔：TINYINT(1)（0/1）。
- 软删除：`deleted`（0/1）+ `deleted_at`。

---

## 8. 非功能需求

| 项 | 要求 | 落点 |
|---|---|---|
| 性能 | 核心查询走索引（§5.7）；统计查询读 stat_aggregate 预聚合表（REQ-14~17/24~27），不做在线全表聚合 | 索引 + 预聚合（plan §4.3 定时任务） |
| 扩展性 | 枚举列可迁移 VARCHAR + 字典（活动分类已是字典模式）；按服务分库，天然支持未来按服务扩容 | §3、§7 |
| 安全性 | 密码仅存哈希；手机号等个人信息展示脱敏（逻辑层）；操作日志全量留痕（REQ-22）；数据库账号按服务最小权限（每服务账号仅授权本库） | TABLE-01/16、假设 DB-A3 |
| 备份/恢复 | **待确认**：spec 未提出备份需求，责任边界见 §9 | 待确认 O-DB-3 |

---

## 9. 数据生命周期管理

| 项 | 策略 | 来源 |
|---|---|---|
| 保留策略 | **全量保留**：用户、档案、时段、活动、岗位软删除；报名/排班/服务记录/请假用状态表达生命周期；日志/事件/通知/建议不删除 | 用户确认 2026-12-21 |
| 归档策略 | **暂无**（全量保留决策下不设归档）；若未来数据量增长再评估历史表归档 | 用户确认（替代"定期归档"选项） |
| 删除策略 | 无物理删除路径；软删除仅限可删除实体（§5 通用约定） | 用户确认 |
| 备份与恢复 | **待确认（O-DB-3）**：毕设交付物未含备份方案；责任边界——数据库级备份属部署运维范畴，本文档仅记录"无已确认备份需求" | spec 未涉及 |

---

## 10. 外部依赖与集成

| 依赖 | 数据交互 | 同步/一致性策略 | 来源 |
|---|---|---|---|
| 外部 LLM 服务 | ai-service 调用外部 API，结果快照存 ai_suggestion | 不回写外部系统；失败仅影响建议生成（INV-08 人工路径不受影响） | REQ-18/19 |
| 微服务间（Feign） | 跨库 ID 引用校验（占名额/释放、档案查询）；analysis 定时拉取事实与统计事件聚合 | 补偿式两阶段 + 最终一致（plan §4.4）；聚合失败下轮重试 | plan §4.4、R-M3 |
| Nacos | 基础设施配置（数据源、Redis、LLM Key） | 运行时配置，不落库 | plan §4.2 |
| param_config ↔ 运行时参数 | 业务参数（阈值、分类字典）权威存储在 param_config 表 | **假设 DB-A5**：param_config 为权威源，写入后失效 Redis 缓存即时生效（AC-12）；plan §4.2 的 Nacos 动态项仅限基础设施配置。若后续确认"阈值以 Nacos 为权威"，则 param_config 降级为审计视图（**待确认 O-DB-2**） | 归纳 + 待确认 |

---

## 11. 风险、假设与待确认项

**假设**（生成设计时采用，均标注于对应表/约束）：

| # | 假设 | 影响 |
|---|---|---|
| DB-A1 | MySQL 8.0.x 单实例；每服务独立 database | 外键边界、权限模型 |
| DB-A2 | 统计事件按源服务分表（stat_event + view_event + ai_suggestion.status），analysis 聚合 | 表数量、REQ-24~27 实现 |
| DB-A3 | utf8mb4、DATETIME（Asia/Shanghai）、密码哈希、JSON 列 | 全局 |
| DB-A4 | 全局唯一 ID（雪花型 BIGINT） | 所有表主键、跨库引用 |
| DB-A5 | param_config 表为业务参数权威源（Nacos 仅基础设施配置） | AC-12 实现路径 |

**待确认**：

| # | 事项 | 影响 |
|---|---|---|
| O-DB-1 | MySQL 精确版本（若非 8.0.x：5.7 无 CHECK 强制，约束降级为触发器/业务层） | CONSTRAINT-05 |
| O-DB-2 | 业务参数权威源：param_config vs Nacos（见 §10） | AC-12、TABLE-15 定位 |
| O-DB-3 | 备份/恢复需求与责任边界 | §9 |

**风险**：

| # | 风险 | 缓解 |
|---|---|---|
| R-DB-1 | 跨库引用无外键，存在悬挂 ID 风险（如 signup.user_id 指向已删用户） | 业务校验 + 软删除不物理删 + 巡检脚本（CONSTRAINT-03） |
| R-DB-2 | remaining_quota 计数与 signup 明细不一致风险 | 事务内原子扣减 + CHECK 双保险（CONSTRAINT-05/06），对账口径以 signup 状态为准 |
| R-DB-3 | spec 原 SQLite（2026-12-21 前）与本设计 MySQL 的历史表述并存 | spec/plan 已同步更新并留变更记录；旧文档段落不再引用 |

---

## 12. 追溯关系矩阵

### 12.1 ENTITY-* → REQ-*

| 实体 | 需求 | | 实体 | 需求 |
|---|---|---|---|---|
| ENTITY-01 | REQ-01 | | ENTITY-09 | REQ-11/12、INV-06/07 |
| ENTITY-02 | REQ-02 | | ENTITY-10 | REQ-07 |
| ENTITY-03 | REQ-02、INV-04 | | ENTITY-11 | REQ-20 |
| ENTITY-04 | REQ-13 | | ENTITY-12 | REQ-22、AC-12 |
| ENTITY-05 | REQ-13、INV-05 | | ENTITY-13 | REQ-22 |
| ENTITY-06 | REQ-04 | | ENTITY-14 | REQ-24~27 |
| ENTITY-07 | REQ-06 | | ENTITY-15 | REQ-18/19、INV-08 |
| ENTITY-08 | REQ-05/08、INV-01~04 | | ENTITY-16 | REQ-14~17/24~27 |

### 12.2 REL-* → REQ-*

| 关系 | 需求 | 关系 | 需求 |
|---|---|---|---|
| REL-01 | REQ-02 | REL-08 | REQ-07 |
| REL-02 | REQ-02、INV-04 | REL-09 | REQ-20 |
| REL-03 | REQ-13 | REL-10 | REQ-27 |
| REL-04 | REQ-04 | REL-11 | REQ-24 |
| REL-05 | REQ-05 | REL-12 | REQ-18 |
| REL-06 | REQ-06 | REL-13 | REQ-14~17/24~27 |
| REL-07 | INV-06 | | |

### 12.3 TABLE-* → REQ-*

| 表 | 需求 | 表 | 需求 |
|---|---|---|---|
| TABLE-01 user_account | REQ-01 | TABLE-10 attendance_record | REQ-11/12、INV-06/07 |
| TABLE-02 volunteer_profile | REQ-02 | TABLE-11 leave_request | REQ-07 |
| TABLE-03 availability_slot | REQ-02、INV-04 | TABLE-12 stat_event | REQ-24 |
| TABLE-04 activity | REQ-13/27 | TABLE-13 ai_suggestion | REQ-18/19、INV-08 |
| TABLE-05 post | REQ-13、INV-05 | TABLE-14 notification | REQ-20/26 |
| TABLE-06 view_event | REQ-27 | TABLE-15 param_config | REQ-22、AC-12 |
| TABLE-07 signup | REQ-04~07 | TABLE-16 operation_log | REQ-22 |
| TABLE-08 waitlist_entry | REQ-06 | TABLE-17 stat_aggregate | REQ-14~17/24~27 |
| TABLE-09 shift | REQ-05/08、INV-01~04 | | |

### 12.4 FIELD / CONSTRAINT / INDEX → 来源

- **逐项来源已内联标注**于 §5 各表"来源"列与 §5.7 索引表"来源"列、§6 约束表"来源"列（取值：REQ-* / INV-* / 归纳 / 假设 DB-A* / 待确认 O-DB-*）。
- 汇总口径：业务字段多为 `REQ-*`；通用列（id/时间戳/软删除）为 `假设 DB-A3/A4 或归纳`；CHECK/UNIQUE/FK 为 `INV-* 或 REQ-* 映射（CONSTRAINT-01~08）`；索引 25 项中 6 项直接对应 REQ/INV，其余为查询路径归纳。

### 12.5 ENTITY / REL → 风险 / 假设 / 待确认项

| 来源 | 关联项 |
|---|---|
| 全部实体主键 | DB-A4（全局唯一 ID） |
| REL-04/06/09/12（跨库） | R-DB-1、CONSTRAINT-03 |
| ENTITY-05 / INV-05 | R-DB-2 |
| ENTITY-12 / AC-12 | DB-A5、O-DB-2 |
| ENTITY-14 / REQ-24~27 | DB-A2 |
| 全局 | DB-A1/A3、O-DB-1、O-DB-3、R-DB-3 |
