# CloudBase 原生云端版迁移规范
日期：2026-12-17。状态：设计基线，尚未部署或进行云端测试。
基线：main a3a526ede6ad98cfced286185800d58183eb4849，v1.9.1。
本分支不向 main 合并，不访问生产数据库，不上传真实数据，不购买资源。

## 架构决策
- React/TypeScript/Vite 保留业务页面、收费公式和收据模板；单独云端构建，确保完整静态 assets、SPA 路由及 CDN 缓存。
- CloudBase 上海等中国大陆免费环境，静态托管 + CloudBase Auth + 云函数 + PostgreSQL（新环境默认方向）。旧环境如为传统文档型数据库，先核实可用性，不销毁或切换环境。
- 不强制保留 Docker/Express/MySQL。保留既有本地构建和接口，云端使用独立 API adapter，禁止自动回退到生产 URL。
- PostgreSQL 普通关系表作为财务事实来源，不用 PG Document 存储核心账单。统一身份与权限，通过服务端校验和 RLS 双重隔离。浏览器与小程序不得持有管理员密钥。
- 云函数先按短任务设计，实际版本与配额核验后再选 SDK。V1 免费版官方表为 3s/256MB；V2 平台上限 900s，最低 0.5 核/1GB，按实例时长计量，不支持定时触发；不能将平台上限当作账号免费权限。
- 不创建常驻容器、预置并发、收费短信、额外付费资源。默认域名仅用于开发测试，正式访问另行审批。

## 业务数据模型（拟定）
- communities, buildings, units, owners, owner_bindings；原业主 ID 与房屋关系须可追溯。
- profiles, memberships：CloudBase Auth UID 对应管理员、财务、抄表、维修、业主；小区范围和业务权限由服务器确定。
- fee_rules, fee_rule_versions：阶梯、损耗、线路费、垃圾费、自定义项等，按生效日期版本化。
- meter_readings, bills, bill_items, payments, payment_allocations：保留原始读数、规则版本、收费快照、收款人、抄表人、余额、备注、收据号；金额用 numeric 或整数分；缴费记录不可静默覆盖，冲正保留历史。
- print_profiles, app_settings, audit_logs, login_logs：保留打印设置与业务配置；审计记录不得由客户端任意写入或删除。
- reports, work_orders, work_order_events, attachments, notification_outbox：未来问题上报、派单、通知；附件私有，短期授权下载。
- jobs, job_items, backup_manifests：分批任务、断点续跑、幂等、恢复校验。
- 索引优先 community_id + period，owner_id + period，工单状态 + 更新时间；唯一约束按实际业务核对收据号、账单业务键和幂等键。所有财务写入使用事务。

## API 与安全
新增版本化的服务端业务方法：listOwners、listBills、saveReading、previewFee、issueBill、recordPayment、reversePayment、startBatch、runBatchChunk、getJob、exportPage、validateImport、restoreChunk；微信身份绑定、工单和通知另行实现。
每次操作核验身份、角色、所属小区及资源归属；不信任客户端传来的金额、角色或小区声明。按当前 fee.ts 行为建立黄金样例再抽取共享纯计算模块，服务端复算后写入账单，历史结果不因规则修改而变化。默认弱密码、内存会话、全表替换写入不得迁入云端。为写操作设置幂等键、版本检查、事务、审计与限速。拒绝匿名财务读取、跨小区访问与直接越权写入。打印沿用 Windows 本地助手，验证 HTTPS 浏览器本地网络访问及助手来源限制。

## 复杂任务及成本控制
- 批量出账、批量抄表：先预览，再创建 job；初始每批 20 条，以实测调整；单批目标 1~2 秒、原子提交，唯一业务键防重，失败可续跑。客户端主动触发下一批，关闭页面后可恢复，不假设后台继续运行。
- Excel 报表：数据库按范围聚合并分页；浏览器复用 xlsx 生成文件，较大数据按月/小区导出，避免大响应及云函数内存峰值。防止 CSV/Excel 公式注入。
- 备份：仅测试数据，管理员显式导出数据与 schema 版本、清单、计数、校验值；本地离线加密存档。免费及个人版不提供平台回档，不依赖定时任务。
- 恢复：先在隔离 staging 数据集校验格式、关联、金额及重复项，分批导入并验证，最后通过单一事务切换活动数据集标识（实现后才能使用）；禁止先删正式数据再恢复。
- 资源点共享 3000/月，内部目标 1800，2400 停止非必要测试；用量存在统计延迟，不保证实时硬限额。禁止自动升级或按量付费。避免每五分钟全量轮询，使用分页、按需查询、合并请求与短缓存。日志不记录隐私和密钥。
- V2 实例运行每不足一分钟按一分钟计量，避免细碎调用和长轮询；数据库 CPU、流量、静态存储、日志均纳入实测。

## 部署门槛及测试验收
1. 只读 query 环境 ID、地域、数据库类型、函数版本、套餐和余额；没有免费环境时仅允许 0 元创建，若有付款提示即停止。
2. 确认云环境与生产隔离；构建专用静态输出，建立最小权限身份及数据结构，部署短函数 health + authenticated CRUD，验证 SPA 刷新、SDK 鉴权及限额。
3. 生成虚构的 2 小区、30 业主、180 历史读数、10 工单及模拟账号；不复制生产库、密码散列、备份或真实附件。
4. 依次迁移业主、小区、抄表、收费规则、收据、缴费、欠费、统计、权限、打印、备份恢复；对照原版计算结果和字段完整性。
5. 验收：匿名与跨小区拒绝；重复出账/缴费无重复记录；并发修改无覆盖；故障重试可续跑；备份恢复校验一致；中国大陆实机访问无需 VPN（默认域名提示页允许）；桌面打印测试；记录调用时间、资源点及数据量。未实测不得标记通过。
6. 只有实际测试达到可用性与成本目标，才评估个人版。升级不可降回免费版，不自动购买。小程序先开发测试，不正式发布（免费环境发布后到期规则变化）。

## 官方资料
- https://cloud.tencent.com/document/product/876/127357
- https://docs.cloudbase.net/quick-start/env-overview
- https://docs.cloudbase.net/changelog/updates/document-database-create-option-removed
- https://docs.cloudbase.net/changelog/updates/cloud-function-v2
- https://docs.cloudbase.net/cloud-function/v2/limits
- https://docs.cloudbase.net/service/alias
- https://docs.cloudbase.net/quick-start/pg-in-miniprogram

当前阻塞：本会话未暴露 CloudBase MCP，不能核实实际环境或执行云部署；以上是已提交的设计基线，不代表代码改造完成。
