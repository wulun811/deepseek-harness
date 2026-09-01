# Agent Note: SessionPersistence 单会话删除

Status: implemented

[English](2026-08-21-session-persistence-single-session-deletion.md) | 中文

## 问题

持久化 seam 只有追加，没有删除原语：剪枝已存储会话属于带外后端维护，派生数据（projection 缓存、workspace registry 行）也不会在某个已存储 id 失效时收到通知。在运行中的服务器之下移除文件会留下过期的内存索引条目，它们在下一次事件时被重写回磁盘，使手工清理过的会话复活。

## 决策

[`SessionPersistence`](../../../../packages/session/session-persistence/README.zh.md) 新增 `abstract delete(id): Promise<void>`。[`PersistenceCoordinator.delete`](../../../../packages/session/session-persistence/src/coordinator.ts) 先等待任何待处理 retirement，再在 per-id 写链上执行 `deleteCore`，因此删除与进行中的 append、修复、以及 `dispose` 返回后仍在冲刷缓冲批次的退役排水串行。`deleteCore`：

- 在串行操作内部复查活动所有权，当 id 绑定到活动 `Session`（`ctx.sessions`）或被预留的 preparation（`committing`/`reserved` 阶段）时拒绝，因为 `onCreated` 通过同一条链声明所有权，并已先于删除执行；
- 读取 `readStoredRevision`，对完全未知的 id 以 `SessionPersistenceNotFoundError` 拒绝；
- 取消已创建但从未追加的 intent（存在 state、无存储产物）并 resolve；
- 仅在产物存在时才调用后端钩子；
- 清理协调器状态并失效任何 preparation，然后发出 `session-persistence/deleted`，且先清理后 emit，使监听者看到 id 已不可用。

删除后该 id 对后续所有操作按未知处理，`create` 可复用它。已准备但未发布的视图不阻止删除；删除后发布该视图会在复用的 id 上新建会话。

`PersistenceBackend` 新增 `deleteStored(id): Promise<void>`。已不存在的产物按 no-op 处理（幂等续删）：协调器在此钩子运行前已验证存在性和 create intent，因此这里的缺失意味着外部并发删除。后端不 emit 任何事件；协调器是唯一的 emit 点。JSONL 后端 unlink 产物文件，并在 POSIX 上对父目录执行 fsync（Windows 跳过，因为 unlink 是 write-through）。会话和项目目录保留；list 与 find 路径会跳过无产物的目录，因此删除不会与并发遍历竞争。

两个第一方派生消费者订阅 `session-persistence/deleted` 而非被持久化层反向触达。[`SessionProjectionCache`](../../../../packages/session/session-projection-cache/README.zh.md) 在域的写链上以 fail-soft 方式删除该会话的 checkpoint 行，并排在同一生命周期的 detach checkpoint 之后。[`WorkspaceRegistry`](../../../../packages/workspace/workspace/README.zh.md) 在 registry 操作链上把该 id 从 header 与 session-path 索引中移除、从持久化 archive 集合中删除，并从每个 workspace 行中 detach；`readSessionHeader` 的列表回填经同一条链执行，因此来自 unlink 之前快照的回填永远无法把 eviction 重新灌满。

## 考虑的备选方案

- **`Promise<boolean>` 返回值**——返回值会诱使调用方按是否找到物理产物来分支。协调器已区分未知 id 拒绝与幂等 no-op，因此 void 加 reject 保持契约精确。
- **后端负责 emit**——从 `deleteStored` 发出事件会把每个后端耦合到协调器事件词汇，并在 no-op 续删时触发。协调器拥有 `session-persistence/deleted`；后端钩子文档声明后端不 emit。
- **拒绝所有已准备视图（含 `ready`）**——从未 release 的过期 `inspect` 或 `prepare` 会无限期占住 id，把删除变成软锁。只有活动和被预留的持有者才威胁持久性或进行中的发布，因此拒绝范围限于它们。
- **由协调器直接删除派生状态**——伸手进 projection 缓存或 workspace registry 会颠倒分层（持久化是这些服务消费的基座）。一个事件、两个订阅者，让拥有更多派生数据的第三方沿同一 seam 可删除，且不扩宽服务调用面。

## 后果

- 调用方可永久移除一个已存储会话并取消未使用的 create intent，派生数据响应 `session-persistence/deleted`。
- 被删除会话在同一进程内从列表、projection 缓存读取、workspace 成员和 archive 集合中消失，重启后不再重建任何痕迹。
- 附件图片存放在 `~/.dsh/attachments/v1` 下的内容寻址对象池，按内容哈希跨会话共享，因此并非会话私有，任何删除路径都不触碰它们；未引用对象的 GC 属于独立的保留策略变更。
- 仅在 id 处于活动状态或其 preparation 被预留时拒绝删除；调用方需先取消活动会话再删除。
- 原语仅限单会话：没有按 `parentSessionId` 的递归子树删除、没有自动保留策略、也没有运行中检查联动（README 已知限制）。
- `list()` 仍无分页且无过滤。

## 测试

后端契约覆盖物化删除（load 拒绝，list 与 snapshot 排除它）、intent 取消加 id 复用、未知 id 拒绝与删除后按未知处理、以及重复删除拒绝。协调器契约覆盖拒绝活动会话且会话保持不变、在排水中的 dispose 之后删除已持久化会话并 emit 事件且释放 id 供新活动会话使用、在途 append 后的串行化、以及拒绝被预留的 preparation。JSONL 测试覆盖产物 unlink，以及同一 root 上的第二次挂载对该 id 按 list、load、重新 create 均不可见。projection 缓存测试覆盖 deleted 事件触发的行删除、删除后的冷列表读取路径、以及未记录 id 的 no-op。workspace 测试覆盖成员、持久化行与 archive 集合的 eviction、eviction 之后重新 attach 与重新 archive 被拒、以及从未记账的 id 零写入。
