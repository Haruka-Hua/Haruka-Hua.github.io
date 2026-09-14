+++
date = '2026-09-15T03:36:28+08:00'
draft = false
title = '[Bug] Deepseek Harness 会话分支自动执行父会话的下一次对话'
+++

## 问题描述

9月8日，我拉取了 Deepseek Harness 的远程仓库（`commit c389f96bf3a9b6807cb71ed6bdad5849be0df6d8`）并重新进行了构建。在这一次更新后，我注意到 dsh 在在新建分支的时候会自动发送原分支的下一个提问，且该问题能够稳定复现，严重影响了使用体验。

## 复现

先创建一个测试对话：

![alt text](parent_session.png)

然后在第三轮（test2）末尾进行 fork，得到一个子对话。

![alt text](new_child_session.png)

此时再尝试发送新的对话（test5），发现 dsh 会先发送一次原对话的 test3（消息的 `rpcId` 和父对话相同），然后再发送 test5。

![alt text](bug_child_session.png)

## 日志排查

查看对话的日志，发现在 fork 出来的分支里面是这样的（`SEED`为从父对话中继承的部分，`OWN`为子对话自己的部分：
```
SEED     29 09-11 17:54:43 turn/start           turn 3
## 这里是test2
SEED     30 09-11 17:54:43 agent/inbox/spliced  target=next-turn start=0 removed=1 insert=0
SEED     31 09-11 17:54:43 step/start           
SEED     32 09-11 17:54:43 user/message         id=2543275b rpc=9c947169 'test2'
SEED     33 09-11 17:54:44 assistant/message    
SEED     34 09-11 17:54:44 step/end             
SEED     35 09-11 17:54:44 turn/end             turn 3 {"kind": "completed"} 
## test2 结束
SEED     36 09-11 17:54:47 agent/inbox/spliced  target=next-turn start=0 removed=None insert=1 'test3' 
## 父进程在消息队列里面插入的 test3 也被继承了
OWN      37 09-11 17:57:14 session/end-seed     {"inherited": true}
OWN      38 09-11 17:57:14 session/title        
OWN      39 09-11 17:58:43 agent/inbox/spliced  target=next-turn start=1 removed=None insert=1 'test5'
## 可以看到插入 test5 的时候，消息队列非空，里面有 test3
OWN      40 09-11 17:58:43 turn/start           turn 4
## 位于队首的 test3 先被运行
OWN      41 09-11 17:58:43 agent/inbox/spliced  target=next-turn start=0 removed=1 insert=0
OWN      42 09-11 17:58:43 step/start           
OWN      43 09-11 17:58:43 user/message         id=42e9db8f rpc=38d6d44f 'test3'
OWN      44 09-11 17:58:43 request/header       
OWN      45 09-11 17:58:49 assistant/message    
OWN      46 09-11 17:58:49 step/end             
OWN      47 09-11 17:58:49 turn/end             turn 4 {"kind": "completed"}
OWN      48 09-11 17:58:49 turn/start           turn 5
## 等 test3 运行完之后，test5 才被运行
OWN      49 09-11 17:58:49 agent/inbox/spliced  target=next-turn start=0 removed=1 insert=0
OWN      50 09-11 17:58:49 step/start           
OWN      51 09-11 17:58:49 user/message         id=31ecb176 rpc=c3ed5ec4 'test5'
OWN      52 09-11 17:58:53 assistant/attempt    
OWN      53 09-11 17:58:53 step/end             
OWN      54 09-11 17:58:53 turn/end             turn 5 {"kind": "aborted", "reason": {"kind": "user"}}
```

可以看到，在对话分支的节点存在问题，复制的是 test3 被插入队列后的那个状态，而不是 test2 刚刚运行完的状态。导致发送 test5 的时候 inbox 队列不为空，里面已经有 test3 了，因此会先运行 test3 再运行 test5。

## 根因分析

为了确定 bug 的根源，我阅读了源代码，发现该 bug 的机制是这样的：

用户发送消息时，宿主机先把该消息写入待处理队列，日志记录为一条`agent/inbox/spliced`插入实践，然后才写入`turn/start`开始新一轮，取出队首的动作再记录一条`removedCount`事件，因此插入事件位于上一轮`turn/end`与下一轮`turn/start`之间。fork 时，会从锚点轮次的`turn/start`开始向后扫描，跳过所有非`turn/start`事件并在下一个`turn/start`的地方停止。`slice(0,cut)`会把插入事件复制进子会话的seed，并把对应取出事件留在seed之外。

子会话在确定队列的时候是由`inbox`投影折叠日志得到的，`aaf50dc39a`这次提交之后，投影从 seq 0 覆盖整份日志，继承前缀中那条插入了但是没有取出的消息被当成了待处理消息，占据了`next-turn`的下标0；而旧实现在构造时从`seedLength`之后重放，看不到这条记录。

用户在分支中发送第一条消息时触发`followup`唤醒驱动，新一轮的`claim`删除下标 0，分支首轮执行的消息携带父会话的`id`与`rpcId`，用户自己的消息留在队列中等待下一轮。

该 bug 的触发条件为父会话在锚点轮次之后开启过下一轮，且该轮由排队消息开启，对应版本自`dsh-v0.1.5-alpha.1`起。

## 源码阅读

> Note: 以下的源码分析部分是在 AI 辅助下完成的，已经过人工审核，请放心食用。

### 1. 一条排队消息在日志中的事件顺序

用户发送消息时，宿主侧入口在 `packages/api/session-controller/src/commands.ts`：

```ts
if (request.mode === 'steer') agent.steer(message)   // commands.ts:363
else agent.followup(message)                          // commands.ts:364
```

followup 走到 `agent.send(message, 'next-turn', true)`（`packages/core/agent-loop/src/agent.ts:128`）。send 先修改队列，再唤醒驱动：

```ts
this.inbox.splice(resolvedTarget, Infinity, 0, [message])  // agent.ts:133
if (wakeup) this.wakeDriver(wakingAfterAbort)               // agent.ts:134
```

inbox 的每次修改都写一条日志事件（`packages/core/agent-loop/src/inbox.ts:238`）：

```ts
const event = this.session.append('agent/inbox/spliced', splice)
```

唤醒后的新一轮先写 `turn/start`（`agent.ts:278`），随后 preStep 调用 `this.inbox.claim(target, position.turn)`（`agent.ts:244`）取走队首，取走动作再写一条 `agent/inbox/spliced`，字段为 `removedCount: 1`。

一轮由排队消息开启时，日志顺序固定为（父会话 seq 35 到 40）：

```
35 turn/end           上一轮结束
36 agent/inbox/spliced  inserted: [test3]      放入队列
37 turn/start         新一轮开始
38 agent/inbox/spliced  removedCount: 1        取出队首
39 step/start
40 user/message       test3 进入模型上下文
```

### 2. 分支切点停在下一个 turn/start 上

`commands.ts` 的 fork 先定位边界轮次，再向后推进 cut：

```ts
const anchoredBoundary = atSeq === undefined
  ? undefined
  : source.events.find(event => event.type === 'turn/end' && event.seq >= atSeq)  // commands.ts:229
const boundary = anchoredBoundary
  ?? (atSeq === undefined || atSeq > lastSeq
    ? source.events.findLast(event => event.type === 'turn/end')
    : undefined)

let cut = SessionLogOffset(boundary.seq + 1)                                       // commands.ts:243
while (cut < source.events.length && source.events[cut]?.type !== 'turn/start') {
  cut = SessionLogOffset(cut + 1)
}
```

循环从边界轮次的 `turn/end` 之后开始，跳过所有类型不为 `turn/start` 的事件，停在下一个 `turn/start` 的下标上。随后创建子会话：

```ts
await this.ctx.agents.create({                 // commands.ts:261
  sessionId: childId,
  seed: source.events.slice(0, cut),           // 不含 cut 位置的 turn/start
  inheritedEventCount: cut,
  meta: { parentSession: source.header.id, isSeeded: true, /* … */ },
})
```

对照第 1 节的顺序：插入记录位于 `turn/end` 与 `turn/start` 之间，落在 slice 范围内；取出记录位于 `turn/start` 之后，落在 slice 范围外。子会话日志因此带着一条没有取出记录与之配对的插入记录，随后由 `session/end-seed` 标记继承前缀的结束。

### 3. inbox 投影从 seq 0 折叠

子会话的队列来自 `inbox` 投影（`packages/core/agent-loop/src/inbox.ts`）：

```ts
init: (): InboxState => ({ 'next-turn': [], 'next-step': [] }),    // inbox.ts:30
apply(state: InboxState, event) {
  if (event.type !== 'agent/inbox/spliced') return state           // inbox.ts:32
  const splice = event.data
  // …
  const next = inbox.toSpliced(splice.start, removedCount, ...splice.inserted)
```

投影注册表构建状态时传入整份日志（`packages/session/session-projection/src/index.ts`）：

```ts
init(header: SessionHeader, inheritedEventCount: SessionLogOffset): NoInfer<S>  // index.ts:62

// index.ts:609
let state = def.init(header, inheritedEventCount)
for (const event of events) state = def.apply(state, event)

// index.ts:618 起，cellFor 的调用参数
cell = this.buildCell(registration.def, session.header, session.inheritedEventCount,
  session.snapshotEvents())        // 整份日志，含继承前缀
```

框架把 `inheritedEventCount` 交给 init，由各投影自行决定是否使用。inbox 的 init 未声明该参数，apply 也不检查 `event.seq`，折叠从 seq 0 开始。第 2 节那条未配对的插入记录被折叠成一条待处理消息，位于子会话 `next-turn` 队列的下标 0。

同仓库的 schedule 投影给出了对照写法，它在 apply 中跳过继承前缀（`packages/schedule/schedule/src/projection.ts:74`）：

```ts
if (event.seq < state.inheritedEventCount || event.type !== 'schedule/change') return state
```

### 4. 唤醒后 claim 取下标 0

用户在分支里发送第一条消息，走第 1 节相同的 followup 路径：消息插入队尾并唤醒驱动。新一轮的 preStep 调用 claim（`agent.ts:244`），claim 的实现在 `inbox.ts:111`：

```ts
claim(target: InboxTarget, turn: number): UserMessage[] {
  const claimed = this.mutate('next-step', 0, this.nextStep.length, [], false)
  if (target === 'next-turn') claimed.push(...this.mutate('next-turn', 0, 1, [], false))  // inbox.ts:113
```

`mutate('next-turn', 0, 1, …)` 删除下标 0 的一条。继承来的插入记录先入队，占据下标 0，claim 取走它。随后的 `user/message` 事件携带父会话的 `id` 与 `rpcId`。用户刚发送的消息留在队列中，等待下一轮。

复现日志中子会话的对应片段（seq 37 到 43）：

```
37 session/end-seed  {"inherited": true}
39 agent/inbox/spliced  start: 1, inserted: [test5]   插入前队列长度为 1
40 turn/start          turn 4
41 agent/inbox/spliced  removedCount: 1               取走下标 0
43 user/message        id: 42e9db8f, rpcId: 38d6d44f, 内容 test3
```

`start: 1` 由 `mutate` 计算得出，取插入前的队列长度（`inbox.ts:214` 的 `Math.min(offset, inbox.length)`），它直接证明插入发生时队列里已经有一条消息。

### 5. 行为变化点

引入提交为 `aaf50dc39a`（refactor(agent): back Inbox with a durable projection），经 PR #2672 于 2026-09-07 合入 master，首个包含它的发行版为 `dsh-v0.1.5-alpha.1`。

该提交之前，inbox 在构造时重放自己的事件：

```ts
// aaf50dc39a^  packages/core/agent/src/inbox.ts:32
for (const event of session.events.slice(session.header.seedLength ?? 0)) {
  if (event.type !== 'agent/inbox/spliced') continue
  this.apply(event.data)
}
```

`seedLength` 即继承前缀长度。重放从继承前缀之后开始，seed 内的插入记录不进入队列，分支的队列为空。该提交把读取改为投影查询：

```ts
// packages/core/agent-loop/src/inbox.ts:189（当前版本）
private current(): InboxState {
  const state = this.projections.stateOf(this.session, 'inbox')
  // …
  return state
}
```

投影覆盖整份日志，继承前缀进入折叠范围，第 2 节与第 3 节描述的现象随之出现。

同一提交新增了测试 `projects inherited Inbox events in a forked session`，断言 `ctx.sessions.fork` 创建的子会话的 `nextTurn` 包含父会话的待处理消息。该测试针对核心的 `SessionStore.fork`，说明继承在该路径上属于预期语义。GUI 分支走 `SessionCommandController.fork`，与核心路径共用 inbox 投影；第 2 节的切点使这条路径上出现了未配对的插入记录。

## 修复方式

fork 创建子会话之后，手动清空继承来的待处理输入。

在`packages/api/session-controller/src/commands.ts:261`的`fork()`中，用一个`handle`接受构造结果并清空`inbox`：

```ts
const handle = await this.ctx.agents.create({ /* 现有参数不变 */ })
handle.agent.inbox.clear()
```

我在本地进行了测试，修改源码后问题得到了解决。