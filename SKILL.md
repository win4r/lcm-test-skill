---
name: lcm-test
version: 1.0.0
description: |
  Lossless-Claw Enhanced 端到端测试技能。两种模式：
  1. CLI 模式：直接通过 OpenClaw CLI 发送消息、埋入细节、填充上下文、执行回忆测试
  2. Prompt 模式：生成 prompt 让其他 AI 通过浏览器操作 OpenClaw Control UI 进行测试
  触发词："测试 lcm"、"lcm 测试"、"测试 lossless-claw"、"lcm recall test"
allowed-tools:
  - Bash
  - Read
  - Write
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
---

# /lcm-test — Lossless-Claw Enhanced 端到端测试

测试 lossless-claw-enhanced 插件的无损上下文管理能力。

## Step 0: 环境检查

```bash
# 检查 OpenClaw 运行状态
openclaw health 2>&1 | head -5

# 检查 LCM 插件是否加载
openclaw plugins list 2>&1 | grep -E 'lcm|lossless'

# 检查数据库
ls -la ~/.openclaw/lcm.db

# 检查增强版源码是否部署
grep "ALWAYS preserve specific concrete" ~/.openclaw/extensions/lossless-claw/src/summarize.ts 2>/dev/null && echo "ENHANCED_VERSION" || echo "UPSTREAM_VERSION"
```

如果插件未加载或未安装，停止并告知用户：
"LCM 插件未检测到。请先安装：`openclaw plugins install --link /path/to/lossless-claw-enhanced`"

如果是上游版本（非增强版），警告用户：
"检测到上游版本的 lossless-claw，未包含 CJK 修复和摘要提示词增强。测试结果可能不理想。"

## Step 1: 选择测试模式

使用 AskUserQuestion 询问：

```
LCM 端到端测试有两种模式：

A) CLI 模式 — 我直接通过 OpenClaw CLI 发送消息进行测试（全自动，约 15-30 分钟）
B) Prompt 模式 — 我生成测试 prompt，你把它交给能操作浏览器的 AI 执行（需要另一个 AI）
C) 仅检查 — 只检查当前 LCM 数据库状态，不发新消息
```

根据选择跳转到对应步骤。

---

## 模式 A: CLI 测试

### Step A1: 记录初始状态

```bash
sqlite3 ~/.openclaw/lcm.db "
SELECT 'conversations' as t, COUNT(*) as n FROM conversations
UNION ALL SELECT 'messages', COUNT(*) FROM messages
UNION ALL SELECT 'summaries', COUNT(*) FROM summaries
UNION ALL SELECT 'context_items', COUNT(*) FROM context_items;
"
```

记录 conversation_id 和当前消息数，后续用于对比。

### Step A2: 埋入细节（5 轮）

使用 `openclaw agent --agent main -m "..." --session-id main` 发送以下消息。
每条发送后等待回复完成（检查 DB 中最新 assistant 消息）。

**关键：每条消息中的具体值是后续回忆测试的考点。**

生成测试数据时遵循以下规则：
- 项目使用一个有辨识度的中文代号（如"银河号"、"北极星"、"凤凰计划"）
- 包含一个 4-5 位数端口号
- 包含一个手机号（格式 1XX-XXXX-XXXX）
- 包含一个 JWT 密钥字符串（20+ 字符，有项目特征）
- 包含一个管理后台域名
- 包含 3-4 个带具体地址的分支机构
- 包含 4-6 种带十六进制色值的状态颜色编码
- 包含具体的定时任务时间（如"凌晨 3:15"）
- 包含一个 VIP 客户的姓名、手机号和消费习惯

每个细节都是后续回忆测试的考点。随机生成新值，不要复用之前的测试数据。

发送方式：
```bash
openclaw agent --agent main -m "消息内容" --session-id main 2>&1 | tail -3
```

发送后验证消息已入库：
```bash
sqlite3 ~/.openclaw/lcm.db "
SELECT message_id, role, token_count, SUBSTR(content, 1, 60)
FROM messages WHERE conversation_id = 1
ORDER BY message_id DESC LIMIT 2;
"
```

### Step A3: 填充上下文（8-12 轮）

发送代码生成请求来快速撑满上下文。每条请求要求 agent 生成 500+ 行的完整代码实现。

示例话题（根据 Step A2 的项目主题调整）：
- 完整的 CRUD API 代码
- 数据库迁移脚本
- 认证中间件完整实现
- WebSocket 实时通知系统
- 定时任务和报表生成
- 库存管理模块
- 测试套件
- CI/CD 配置

每轮发送后检查压缩状态：
```bash
sqlite3 ~/.openclaw/lcm.db "
SELECT COUNT(*) as summaries FROM summaries WHERE conversation_id = 1;
SELECT COUNT(*) as compaction_events FROM messages WHERE conversation_id = 1 AND content LIKE '%compaction%';
"
```

当检测到至少 3 次压缩事件后，可以进入回忆测试。

### Step A4: 验证早期消息已被压缩

```bash
sqlite3 ~/.openclaw/lcm.db "
SELECT m.message_id,
  CASE WHEN sm.message_id IS NOT NULL THEN 'COMPRESSED' ELSE 'RAW' END as status
FROM messages m
LEFT JOIN summary_messages sm ON m.message_id = sm.message_id
WHERE m.message_id BETWEEN <first_detail_msg_id> AND <last_detail_msg_id>
ORDER BY m.message_id;
"
```

所有埋入细节的消息都应该显示 COMPRESSED。如果仍有 RAW，需要继续填充。

### Step A5: 回忆测试

逐个询问 Step A2 中埋入的细节。每问一个后从 DB 读取答案：

```bash
openclaw agent --agent main -m "问题内容" --session-id main 2>&1 > /dev/null
sleep 5
sqlite3 ~/.openclaw/lcm.db "
SELECT SUBSTR(content, 1, 400) FROM messages
WHERE conversation_id = 1 AND role = 'assistant'
ORDER BY message_id DESC LIMIT 1;
"
```

测试问题清单（对应 Step A2 的细节）：
1. 项目代号 + 端口
2. VIP 客户手机号 + 消费习惯
3. JWT 密钥原始字符串 + 管理后台域名
4. 分支机构具体地址
5. 状态颜色十六进制色值 + 阈值
6. 定时任务具体时间

### Step A6: 生成评分卡

```
回忆测试评分卡
==============
| # | 问题 | 预期答案 | 实际答案 | 正确? |
|---|------|---------|---------|------|
| 1 | ...  | ...     | ...     | Y/N  |

正确率: X/N
LCM 工具调用: lcm_grep=X, lcm_describe=X, lcm_expand_query=X
```

同时检查 agent 是否使用了 LCM 工具回溯：
```bash
sqlite3 ~/.openclaw/lcm.db "
SELECT 'lcm_tools' as type, COUNT(*) as n FROM messages
WHERE conversation_id = 1 AND role = 'tool'
AND message_id >= <recall_start_msg_id>
AND (content LIKE '%lcm_grep%' OR content LIKE '%lcm_describe%' OR content LIKE '%lcm_expand%')
UNION ALL
SELECT 'file_reads', COUNT(*) FROM messages
WHERE conversation_id = 1 AND role = 'tool'
AND message_id >= <recall_start_msg_id>
AND (content LIKE '%package %' OR content LIKE '%import %' OR content LIKE '%Successfully wrote%');
"
```

### Step A7: 最终报告

汇总所有数据生成报告：

```bash
sqlite3 ~/.openclaw/lcm.db "
SELECT
  (SELECT COUNT(*) FROM messages WHERE conversation_id = 1) as total_msgs,
  (SELECT SUM(token_count) FROM messages WHERE conversation_id = 1) as total_tokens,
  (SELECT COUNT(*) FROM summaries WHERE conversation_id = 1) as summaries,
  (SELECT COUNT(*) FROM messages WHERE conversation_id = 1 AND content LIKE '%compaction%') as compactions,
  (SELECT COUNT(DISTINCT sm.message_id) FROM summary_messages sm JOIN summaries s ON sm.summary_id = s.summary_id WHERE s.conversation_id = 1) as compressed_msgs;
"
```

报告格式：
```
LCM 端到端测试报告
==================
版本: lossless-claw-enhanced
日期: YYYY-MM-DD
模型: claude-opus-4-6

测试数据:
- 总消息: X 条
- 总 tokens: Xk
- 压缩次数: X
- 摘要数: X
- 已压缩消息: X / X (X%)

回忆测试:
- 正确率: X / X (X%)
- LCM 工具调用: X 次
- 信息来源: 摘要 / LCM 工具 / 代码文件

CJK 修复验证:
- CJK 消息 token 比率: ~X tok/char (预期 > 1.0)
- 旧数据迁移: 已执行 / 未执行

结论: PASS / FAIL
```

---

## 模式 B: Prompt 生成

### Step B1: 生成测试 Prompt

读取模板文件并填入随机测试数据：

```bash
cat ~/Desktop/lcm-demo-prompt.md
```

如果文件不存在，生成新的测试 prompt（参考 Step A2 的细节生成规则），保存到 `~/Desktop/lcm-test-prompt-$(date +%Y%m%d).md`。

Prompt 必须包含：
1. OpenClaw Control UI 的访问地址
2. 埋入细节的 5-8 轮消息（含所有考点）
3. 填充上下文的 15-22 轮代码生成请求
4. 回忆测试的 6-10 个问题（含预期答案）
5. 结果记录模板

### Step B2: 告知用户

告诉用户 prompt 已生成，并说明：
- 将 prompt 交给能操作浏览器的 AI（如 Gemini CLI、Cursor、另一个 Claude Code 实例）
- 测试完成后回来执行 `模式 C` 检查数据库结果

---

## 模式 C: 数据库状态检查

### Step C1: 全面检查

```bash
sqlite3 ~/.openclaw/lcm.db "
-- 基本统计
SELECT 'conversations' as t, COUNT(*) as n FROM conversations
UNION ALL SELECT 'messages', COUNT(*) FROM messages
UNION ALL SELECT 'summaries', COUNT(*) FROM summaries
UNION ALL SELECT 'context_items', COUNT(*) FROM context_items;

-- CJK token 比率
SELECT
  CASE
    WHEN CAST(token_count AS REAL) / MAX(LENGTH(content), 1) > 0.8 THEN 'CJK'
    WHEN CAST(token_count AS REAL) / MAX(LENGTH(content), 1) > 0.4 THEN 'Mixed'
    ELSE 'ASCII'
  END as type,
  COUNT(*) as count,
  ROUND(AVG(CAST(token_count AS REAL) / MAX(LENGTH(content), 1)), 2) as avg_ratio
FROM messages WHERE LENGTH(content) > 10
GROUP BY type ORDER BY avg_ratio DESC;

-- 压缩事件
SELECT message_id, SUBSTR(content, 1, 80) FROM messages
WHERE content LIKE '%compaction%' ORDER BY message_id DESC LIMIT 10;

-- 迁移状态
SELECT flag FROM lcm_migration_flags;

-- 摘要中的具体值保留情况（搜索常见的具体值模式）
SELECT summary_id,
  CASE WHEN content GLOB '*[0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]*' THEN 'Y' ELSE 'N' END as has_phone,
  CASE WHEN content LIKE '%#%F%' OR content LIKE '%#%A%' OR content LIKE '%#%E%' THEN 'Y' ELSE 'N' END as has_color_code,
  CASE WHEN content LIKE '%secret%' OR content LIKE '%key%' THEN 'Y' ELSE 'N' END as has_secret
FROM summaries ORDER BY created_at DESC LIMIT 10;
"
```

### Step C2: 生成状态报告

输出当前 LCM 健康状态，包括：
- 数据库大小
- 消息和摘要数量
- CJK token 比率是否正确（>1.0 为正确）
- 迁移是否已执行
- 摘要是否保留了具体值

---

## 前置条件：确保 session 干净

**测试前必须检查 session 状态。** 如果主 session 积累了大量消息，gateway 启动时会触发
长时间的连锁压缩，锁住 session 文件，导致所有请求失败。

```bash
# 检查主 session 消息数
openclaw sessions 2>&1 | grep 'agent:main:main'

# 如果 tokens 使用率 > 70% 或显示大量消息，需要先重置
# 方法 1：在 Dashboard (http://127.0.0.1:18789) 发送 /new
# 方法 2：等待当前压缩完成
```

**如果看到 session file lock 错误**：
```bash
# 检查锁状态
ls -la ~/.openclaw/agents/main/sessions/*.lock 2>/dev/null

# 检查锁持有者是否还活着
cat ~/.openclaw/agents/main/sessions/*.lock 2>/dev/null

# 如果是 gateway 在压缩，等待完成或重启 gateway + 发 /new
openclaw gateway restart
# 然后在 Dashboard 发 /new
```

## 注意事项

### Session 管理
- **测试前先发 `/new` 重置 session**，避免旧 session 的大量消息干扰测试
- CLI 的 `--session-id` 参数不会创建新的 session key，所有消息都进入 `agent:main:main`
- 使用 `--session-id main` 确保消息进入主会话

### 并发与锁
- CLI 模式下，并发请求会导致 session file lock timeout。**每条消息之间至少间隔 5 秒**
- 不要在后台填充任务运行时同时发回忆测试消息
- 如果 gateway 连接失败，CLI 会回退到 embedded 模式，此时 LCM 不工作

### 验证回忆来源
- 测试完成后检查 agent 是否使用了 LCM 工具（lcm_grep/lcm_expand_query），还是从代码文件或摘要直接回答
- 查询方式：
```bash
sqlite3 ~/.openclaw/lcm.db "
SELECT 'lcm_tools' as source, COUNT(*) as n FROM messages
WHERE role = 'tool' AND message_id >= <recall_start>
AND (content LIKE '%lcm_grep%' OR content LIKE '%lcm_expand%')
UNION ALL
SELECT 'file_reads', COUNT(*) FROM messages
WHERE role = 'tool' AND message_id >= <recall_start>
AND (content LIKE '%package %' OR content LIKE '%import %');
"
```

### 模型兼容性
- 当前默认模型以 `openclaw.json` 中 `agents.list[0].model.primary` 为准
- 切换模型后需要 `/new` 重置 session 才能生效（旧 session 锁定旧模型）
- 验证模型：发送"你是什么模型"检查回复

### 清理
- 测试完成后在 Dashboard 发 `/new` 重置会话
- 测试数据保留在 SQLite 中不影响正常使用
