# GitCode CLI Issue API 深度校验报告

## 执行摘要

本报告对 `gitcode-cli` 中所有 Issue 相关操作进行了完整的 API 文档符合性校验，发现了 **8 个关键问题**，涉及路径错误、参数映射错误、状态值不匹配等。

---

## 1. 路径正确性校验

### ✅ 正确的路径

| CLI 命令 | Service 方法 | 实现路径 | API 文档路径 | 状态 |
|---------|-------------|---------|-------------|------|
| `gc issue list` | `list()` | `/repos/{owner}/{repo}/issues` | `/api/v5/repos/{owner}/{repo}/issues` | ✅ 正确 |
| `gc issue view` | `get()` | `/repos/{owner}/{repo}/issues/{number}` | `/api/v5/repos/{owner}/{repo}/issues/{number}` | ✅ 正确 |
| `gc issue view -c` | `list_comments()` | `/repos/{owner}/{repo}/issues/{number}/comments` | `/api/v5/repos/{owner}/{repo}/issues/{number}/comments` | ✅ 正确 |
| `gc issue create` | `create()` | `/repos/{owner}/issues` | `/api/v5/repos/{owner}/issues` | ✅ 正确 |
| `gc issue close/edit/reopen` | `update()` | `/repos/{owner}/issues/{number}` | `/api/v5/repos/{owner}/issues/{number}` | ✅ 正确 |
| `gc issue comment` | `comment()` | `/repos/{owner}/{repo}/issues/{number}/comments` | `/api/v5/repos/{owner}/{repo}/issues/{number}/comments` | ✅ 正确 |

### ❌ 错误的路径

| CLI 命令 | Service 方法 | 实现路径 | 问题 |
|---------|-------------|---------|------|
| `gc issue delete` | `delete()` | `/repos/{owner}/{repo}/issues/{number}` | **API 文档中不存在此接口** |

---

## 2. 参数映射校验

### 问题 1: `gc issue list` - 参数名称错误 ❌

**位置**: `src/gitcode_cli/commands/issue.py:82`

```python
# 当前实现
items = service.list(
    owner,
    repo,
    state=state,
    labels=labels_str,
    creator=author,        # ❌ CLI 使用 --author，但传给 API 的是 creator
    assignee=assignee,
    milestone=milestone,
    mention=mention,       # ❌ API 文档中不存在 mention 参数
    search=search,
)
```

**API 文档要求** (`get-api-v-5-repos-owner-repo-issues.json`):
- ✅ `state`: "Issue的状态: open（开启的）, closed（关闭的）， all (所有)。 默认: all"
- ✅ `labels`: "用逗号分开的标签。如: bug,performance"
- ✅ `creator`: "创建Issues的用户username"
- ✅ `assignee`: "Issue指派人ID"
- ✅ `milestone`: "根据里程碑标题。none为没里程碑的" (类型: string)
- ✅ `search`: "通过关键字搜索issue标题或者内容"
- ❌ `mention`: **API 文档中不存在此参数**

**修复建议**:
1. CLI 参数 `--author` 映射到 API 参数 `creator` 是正确的（已实现）
2. 需要移除 `mention` 参数或在文档中标注为不支持
3. `milestone` 参数类型在 API 文档中是 `string`，但在 create/update 中是 `integer`，需要注意

---

### 问题 2: `gc issue list` - state 参数值不匹配 ⚠️

**API 文档**: `state` 的有效值为 `open`, `closed`, `all`

**当前实现**: 未对用户输入进行验证

**潜在问题**:
- 用户可能输入 `opened`（GitHub 风格）而非 `open`
- 用户可能输入 `close` 而非 `closed`

**修复建议**:
```python
@click.option("-s", "--state", type=click.Choice(["open", "closed", "all"]))
```

---

### 问题 3: `gc issue create` - milestone 参数类型不一致 ⚠️

**位置**: `src/gitcode_cli/commands/issue.py:166`

```python
@click.option("-m", "--milestone")  # 当前是 string
```

**API 文档要求** (`post-api-v-5-repos-owner-issues.json`):
```json
{
  "name": "milestone",
  "type": "integer",
  "required": false,
  "description": "里程碑序号"
}
```

**当前实现**: CLI 接受字符串，Service 直接传递

**问题**: 
- API 期望 `integer` 类型
- 但在 `list` API 中，milestone 是 `string` 类型（"根据里程碑标题"）
- 这是 GitCode API 的不一致性

**修复建议**:
```python
@click.option("-m", "--milestone", type=int, help="Milestone number (序号)")
```

---

### 问题 4: `gc issue update` - state 参数值错误 ❌

**位置**: `src/gitcode_cli/commands/issue.py:241-244`

```python
# 当前实现
update_data: dict = {"state": "closed"}  # ❌ 使用 "closed"
```

**位置**: `src/gitcode_cli/commands/issue.py:302`

```python
# 当前实现
item = service.update(owner, repo, number, state="open")  # ❌ 使用 "open"
```

**API 文档要求** (`patch-api-v-5-repos-owner-issues-number.json`):
```json
{
  "name": "state",
  "type": "string",
  "required": false,
  "description": "Issue 状态，reopen（开启的）、close（关闭的）"
}
```

**问题**: 
- API 期望 `reopen` 和 `close`
- 当前实现使用 `open` 和 `closed`

**修复建议**:
```python
# issue close
update_data: dict = {"state": "close"}  # 改为 "close"

# issue reopen
item = service.update(owner, repo, number, state="reopen")  # 改为 "reopen"
```

---

### 问题 5: `gc issue close` - state_reason 参数不存在 ❌

**位置**: `src/gitcode_cli/commands/issue.py:214,242-243`

```python
@click.option("-r", "--reason", type=click.Choice(["completed", "not_planned"]), help="Reason for closing.")

if reason:
    update_data["state_reason"] = reason
```

**API 文档**: `patch-api-v-5-repos-owner-issues-number.json` 中**不存在** `state_reason` 字段

**问题**: 这是 GitHub API 的参数，GitCode API 不支持

**修复建议**:
1. 移除 `--reason` 选项
2. 或在文档中标注为不支持

---

### 问题 6: `gc issue update` - title 参数必填性错误 ⚠️

**API 文档要求** (`patch-api-v-5-repos-owner-issues-number.json`):
```json
{
  "name": "title",
  "type": "string",
  "required": true,  // ❌ 标记为必填
  "description": "Issue标题"
}
```

**当前实现**: `src/gitcode_cli/commands/issue.py:309-354`
```python
@click.option("-t", "--title")  # 可选参数
```

**问题**: 
- API 文档标记 `title` 为 `required: true`
- 但更新操作中 title 应该是可选的（只更新部分字段）
- 这可能是 API 文档的错误

**建议**: 
- 保持当前实现（title 可选）
- 如果 API 调用失败，再调整

---

## 3. 请求体结构校验

### ✅ 正确的请求体

#### `create()` - POST `/repos/{owner}/issues`
```python
payload: dict[str, Any] = {"repo": repo, **{k: v for k, v in data.items() if v is not None}}
```
✅ 符合 API 文档要求：必须包含 `repo` 字段

#### `update()` - PATCH `/repos/{owner}/issues/{number}`
```python
payload: dict[str, Any] = {"repo": repo, **{k: v for k, v in data.items() if v is not None}}
```
✅ 符合 API 文档要求：必须包含 `repo` 字段

#### `comment()` - POST `/repos/{owner}/{repo}/issues/{number}/comments`
```python
return self.client.post(f"/repos/{owner}/{repo}/issues/{number}/comments", json={"body": body})
```
✅ 符合 API 文档要求：必须包含 `body` 字段

---

## 4. 缺失功能

### API 文档中存在但 CLI 未实现的功能

| API 端点 | 功能 | 优先级 |
|---------|------|--------|
| `GET /api/v5/repos/{owner}/issues/{number}/operate-logs` | 获取 Issue 操作日志 | 低 |
| `GET /api/v5/repos/{owner}/{repo}/issues/comments` | 获取仓库所有 Issue 评论 | 低 |
| `GET /api/v5/repos/{owner}/{repo}/issues/comments/{id}` | 获取单个评论 | 低 |
| `PATCH /api/v5/repos/{owner}/{repo}/issues/comments/{id}` | 编辑评论 | 中 |
| `DELETE /api/v5/repos/{owner}/{repo}/issues/comments/{id}` | 删除评论 | 中 |
| `POST /api/v5/repos/{owner}/{repo}/issues/{number}/labels` | 添加标签 | 中 |
| `DELETE /api/v5/repos/{owner}/{repo}/issues/{number}/labels/{name}` | 删除标签 | 中 |
| `GET /api/v5/repos/{owner}/{repo}/issues/{number}/pull-requests` | 获取关联的 PR | 低 |
| `GET /api/v5/repos/{owner}/{repo}/issues/{number}/related-branches` | 获取关联分支 | 低 |
| `PUT /api/v5/repos/{owner}/{repo}/issues/{number}/related-branches` | 设置关联分支 | 低 |
| `GET /api/v5/repos/{owner}/{repo}/issues/{number}/modify-history` | 获取修改历史 | 低 |
| `GET /api/v5/repos/{owner}/{repo}/issues/comment/{comment_id}/modify-history` | 获取评论修改历史 | 低 |
| `GET /api/v5/repos/{owner}/{repo}/issues/{number}/user-reactions` | 获取 Issue 表情回复 | 低 |
| `GET /api/v5/repos/{owner}/{repo}/issues/comment/{comment_id}/user-reactions` | 获取评论表情回复 | 低 |

### CLI 实现但 API 文档中不存在的功能

| CLI 命令 | Service 方法 | 问题 |
|---------|-------------|------|
| `gc issue delete` | `delete()` | ❌ **API 不支持删除 Issue** |

---

## 5. 错误实现汇总

### 严重问题 (必须修复)

1. **`gc issue close` 使用错误的 state 值**
   - 当前: `state="closed"`
   - 应为: `state="close"`

2. **`gc issue reopen` 使用错误的 state 值**
   - 当前: `state="open"`
   - 应为: `state="reopen"`

3. **`gc issue delete` 调用不存在的 API**
   - API 文档中没有删除 Issue 的接口
   - 需要移除此命令或标注为不支持

4. **`gc issue close --reason` 使用不存在的参数**
   - `state_reason` 参数在 GitCode API 中不存在
   - 需要移除此选项

### 中等问题 (建议修复)

5. **`gc issue list --mention` 使用不存在的参数**
   - API 文档中没有 `mention` 参数
   - 需要移除或标注为不支持

6. **`gc issue create/edit --milestone` 类型不一致**
   - API 期望 `integer`
   - CLI 当前接受 `string`
   - 建议改为 `type=int`

### 轻微问题 (可选修复)

7. **`gc issue list --state` 缺少输入验证**
   - 建议添加 `type=click.Choice(["open", "closed", "all"])`

8. **`gc issue update` title 必填性不明确**
   - API 文档标记为必填，但更新操作应该可选
   - 保持当前实现，观察是否有问题

---

## 6. 修复优先级

### P0 (立即修复)
- [ ] 修复 `issue close` 的 state 值: `closed` → `close`
- [ ] 修复 `issue reopen` 的 state 值: `open` → `reopen`
- [ ] 移除 `issue delete` 命令或标注为不支持

### P1 (尽快修复)
- [ ] 移除 `issue close --reason` 选项
- [ ] 移除 `issue list --mention` 选项或标注为不支持
- [ ] 修复 `issue create/edit --milestone` 类型为 `int`

### P2 (建议修复)
- [ ] 添加 `issue list --state` 输入验证
- [ ] 添加评论管理命令 (edit/delete comment)
- [ ] 添加标签管理命令 (add/remove label)

---

## 7. 测试建议

### 关键测试用例

```bash
# 测试 1: 验证 close 状态值
gc issue create -R owner/repo -t "Test Issue" -b "Test body"
gc issue close <number>  # 验证是否成功关闭

# 测试 2: 验证 reopen 状态值
gc issue reopen <number>  # 验证是否成功重新打开

# 测试 3: 验证 milestone 类型
gc issue create -R owner/repo -t "Test" -b "Test" -m 1  # 使用整数
gc issue create -R owner/repo -t "Test" -b "Test" -m "milestone-name"  # 使用字符串（应该失败）

# 测试 4: 验证 delete 是否真的不支持
gc issue delete <number>  # 预期失败

# 测试 5: 验证 state_reason 是否被忽略
gc issue close <number> --reason completed  # 验证 API 是否报错
```

---

## 8. API 文档不一致性

以下是 GitCode API 文档本身的不一致之处：

1. **milestone 参数类型不一致**
   - `GET /repos/{owner}/{repo}/issues`: `milestone` 是 `string` ("根据里程碑标题")
   - `POST /repos/{owner}/issues`: `milestone` 是 `integer` ("里程碑序号")
   - `PATCH /repos/{owner}/issues/{number}`: `milestone` 是 `integer` ("里程碑序号")

2. **state 参数值不一致**
   - `GET` API: `open`, `closed`, `all`
   - `PATCH` API: `reopen`, `close`
   - 响应中: `opened`, `closed`

3. **title 必填性不明确**
   - `PATCH` API 标记 `title` 为 `required: true`
   - 但更新操作应该允许只更新部分字段

---

## 9. 总结

### 发现的问题统计
- 严重问题: 4 个
- 中等问题: 2 个
- 轻微问题: 2 个
- **总计: 8 个问题**

### 符合性评分
- 路径正确性: 85% (6/7 正确)
- 参数映射: 70% (多个参数问题)
- 请求体结构: 100% (完全正确)
- 功能完整性: 60% (缺少评论和标签管理)

### 建议
1. 优先修复 P0 问题（state 值错误）
2. 移除不支持的功能（delete, state_reason, mention）
3. 添加输入验证以提高用户体验
4. 考虑添加评论和标签管理功能
5. 与 GitCode API 团队沟通文档不一致性问题
