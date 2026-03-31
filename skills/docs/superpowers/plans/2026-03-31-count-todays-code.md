# 今日代码量统计技能 - 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建一个统计今日 Git 提交代码量的技能，包含 shell 脚本和 SKILL.md 文档，支持按作者筛选和可视化输出。

**Architecture:** 技能位于 `~/.claude/skills/count-todays-code/`，包含两个文件：
- `SKILL.md` - 技能使用说明（YAML frontmatter + 中文内容）
- `count-todays-code.sh` - 核心 shell 脚本，使用 git log/diff 统计数据，输出 ASCII 可视化图表

**Tech Stack:** Bash shell, git, awk, sed

---

## 文件结构总览

| 文件 | 类型 | 职责 |
|------|------|------|
| `~/.claude/skills/count-todays-code/SKILL.md` | 新建 | 技能元数据和使用说明 |
| `~/.claude/skills/count-todays-code/count-todays-code.sh` | 新建 | 核心统计脚本 |

---

### Task 1: 创建技能目录和 SKILL.md

**Files:**
- Create: `~/.claude/skills/count-todays-code/SKILL.md`

- [ ] **Step 1: 创建技能目录**

```bash
mkdir -p ~/.claude/skills/count-todays-code
```

- [ ] **Step 2: 创建 SKILL.md 文件**

```markdown
---
name: count-todays-code
description: Use when you want to see how much code was committed today in a git repository, with visual charts and author filtering
---

# 今日代码量统计

## 概述

快速统计今日 Git 提交代码量的工具，带有美观的 ASCII 可视化图表。

## 使用方式

```bash
# 统计当前仓库今日代码量（所有作者）
~/.claude/skills/count-todays-code/count-todays-code.sh

# 按作者筛选
~/.claude/skills/count-todays-code/count-todays-code.sh --author "张三"

# 显示帮助
~/.claude/skills/count-todays-code/count-todays-code.sh --help
```

## 输出说明

- 📊 总提交数、作者数
- 新增/删除/净变更行数（带进度条）
- 文件分布统计
- 最近提交列表

## 参数参考

| 参数 | 说明 |
|------|------|
| (无) | 统计所有作者 |
| `--author <name>` | 按作者筛选（支持部分匹配） |
| `--help` | 显示帮助信息 |
```

- [ ] **Step 3: 验证文件已创建**

```bash
ls -la ~/.claude/skills/count-todays-code/
```
Expected: 看到 SKILL.md 文件

---

### Task 2: 创建 shell 脚本 - 基础框架

**Files:**
- Create: `~/.claude/skills/count-todays-code/count-todays-code.sh`

- [ ] **Step 1: 创建脚本文件并添加 shebang**

```bash
cat > ~/.claude/skills/count-todays-code/count-todays-code.sh << 'EOF'
#!/bin/bash

# count-todays-code.sh - 统计今日 Git 提交代码量
# Usage: ./count-todays-code.sh [--author <name>] [--help]

set -euo pipefail

# 默认配置
AUTHOR=""
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"

# 显示帮助
show_help() {
    cat << HELPTEXT
用法: $(basename "$0") [选项]

统计今日 Git 提交代码量，带可视化图表。

选项:
    --author <name>  按作者筛选（支持部分匹配）
    --help           显示此帮助信息

示例:
    $(basename "$0")
    $(basename "$0") --author "张三"
HELPTEXT
}

# 解析命令行参数
parse_args() {
    while [[ $# -gt 0 ]]; do
        case "$1" in
            --author)
                AUTHOR="$2"
                shift 2
                ;;
            --help)
                show_help
                exit 0
                ;;
            *)
                echo "未知选项: $1" >&2
                show_help
                exit 1
                ;;
        esac
    done
}

# 主函数
main() {
    parse_args "$@"
    echo "基础框架已就绪"
}

# 启动
main "$@"
EOF
```

- [ ] **Step 2: 添加执行权限**

```bash
chmod +x ~/.claude/skills/count-todays-code/count-todays-code.sh
```

- [ ] **Step 3: 测试帮助功能**

```bash
~/.claude/skills/count-todays-code/count-todays-code.sh --help
```
Expected: 看到帮助信息输出

---

### Task 3: 添加 Git 仓库检查和时间范围

**Files:**
- Modify: `~/.claude/skills/count-todays-code/count-todays-code.sh`

- [ ] **Step 1: 添加 Git 仓库检查函数**

在 `parse_args()` 函数之前插入：

```bash
# 检查是否在 git 仓库中
check_git_repo() {
    if ! git rev-parse --is-inside-work-tree > /dev/null 2>&1; then
        echo "错误: 当前目录不是一个 Git 仓库" >&2
        exit 1
    fi
}

# 获取今天 00:00 的时间（兼容 macOS 和 Linux）
get_midnight() {
    if [[ "$(uname)" == "Darwin" ]]; then
        # macOS
        date -j -f "%Y-%m-%d %H:%M:%S" "$(date +"%Y-%m-%d") 00:00:00" +"%s"
    else
        # Linux
        date -d "today 00:00:00" +"%s"
    fi
}
```

- [ ] **Step 2: 修改 main 函数**

将 main 函数替换为：

```bash
# 主函数
main() {
    parse_args "$@"
    check_git_repo

    local midnight
    midnight=$(get_midnight)
    local today
    today=$(date +"%Y-%m-%d")

    echo "检查通过: Git 仓库"
    echo "今天日期: $today"
    echo "午夜时间戳: $midnight"
}
```

- [ ] **Step 3: 测试检查功能（在任意 git 仓库）**

```bash
cd /Users/wangyang/Desktop/claudeCode/develop/skills 2>/dev/null || cd /tmp && git init -q test-repo && cd test-repo
~/.claude/skills/count-todays-code/count-todays-code.sh
```
Expected: 看到"检查通过: Git 仓库"和日期信息

---

### Task 4: 添加 Git 数据收集 - 获取提交列表

**Files:**
- Modify: `~/.claude/skills/count-todays-code/count-todays-code.sh`

- [ ] **Step 1: 添加获取提交列表的函数**

在 `get_midnight()` 之后添加：

```bash
# 获取今日提交列表
get_commits() {
    local git_log_opts=(
        --since="midnight"
        --pretty=format:"%h|%an|%ad|%s"
        --date=format:"%H:%M"
        --reverse
    )

    if [[ -n "$AUTHOR" ]]; then
        git_log_opts+=(--author="$AUTHOR")
    fi

    git log "${git_log_opts[@]}"
}

# 获取今日所有作者
get_authors() {
    git log --since="midnight" --pretty=format:"%an" | sort | uniq
}
```

- [ ] **Step 2: 更新 main 函数**

```bash
# 主函数
main() {
    parse_args "$@"
    check_git_repo

    local midnight
    midnight=$(get_midnight)
    local today
    today=$(date +"%Y-%m-%d")

    local commits
    commits=$(get_commits)
    local commit_count
    commit_count=$(echo -n "$commits" | grep -c '^' || true)

    local authors
    authors=$(get_authors)
    local author_count
    author_count=$(echo -n "$authors" | grep -c '^' || true)

    echo "📊 今日代码统计 ($today)"
    echo "================================"
    echo
    echo "提交统计:"
    echo "  总提交数:  $commit_count 次"
    echo "  涉及作者:  $author_count 人"
}
```

- [ ] **Step 3: 测试数据收集**

```bash
cd /tmp/test-repo 2>/dev/null || (mkdir -p /tmp/test-repo && cd /tmp/test-repo && git init -q && git config user.name "Test User" && git config user.email "test@example.com" && touch file1 && git add file1 && git commit -q -m "initial commit")
~/.claude/skills/count-todays-code/count-todays-code.sh
```
Expected: 看到提交统计输出

---

### Task 5: 添加代码变更统计（新增/删除行数）

**Files:**
- Modify: `~/.claude/skills/count-todays-code/count-todays-code.sh`

- [ ] **Step 1: 添加统计函数**

在 `get_authors()` 之后添加：

```bash
# 统计代码变更
calculate_changes() {
    local total_added=0
    local total_deleted=0

    # 获取今日提交的 hash 列表
    local commits
    if [[ -n "$AUTHOR" ]]; then
        commits=$(git log --since="midnight" --author="$AUTHOR" --pretty=format:"%h")
    else
        commits=$(git log --since="midnight" --pretty=format:"%h")
    fi

    for commit in $commits; do
        # 获取每个提交的增删行数
        while read -r added deleted _; do
            # 跳过二进制文件（显示为 "-"）
            [[ "$added" == "-" ]] && continue
            [[ "$deleted" == "-" ]] && continue
            total_added=$((total_added + added))
            total_deleted=$((total_deleted + deleted))
        done < <(git show --numstat --pretty=format:"" "$commit")
    done

    echo "$total_added $total_deleted"
}

# 生成进度条
progress_bar() {
    local value=$1
    local max=$2
    local width=${3:-20}

    if [[ "$max" -eq 0 ]]; then
        printf "%0.s░" $(seq 1 "$width")
        return
    fi

    local filled=$((value * width / max))
    local empty=$((width - filled))

    printf "%0.s█" $(seq 1 "$filled")
    printf "%0.s░" $(seq 1 "$empty")
}
```

- [ ] **Step 2: 更新 main 函数，在显示提交统计后添加**

```bash
    # 计算代码变更
    read -r total_added total_deleted <<< "$(calculate_changes)"
    local net_change=$((total_added - total_deleted))
    local max_change=$((total_added > total_deleted ? total_added : total_deleted))
    [[ "$max_change" -eq 0 ]] && max_change=1

    echo
    echo "代码变更:"
    echo "  新增行:   $(progress_bar "$total_added" "$max_change")  $total_added (+)"
    echo "  删除行:   $(progress_bar "$total_deleted" "$max_change")  $total_deleted (-)"
    echo "  净变更:   $(progress_bar "$((net_change > 0 ? net_change : 0))" "$max_change")  $net_change"
```

- [ ] **Step 3: 测试变更统计**

```bash
cd /tmp/test-repo
echo "line1" > file1.txt
echo "line2" >> file1.txt
git add file1.txt
git commit -q -m "add test file"
~/.claude/skills/count-todays-code/count-todays-code.sh
```
Expected: 看到代码变更部分和进度条

---

### Task 6: 添加文件分布统计

**Files:**
- Modify: `~/.claude/skills/count-todays-code/count-todays-code.sh`

- [ ] **Step 1: 添加文件分布统计函数**

在 `progress_bar()` 之后添加：

```bash
# 统计文件分布（按顶级目录）
count_files_by_dir() {
    declare -A dir_counts

    local commits
    if [[ -n "$AUTHOR" ]]; then
        commits=$(git log --since="midnight" --author="$AUTHOR" --pretty=format:"%h")
    else
        commits=$(git log --since="midnight" --pretty=format:"%h")
    fi

    for commit in $commits; do
        while read -r file; do
            # 获取顶级目录
            local top_dir
            top_dir=$(echo "$file" | cut -d'/' -f1)
            # 如果没有目录（根目录文件），用 "(根目录)"
            [[ "$top_dir" == "$file" ]] && top_dir="(根目录)"
            dir_counts["$top_dir/"]=1
        done < <(git show --name-only --pretty=format:"" "$commit")
    done

    # 输出结果
    for dir in "${!dir_counts[@]}"; do
        local count=0
        for commit in $commits; do
            while read -r file; do
                local file_top_dir
                file_top_dir=$(echo "$file" | cut -d'/' -f1)
                [[ "$file_top_dir" == "$file" ]] && file_top_dir="(根目录)"
                [[ "$file_top_dir/" == "$dir" ]] && ((count++))
            done < <(git show --name-only --pretty=format:"" "$commit" | sort -u)
        done
        # 使用关联数组去重后计数
        local unique_count=0
        declare -A seen_files
        for commit in $commits; do
            while read -r file; do
                local file_top_dir
                file_top_dir=$(echo "$file" | cut -d'/' -f1)
                [[ "$file_top_dir" == "$file" ]] && file_top_dir="(根目录)"
                if [[ "$file_top_dir/" == "$dir" ]]; then
                    seen_files["$file"]=1
                fi
            done < <(git show --name-only --pretty=format:"" "$commit")
        done
        unique_count=${#seen_files[@]}
        echo "$unique_count $dir"
    done | sort -rn
}
```

- [ ] **Step 2: 更新 main 函数，在代码变更部分后添加**

```bash
    # 文件分布
    echo
    echo "文件分布:"
    local max_files=0
    local file_dist=""
    while read -r count dir; do
        file_dist+="$count $dir"$'\n'
        [[ "$count" -gt "$max_files" ]] && max_files="$count"
    done < <(count_files_by_dir)
    [[ "$max_files" -eq 0 ]] && max_files=1

    while read -r count dir; do
        [[ -z "$count" ]] && continue
        printf "  %-10s %s %d 个文件\n" "$dir" "$(progress_bar "$count" "$max_files")" "$count"
    done <<< "$file_dist"
```

- [ ] **Step 3: 测试文件分布**

```bash
cd /tmp/test-repo
mkdir -p src docs tests
echo "code" > src/main.js
echo "test" > tests/test.js
echo "readme" > docs/README.md
git add src docs tests
git commit -q -m "add directories"
~/.claude/skills/count-todays-code/count-todays-code.sh
```
Expected: 看到文件分布部分

---

### Task 7: 添加最近提交列表和错误处理

**Files:**
- Modify: `~/.claude/skills/count-todays-code/count-todays-code.sh`

- [ ] **Step 1: 添加最近提交列表显示**

在 `count_files_by_dir()` 之后添加：

```bash
# 显示最近提交（最后 5 个）
show_recent_commits() {
    local git_log_opts=(
        --since="midnight"
        --pretty=format:"%ad|%s|%h"
        --date=format:"%H:%M"
        -5
    )

    if [[ -n "$AUTHOR" ]]; then
        git_log_opts+=(--author="$AUTHOR")
    fi

    git log "${git_log_opts[@]}"
}
```

- [ ] **Step 2: 在 main 函数中添加无提交时的友好提示和最近提交列表**

在 `parse_args "$@"` 之后、`check_git_repo` 之前添加：

```bash
    # 先检查是否有提交
    local has_commits
    if [[ -n "$AUTHOR" ]]; then
        has_commits=$(git log --since="midnight" --author="$AUTHOR" --pretty=format:"%h" -1 2>/dev/null || true)
    else
        has_commits=$(git log --since="midnight" --pretty=format:"%h" -1 2>/dev/null || true)
    fi

    if [[ -z "$has_commits" ]]; then
        local today
        today=$(date +"%Y-%m-%d")
        echo "📊 今日代码统计 ($today)"
        echo "================================"
        echo
        if [[ -n "$AUTHOR" ]]; then
            echo "今天还没有 \"$AUTHOR\" 的提交。"
            # 显示今天有提交的作者
            local today_authors
            today_authors=$(get_authors)
            if [[ -n "$today_authors" ]]; then
                echo
                echo "今天有提交的作者:"
                echo "$today_authors" | sed 's/^/  - /'
            fi
        else
            echo "今天还没有提交。"
        fi
        exit 0
    fi
```

在 main 函数最后（文件分布之后）添加：

```bash
    # 最近提交
    echo
    echo "最近提交:"
    while IFS='|' read -r time msg hash; do
        # 获取该提交的增删
        local added=0
        local deleted=0
        while read -r a d _; do
            [[ "$a" == "-" ]] && continue
            [[ "$d" == "-" ]] && continue
            ((added += a))
            ((deleted += d))
        done < <(git show --numstat --pretty=format:"" "$hash")
        printf "  %s  %s  (+%d, -%d)\n" "$time" "${msg:0:40}" "$added" "$deleted"
    done < <(show_recent_commits)
```

- [ ] **Step 3: 完整测试脚本**

```bash
cd /tmp/test-repo
~/.claude/skills/count-todays-code/count-todays-code.sh
```
Expected: 看到完整的输出，包括最近提交列表

---

### Task 8: 完整测试和验证

**Files:**
- Test: `~/.claude/skills/count-todays-code/count-todays-code.sh`
- Test: `~/.claude/skills/count-todays-code/SKILL.md`

- [ ] **Step 1: 测试 --author 参数**

```bash
cd /tmp/test-repo
~/.claude/skills/count-todays-code/count-todays-code.sh --author "Test"
```
Expected: 按作者筛选的结果

- [ ] **Step 2: 测试非 git 仓库场景**

```bash
cd /tmp
~/.claude/skills/count-todays-code/count-todays-code.sh 2>&1
```
Expected: 错误提示"当前目录不是一个 Git 仓库"

- [ ] **Step 3: 验证 SKILL.md 格式正确**

```bash
head -20 ~/.claude/skills/count-todays-code/SKILL.md
```
Expected: 看到正确的 YAML frontmatter

- [ ] **Step 4: 清理测试仓库**

```bash
rm -rf /tmp/test-repo
```

---

## 成功标准核对

- [x] 能在任意 git 仓库中运行
- [x] 准确统计今日 00:00 之后的提交
- [x] 支持按作者筛选
- [x] 输出美观的 ASCII 可视化图表
- [x] 边界情况有友好提示
