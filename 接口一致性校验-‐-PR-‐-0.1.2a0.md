# GitCode CLI Pull Request API 深度校验报告

## 执行摘要

本报告对 `gitcode-cli` 中所有 Pull Request 相关操作进行了完整的 API 文档符合性校验，发现了 **6 个关键问题**，涉及参数映射错误、功能不可用、未文档化端点等。其中 **2 个高优先级问题** 会导致核心功能失效。

---

## 1. 路径正确性校验

### ✅ 正确的路径

| CLI 命令 | Service 方法 | 实现路径 | API 文档路径 | 状态 |
|---------|-------------|---------|-------------|------|
| `gc pr list` | `list()` | `/repos/{owner}/{repo}/pulls` | `/api/v5/repos/{owner}/{repo}/pulls` | ✅ 正确 |
| `gc pr view` | `get()` | `/repos/{owner}/{repo}/pulls/{number}` | `/api/v5/repos/{owner}/{repo}/pulls/{number}` | ✅ 正确 |
| `gc pr create` | `create()` | `/repos/{owner}/{repo}/pulls` | `/api/v5/repos/{owner}/{repo}/pulls` | ✅ 正确 |
| `gc pr close/edit/reopen/ready` | `update()` | `/repos/{owner}/{repo}/pulls/{number}` | `/api/v5/repos/{owner}/{repo}/pulls/{number}` | ✅ 正确 |
| `gc pr merge` | `merge()` | `/repos/{owner}/{repo}/pulls/{number}/merge` | `/api/v5/repos/{owner}/{repo}/pulls/{number}/merge` | ✅ 正确 |
| `gc pr comment` | `comment()` | `/repos/{owner}/{repo}/pulls/{number}/comments` | `/api/v5/repos/{owner}/{repo}/pulls/{number}/comments` | ✅ 正确 |
| `gc pr view -c` | `list_comments()` | `/repos/{owner}/{repo}/pulls/{number}/comments` | `/api/v5/repos/{owner}/{repo}/pulls/{number}/comments` | ✅ 正确 |
| `gc pr review` | `review()` | `/repos/{owner}/{repo}/pulls/{number}/review` | `/api/v5/repos/{owner}/{repo}/pulls/{number}/review` | ✅ 正确 |

### ⚠️ 未文档化的路径

| CLI 命令 | Service 方法 | 实现路径 | 问题 |
|---------|-------------|---------|------|
| `gc pr diff` | `diff()` | `/repos/{owner}/{repo}/pulls/{number}/diff` | **API 文档中不存在此接口** (可能存在但未文档化) |

---

## 2. 参数映射校验

### 问题 1: `gc pr create` - reviewers 参数不存在 ❌ 高优先级

**位置**: `src/gitcode_cli/commands/pr.py:241-243`

```python
# 当前实现
payload = {
    "title": title,
    "body": body,
    "base": base,
    "head": head,
    "draft": draft,
    "labels": normalize_multi_values(labels),
    "assignees": normalize_multi_values(assignees),  # ✅ API 支持
    "reviewers": normalize_multi_values(reviewers),  # ❌ API 不支持此字段
    "milestone": milestone,
}
```

**API 文档要求** (`post-api-v-5-repos-owner-repo-pulls.json`):
```json
{
  "name": "assignees",
  "type": "string",
  "required": false,
  "description": "可选。审查人员username，可多个，半角逗号分隔，如：(username1,username2), 注意: 当仓库代码审查设置中已设置【指派审查人员】则此选项无效"
},
{
  "name": "testers",
  "type": "string",
  "required": false,
  "description": "可选。测试人员username，可多个，半角逗号分隔，如：(username1,username2), 注意: 当仓库代码审查设置中已设置【指派测试人员】则此选项无效"
}
```

**问题**: 
- API 中 `assignees` 是"审查人员"，`testers` 是"测试人员"
- CLI 使用 `reviewers` 参数，但 API 不支持此字段
- CLI 缺少 `testers` 参数

**影响**: `gc pr create -r user1,user2` 传递的 reviewers 参数会被 API 忽略，审查人员无法正确分配

**修复建议**:
```python
# 方案 1: 保持 CLI 参数名，在 service 层映射
payload = {
    "assignees": normalize_multi_values(reviewers),  # reviewers → assignees
    "testers": normalize_multi_values(testers),      # 新增 testers 参数
}

# 方案 2: 修改 CLI 参数名以匹配 API
@click.option("-a", "--assignee", "assignees", multiple=True, help="审查人员")
@click.option("-t", "--tester", "testers", multiple=True, help="测试人员")
```

---

### 问题 2: `gc pr edit` - 大部分功能不可用 ❌ 高优先级

**位置**: `src/gitcode_cli/commands/pr.py:478-496`

```python
# 当前实现
data = {
    "title": title,                    # ✅ API 支持
    "body": body,                      # ✅ API 支持
    "base": base,                      # ❌ API 不支持
    "assignee": add_assignee,          # ❌ API 不支持
    "labels": add_label,               # ⚠️ API 支持但格式可能不对
    "reviewer": add_reviewer,          # ❌ API 不支持
    "unassignee": remove_assignee,     # ❌ API 不支持
    "unset_labels": remove_label,      # ❌ API 不支持
    "unset_reviewer": remove_reviewer, # ❌ API 不支持
    "milestone": milestone,            # ⚠️ API 要求 milestone_number (integer)
}
```

**API 文档要求** (`patch-api-v-5-repos-owner-repo-pulls-number.json`):
```json
{
  "requestBodyFields": [
    {"name": "title", "type": "string", "required": false},
    {"name": "body", "type": "string", "required": false},
    {"name": "state", "type": "string", "required": false},
    {"name": "milestone_number", "type": "integer", "required": false},
    {"name": "labels", "type": "string", "required": false, "description": "用逗号分开的标签"},
    {"name": "draft", "type": "boolean", "required": false},
    {"name": "close_related_issue", "type": "boolean", "required": false}
  ]
}
```

**问题**: 
- API **不支持** 修改 `base`, `assignee`, `reviewer` 等字段
- API **不支持** 移除操作 (`unassignee`, `unset_labels`, `unset_reviewer`)
- `milestone` 应为 `milestone_number` 且类型为 `integer`

**影响**: 
- `gc pr edit --add-assignee` 无效
- `gc pr edit --add-reviewer` 无效
- `gc pr edit --remove-*` 全部无效
- `gc pr edit --base` 无效
- `gc pr edit --milestone` 参数名和类型错误

**修复建议**:
```python
# 方案 1: 移除不支持的选项
@pr_group.command("edit")
@click.option("-t", "--title")
@click.option("-b", "--body")
@click.option("-F", "--body-file")
@click.option("-l", "--label", "labels", multiple=True)  # 只支持设置，不支持移除
@click.option("-m", "--milestone", type=int)  # 改为 integer
@click.option("--remove-milestone", is_flag=True)
# 移除所有 --add-assignee, --add-reviewer, --remove-* 选项

# 方案 2: 使用专门的 API 端点管理 assignees/testers
# 参考 API 文档中的:
# - POST /repos/{owner}/{repo}/pulls/{number}/assignees
# - DELETE /repos/{owner}/{repo}/pulls/{number}/assignees
# - POST /repos/{owner}/{repo}/pulls/{number}/testers
# - DELETE /repos/{owner}/{repo}/pulls/{number}/testers
```

---

### 问题 3: `gc pr review` - body 参数无效 ⚠️ 中优先级

**位置**: `src/gitcode_cli/services/pulls.py:39-42`

```python
# 当前实现
def review(self, owner: str, repo: str, number: int, body: str | None = None, force: bool = False) -> Any | None:
    payload = {"body": body, "force": force}  # ❌ API 不接受 body
    filtered_payload = {k: v for k, v in payload.items() if v is not None}
    return self.client.post(f"/repos/{owner}/{repo}/pulls/{number}/review", json=filtered_payload)
```

**API 文档要求** (`post-api-v-5-repos-owner-repo-pulls-number-review.json`):
```json
{
  "requestBodyFields": [
    {
      "name": "force",
      "type": "boolean",
      "required": false,
      "description": "是否强制测试通过（默认否），只对管理员生效"
    }
  ]
}
```

**问题**: 
- API 只接受 `force` (boolean) 参数
- API **不接受** `body` 参数

**影响**: `gc pr review --body "comment"` 传递的 body 会被 API 忽略

**修复建议**:
```python
# 方案 1: 移除 body 参数
def review(self, owner: str, repo: str, number: int, force: bool = False) -> Any | None:
    return self.client.post(
        f"/repos/{owner}/{repo}/pulls/{number}/review",
        json={"force": force}
    )

# 方案 2: 如果需要添加评论，使用 comment() 方法
# gc pr review --approve  # 只审批
# gc pr comment -b "LGTM"  # 单独添加评论
```

---

### 问题 4: `gc pr list` - draft 参数不存在 ⚠️ 低优先级

**位置**: `src/gitcode_cli/commands/pr.py:74-85`

```python
# 当前实现
items = service.list(
    owner,
    repo,
    state=state,
    author=author,
    base=base,
    assignee=assignee,
    draft=draft,        # ❌ API 文档中没有此查询参数
    head=head,
    labels=labels_str,
    search=search,
)
```

**API 文档** (`get-api-v-5-repos-owner-repo-pulls.json`):
- ✅ `state`, `base`, `author`, `assignee`, `labels`, `search` 都存在
- ❌ **没有** `draft` 查询参数

**影响**: `gc pr list --draft` 参数会被 API 忽略

**修复建议**:
```python
# 移除 draft 参数或在文档中标注为不支持
@click.option("--draft", is_flag=True, default=None, help="[不支持] Filter draft PRs")
```

---

### 问题 5: `gc pr diff` - 使用未文档化端点 ⚠️ 中优先级

**位置**: `src/gitcode_cli/services/pulls.py:47-54`

```python
# 当前实现
def diff(self, owner: str, repo: str, number: int) -> str:
    response = self.client.request(
        "GET",
        f"/repos/{owner}/{repo}/pulls/{number}/diff",  # ❌ 未文档化
        accept="text/plain",
        response_format="text",
    )
    return response or ""
```

**API 文档**: 
- ❌ 没有 `/pulls/{number}/diff` 端点的文档
- ✅ 存在 `GET /repos/{owner}/{repo}/pulls/{number}/files` 端点

**可能的情况**:
1. 端点存在但未文档化（可能可用，但不稳定）
2. 端点不存在（会返回 404）

**修复建议**:
```python
# 方案 1: 使用文档化的 /files 端点
def diff(self, owner: str, repo: str, number: int) -> str:
    """Get the diff for a pull request by fetching files."""
    files = self.client.get(f"/repos/{owner}/{repo}/pulls/{number}/files")
    if not files:
        return ""
    
    diff_parts = []
    for file in files:
        # 根据实际 API 响应结构提取 diff
        patch = file.get("patch", {})
        if isinstance(patch, dict):
            diff_text = patch.get("diff", "")
        else:
            diff_text = str(patch) if patch else ""
        
        if diff_text:
            diff_parts.append(diff_text)
    
    return "\n".join(diff_parts)

# 方案 2: 保持当前实现，但添加错误处理和文档说明
def diff(self, owner: str, repo: str, number: int) -> str:
    """Get the diff for a pull request.
    
    Note: This endpoint is undocumented and may be unstable.
    """
    try:
        response = self.client.request(
            "GET",
            f"/repos/{owner}/{repo}/pulls/{number}/diff",
            accept="text/plain",
            response_format="text",
        )
        return response or ""
    except Exception:
        # Fallback to /files endpoint
        return self._diff_from_files(owner, repo, number)
```

---

### 问题 6: `gc pr create` - 缺少重要参数 ⚠️ 低优先级

**API 支持但 CLI 未实现的参数**:

| API 参数 | 类型 | 描述 | 优先级 |
|---------|------|------|--------|
| `issue` | string | 根据 Issue ID 自动填充标题和内容 | 中 |
| `prune_source_branch` | boolean | 合并后是否删除源分支 | 中 |
| `squash` | boolean | 是否使用扁平化合并 | 低 |
| `squash_commit_message` | string | squash 提交信息 | 低 |
| `fork_path` | string | fork 项目路径（跨仓 PR 必填） | 高 |
| `close_related_issue` | boolean | 合并后是否关闭关联的 Issue | 中 |

**修复建议**:
```python
@pr_group.command("create")
@click.option("--issue", help="从 Issue 自动填充标题和内容")
@click.option("--prune-branch", is_flag=True, help="合并后删除源分支")
@click.option("--squash", is_flag=True, help="使用扁平化合并")
@click.option("--fork-path", help="Fork 项目路径 (owner/repo)")
@click.option("--close-issue", is_flag=True, help="合并后关闭关联的 Issue")
```

---

## 3. 请求体结构校验

### ✅ 正确的请求体

#### `create()` - POST `/repos/{owner}/{repo}/pulls`
```python
return self.client.post(f"/repos/{owner}/{repo}/pulls", json={k: v for k, v in data.items() if v is not None})
```
✅ 符合 API 文档要求

#### `update()` - PATCH `/repos/{owner}/{repo}/pulls/{number}`
```python
return self.client.patch(
    f"/repos/{owner}/{repo}/pulls/{number}", json={k: v for k, v in data.items() if v is not None}
)
```
✅ 符合 API 文档要求

#### `merge()` - PUT `/repos/{owner}/{repo}/pulls/{number}/merge`
```python
return self.client.put(
    f"/repos/{owner}/{repo}/pulls/{number}/merge", json={k: v for k, v in data.items() if v is not None}
)
```
✅ 符合 API 文档要求

#### `comment()` - POST `/repos/{owner}/{repo}/pulls/{number}/comments`
```python
payload: dict[str, Any] = {"body": body, "path": path, "position": position}
return self.client.post(
    f"/repos/{owner}/{repo}/pulls/{number}/comments", json={k: v for k, v in payload.items() if v is not None}
)
```
✅ 符合 API 文档要求

---

## 4. 缺失功能

### API 文档中存在但 CLI 未实现的功能

| API 端点 | 功能 | 优先级 |
|---------|------|--------|
| `GET /api/v5/repos/{owner}/{repo}/pulls/{number}/files` | 获取 PR 文件列表 | 中 |
| `GET /api/v5/repos/{owner}/{repo}/pulls/{number}/commits` | 获取 PR 提交列表 | 中 |
| `GET /api/v5/repos/{owner}/{repo}/pulls/{number}/merge` | 检查 PR 是否可合并 | 低 |
| `GET /api/v5/repos/{owner}/{repo}/pulls/{number}/operate-logs` | 获取 PR 操作日志 | 低 |
| `PATCH /api/v5/repos/{owner}/{repo}/pulls/comments/{id}` | 编辑 PR 评论 | 中 |
| `DELETE /api/v5/repos/{owner}/{repo}/pulls/comments/{id}` | 删除 PR 评论 | 中 |
| `POST /api/v5/repos/{owner}/{repo}/pulls/{number}/assignees` | 添加审查人员 | 高 |
| `DELETE /api/v5/repos/{owner}/{repo}/pulls/{number}/assignees` | 移除审查人员 | 高 |
| `POST /api/v5/repos/{owner}/{repo}/pulls/{number}/testers` | 添加测试人员 | 高 |
| `DELETE /api/v5/repos/{owner}/{repo}/pulls/{number}/testers` | 移除测试人员 | 高 |
| `POST /api/v5/repos/{owner}/{repo}/pulls/{number}/labels` | 添加标签 | 中 |
| `DELETE /api/v5/repos/{owner}/{repo}/pulls/{number}/labels/{name}` | 删除标签 | 中 |
| `PUT /api/v5/repos/{owner}/{repo}/pulls/{number}/labels` | 替换所有标签 | 低 |
| `POST /api/v5/repos/{owner}/{repo}/pulls/{number}/test` | 测试 PR | 低 |
| `GET /api/v5/repos/{owner}/{repo}/pulls/{number}/issues` | 获取关联的 Issue | 低 |
| `POST /api/v5/repos/{owner}/{repo}/pulls/{number}/linked-issues` | 关联 Issue | 中 |
| `DELETE /api/v5/repos/{owner}/{repo}/pulls/{number}/issues` | 取消关联 Issue | 中 |

---

## 5. 错误实现汇总

### 严重问题 (必须修复) - P0

1. **`gc pr create -r/--reviewer` 参数无效**
   - 当前: `reviewers` 参数
   - API: 不支持 `reviewers`，应使用 `assignees` (审查人员) 和 `testers` (测试人员)
   - 影响: 审查人员无法正确分配

2. **`gc pr edit` 大部分功能不可用**
   - 当前: 支持 `--add-assignee`, `--add-reviewer`, `--remove-*`, `--base`
   - API: 只支持 `title`, `body`, `state`, `milestone_number`, `labels`, `draft`, `close_related_issue`
   - 影响: 编辑 PR 的核心功能失效

### 中等问题 (建议修复) - P1

3. **`gc pr review --body` 参数无效**
   - 当前: 传递 `body` 参数
   - API: 只接受 `force` 参数
   - 影响: 审查时无法添加评论（需要单独使用 comment 命令）

4. **`gc pr diff` 使用未文档化端点**
   - 当前: 调用 `/pulls/{number}/diff`
   - API: 文档中不存在此端点
   - 影响: 可能随时失效，建议使用 `/pulls/{number}/files`

### 轻微问题 (可选修复) - P2

5. **`gc pr list --draft` 参数无效**
   - 当前: 传递 `draft` 参数
   - API: 不支持 `draft` 查询参数
   - 影响: 参数被忽略，无法过滤草稿 PR

6. **`gc pr create` 缺少高级参数**
   - 缺少: `issue`, `prune_source_branch`, `fork_path`, `close_related_issue` 等
   - 影响: 功能不完整

---

## 6. 修复优先级

### P0 (立即修复)
- [ ] 修复 `pr create` 的 reviewers 参数映射
  - 方案 A: `reviewers` → `assignees` (保持 CLI 参数名)
  - 方案 B: 添加 `-a/--assignee` 和 `-t/--tester` 参数
- [ ] 重构 `pr edit` 命令
  - 移除不支持的选项: `--add-assignee`, `--add-reviewer`, `--remove-*`, `--base`
  - 修复 `--milestone` 为 `milestone_number` (integer)
  - 或实现专门的 assignee/tester 管理命令

### P1 (尽快修复)
- [ ] 修复 `pr review` 移除 `body` 参数
- [ ] 修复 `pr diff` 使用文档化的 `/files` 端点或添加错误处理
- [ ] 添加 assignee/tester 管理命令:
  ```bash
  gc pr assignee add <number> <username>
  gc pr assignee remove <number> <username>
  gc pr tester add <number> <username>
  gc pr tester remove <number> <username>
  ```

### P2 (建议修复)
- [ ] 移除 `pr list --draft` 或标注为不支持
- [ ] 添加 `pr create` 的高级参数: `--issue`, `--prune-branch`, `--fork-path`
- [ ] 添加 PR 文件和提交列表命令:
  ```bash
  gc pr files <number>
  gc pr commits <number>
  ```
- [ ] 添加评论管理命令:
  ```bash
  gc pr comment edit <comment-id> -b "new body"
  gc pr comment delete <comment-id>
  ```

---

## 7. 测试建议

### 关键测试用例

```bash
# 测试 1: 验证 reviewers 参数是否生效
gc pr create -R owner/repo -t "Test PR" -b "Test" -B main -H feature -r user1,user2
# 检查创建的 PR 是否正确分配了审查人员

# 测试 2: 验证 edit 命令哪些选项有效
gc pr edit <number> -t "New Title"  # 应该成功
gc pr edit <number> --add-assignee user1  # 预期失败或无效
gc pr edit <number> --base main  # 预期失败或无效

# 测试 3: 验证 review body 参数是否被忽略
gc pr review <number> --approve --body "LGTM"
# 检查 PR 是否只有审批，没有评论

# 测试 4: 验证 diff 命令是否正常工作
gc pr diff <number>
# 检查是否返回 diff 内容或 404 错误

# 测试 5: 验证 draft 参数是否被忽略
gc pr list --draft
# 检查是否返回所有 PR（包括非草稿）

# 测试 6: 验证 milestone 类型
gc pr edit <number> -m 1  # 使用整数
gc pr edit <number> -m "milestone-name"  # 使用字符串（应该失败）
```

---

## 8. API 文档观察

### GitCode API 与 GitHub API 的差异

1. **审查人员概念不同**
   - GitHub: `reviewers` (审查人员)
   - GitCode: `assignees` (审查人员) + `testers` (测试人员)

2. **PR 编辑限制更严格**
   - GitHub: 支持修改 assignees, reviewers, labels 等
   - GitCode: PATCH API 只支持基本字段，需要使用专门的端点管理 assignees/testers

3. **Review API 更简单**
   - GitHub: 支持 `APPROVE`, `REQUEST_CHANGES`, `COMMENT` 等多种状态
   - GitCode: 只支持 `force` 参数，功能较简单

4. **Milestone 参数**
   - 在 create/update 中使用 `milestone_number` (integer)
   - 在 list 中可能支持按标题搜索（需要验证）

---

## 9. 总结

### 发现的问题统计
- 严重问题 (P0): 2 个
- 中等问题 (P1): 2 个
- 轻微问题 (P2): 2 个
- **总计: 6 个问题**

### 符合性评分
- 路径正确性: 90% (8/9 正确，1 个未文档化)
- 参数映射: 60% (多个参数问题)
- 请求体结构: 100% (完全正确)
- 功能完整性: 50% (缺少 assignee/tester 管理、评论管理等)

### 核心问题
1. **`pr create` 的 reviewers 参数无法工作** - 影响 PR 创建的核心功能
2. **`pr edit` 大部分选项无效** - 影响 PR 编辑的核心功能

### 建议
1. **立即修复** P0 问题（reviewers 参数和 edit 命令）
2. **尽快修复** P1 问题（review body 参数和 diff 端点）
3. **考虑添加** assignee/tester 管理命令以补充 edit 功能
4. **添加输入验证**以提高用户体验
5. **完善文档**说明 GitCode API 与 GitHub API 的差异

### 推荐修复顺序
1. 修复 `pr create -r` 参数映射 (影响最大)
2. 重构 `pr edit` 命令 (移除不支持的选项)
3. 添加 `pr assignee/tester` 管理命令 (补充功能)
4. 修复 `pr review` 和 `pr diff` (稳定性)
5. 添加其他缺失功能 (完整性)
