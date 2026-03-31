---
date: 2026-03-31
title: 今日代码量统计技能设计文档
author: 用户
status: 待审查
---

# 今日代码量统计技能 - 设计文档

## 概述

**技能名称：** `count-todays-code`

**技能定位：** 一个快速统计当日 Git 提交代码量的工具，带有美观的 ASCII 可视化图表。

## 需求说明

### 核心需求
- 统计今天（自然日 00:00-当前）Git 提交的代码变更
- 支持按作者筛选统计
- 提供可视化图表展示（新增/删除/修改行数）

### 非需求（当前版本）
- 区分 AI 编写 vs 手动编写的代码
- 按任意日期范围统计
- 按分支筛选

## 目录结构

```
~/.claude/skills/
  count-todays-code/
    SKILL.md              # 技能使用说明（YAML frontmatter + 内容）
    count-todays-code.sh  # 核心统计脚本
```

## 组件设计

### SKILL.md 格式

**Frontmatter：**
```yaml
---
name: count-todays-code
description: Use when you want to see how much code was committed today in a git repository, with visual charts and author filtering
---
```

**内容结构：**
- 概述：技能简介
- 使用方式：命令示例
- 输出说明：图表解读
- 参数参考：`--author` 等参数说明

### count-todays-code.sh 脚本

#### 功能说明

1. **时间范围处理**
   - 获取今天 00:00 的时间戳
   - 查询该时间之后的所有 git 提交

2. **Git 数据收集**
   - `git log` 获取提交列表
   - `git show --stat` 获取每个提交的统计
   - `git diff --numstat` 获取精确的增删行数

3. **作者筛选**
   - 支持 `--author "Name"` 参数
   - 支持部分匹配

4. **统计计算**
   - 总提交数
   - 总新增行数
   - 总删除行数
   - 净变更行数
   - 按目录统计文件数

5. **可视化输出**
   - ASCII 进度条（使用 `██████████` 字符）
   - 表格布局
   - Emoji 图标增强可读性

#### 输出格式示例

```
📊 今日代码统计 (2026-03-31)
================================

提交统计:
  总提交数:  5 次
  涉及作者:  2 人

代码变更:
  新增行:   ████████████████░░░░  820 (+)
  删除行:   ██████░░░░░░░░░░░░░░  240 (-)
  净变更:   ████████████░░░░░░░░░  580

文件分布:
  src/:     ████████████████████  12 个文件
  tests/:   ████████░░░░░░░░░░░░   4 个文件
  docs/:    ████░░░░░░░░░░░░░░░░   2 个文件

最近提交:
  14:32  feat: 添加用户认证模块  (+412, -18)
  13:15  fix: 修复登录页样式    (+58, -32)
  11:48  docs: 更新 API 文档     (+8, -0)
```

#### 命令行参数

| 参数 | 说明 | 示例 |
|------|------|------|
| (无) | 统计所有作者 | `./count-todays-code.sh` |
| `--author <name>` | 按作者筛选 | `./count-todays-code.sh --author "张三"` |
| `--help` | 显示帮助 | `./count-todays-code.sh --help` |

## 技术实现要点

### Git 命令参考

```bash
# 获取今天的提交
git log --since="midnight" --pretty=format:"%h %ad %s" --date=format:"%H:%M"

# 获取单个提交的统计
git show --stat <commit>

# 获取精确的增删行数
git diff --numstat <commit>^!

# 按作者筛选
git log --author="张三" --since="midnight"
```

### Shell 脚本技巧

- 使用 `date` 命令计算今天 00:00 的时间
- 使用 `awk` 汇总统计数据
- 使用 `tput cols` 获取终端宽度以自适应图表
- 进度条字符：`█` (U+2588) 和 `░` (U+2591)

## 错误处理

| 场景 | 处理方式 |
|------|----------|
| 非 git 仓库 | 显示错误提示并退出 |
| 今日无提交 | 显示友好提示而非空输出 |
| 作者不匹配 | 显示提示并列出今日提交的作者 |
| git 命令失败 | 捕获错误并显示原因 |

## 成功标准

- [ ] 能在任意 git 仓库中运行
- [ ] 准确统计今日 00:00 之后的提交
- [ ] 支持按作者筛选
- [ ] 输出美观的 ASCII 可视化图表
- [ ] 边界情况有友好提示
