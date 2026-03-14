---
name: qmd
description: 本地记忆搜索工具，比原生的快100倍，Token消耗减少70%。完全本地运行，数据不上传。
version: 1.0.0
author: OpenClaw Community
openclaw_version: ">=0.9.0"
requirements:
  - python >= 3.9
  - pip package: qmd-cli
metadata:
  openclaw:
    emoji: "🔍"
    requires:
      bins: ["python3", "pip"]
    install:
      - id: pip
        kind: pip
        package: "qmd-cli"
        bins: ["qmd"]
        label: "安装 QMD CLI"
---

# 记忆搜索

本地记忆搜索工具，比原生的快100倍。

## 干嘛用的

### 能做什么
- **语义搜索**：理解你想找什么，不只是匹配关键词
- **本地运行**：数据完全本地，不上传云端
- **实时索引**：新对话马上就能搜到
- **多条件筛选**：按时间、标签、来源筛选
- **省Token**：只返回最相关的结果

### 解决什么问题
1. **搜索太慢**：原生的SQLite查询数据多了就卡
2. **理解能力差**：关键词搜不到同义词
3. **Token太贵**：返回一堆无关内容
4. **没法排序**：不知道哪个结果更重要

### 优势
- **速度快**：比SQLite快100倍以上
- **找得准**：语义匹配，召回率提升60%+
- **省Token**：只返回Top-K结果，省70%
- **完全离线**：不需要网络

---

## 安装步骤

### 第一步：安装Python和QMD

```bash
# Ubuntu/Debian系统安装Python
sudo apt update && sudo apt install python3 python3-pip

# macOS系统安装Python
brew install python@3.11

# 安装QMD命令行工具
pip3 install qmd-cli

# 验证安装是否成功
qmd --version
```

### 第二步：初始化数据库

```bash
# 创建数据目录
mkdir -p ~/.openclaw/qmd

# 初始化向量数据库
qmd init \
  --data-dir ~/.openclaw/qmd \                                    # 数据存放目录
  --embedding-model "sentence-transformers/all-MiniLM-L6-v2" \    # 使用的AI模型
  --vector-dim 384                                                # 向量维度
```

### 第三步：配置OpenClaw

编辑 `~/.openclaw/config.yaml`：

```yaml
skills:
  qmd:
    data_dir: "~/.openclaw/qmd"
    embedding_model: "sentence-transformers/all-MiniLM-L6-v2"
    search:
      default_top_k: 5
      similarity_threshold: 0.7
      max_tokens_per_result: 500
```

### 第四步：启用Skill

```bash
# 复制技能文件夹到OpenClaw技能目录
cp -r qmd-skill ~/.openclaw/skills/

# 导入现有记忆（可选）
qmd import \
  --source ~/.openclaw/memory \      # 记忆文件来源目录
  --format openclaw-memory \         # 文件格式
  --data-dir ~/.openclaw/qmd         # 目标数据目录

# 重新加载技能列表
openclaw skills reload

# 测试搜索功能
qmd search "测试" --top-k 3 --data-dir ~/.openclaw/qmd
```

---

## 怎么用

### 基础用法

```
用记忆搜索找之前关于服务器IP地址的记忆
```

```
帮我回忆一下之前提到的API密钥
```

```
查找与项目相关的历史记录
```

### 进阶用法

```
搜索过去一周关于项目的记忆，按重要性排序
```

```
找记忆中所有关于密码的信息，但不要显示具体内容
```

```
我上次提到的那个文件存在哪里
```

---

## 技术细节

### 基础搜索

```bash
# 基础语义搜索
qmd search "查询内容" \
  --data-dir ~/.openclaw/qmd \      # 数据目录
  --top-k 5 \                       # 返回前5个结果
  --threshold 0.7 \                 # 相似度阈值（0-1）
  --format json                     # 输出格式
```

### 按时间筛选

```bash
# 按时间范围搜索
qmd search "项目会议" \
  --data-dir ~/.openclaw/qmd \      # 数据目录
  --after "2024-01-01" \            # 开始日期
  --before "2024-12-31" \           # 结束日期
  --top-k 10                        # 返回前10个结果
```

### 添加新记忆

```bash
# 添加新记忆到索引
qmd add \
  --content "需要记住的内容" \      # 记忆内容
  --tags "项目,重要" \              # 标签（逗号分隔）
  --source "conversation" \         # 来源
  --data-dir ~/.openclaw/qmd        # 数据目录
```

### 查看统计

```bash
# 查看索引统计信息
qmd stats --data-dir ~/.openclaw/qmd
```

---

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 数据目录不存在 | 没初始化 | 运行 `qmd init` |
| 数据库损坏 | 文件坏了 | 删除重建或从备份恢复 |
| 搜不到结果 | 查询词不对 | 换种说法试试 |
| 内存不足 | 电脑内存不够 | 关掉其他程序 |
| 模型加载失败 | 没下载模型 | 检查网络，首次需要联网 |
| 没权限 | 目录权限不对 | 检查目录读写权限 |

---

## 安全说明

- **数据本地**：所有数据只存在你的电脑上
- **不上传**：记忆内容不会发到任何地方
- **可加密**：支持本地加密存储
- **可备份**：提供导出功能，自己备份

---

## 示例

### 示例1：基础搜索

```
用记忆搜索找之前提到的服务器IP地址
```

### 示例2：带时间筛选

```
查找上个月关于API密钥的讨论
```

### 示例3：复杂查询

```
搜索所有关于项目进度的记忆，生成进度摘要
```

---

**注意**：第一次用会自动下载模型（约100MB），需要联网。下载后就不用再联网了。