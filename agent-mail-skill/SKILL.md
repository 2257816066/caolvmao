---
name: agent-mail
description: 让AI能安全地发邮件，不用担心被封号。支持发邮件、收邮件、自动总结、批量转发。
version: 1.0.0
author: OpenClaw Community
openclaw_version: ">=0.9.0"
requirements:
  - nodejs >= 18
  - npm package: agent-mail-cli
  - Agent Mail API密钥
metadata:
  openclaw:
    emoji: "📧"
    requires:
      bins: ["node", "npm"]
    install:
      - id: npm
        kind: npm
        package: "agent-mail-cli"
        bins: ["agent-mail"]
        label: "安装 Agent Mail CLI"
---

# 邮件助手

让AI能安全地收发邮件，不用担心被封号。

## 干嘛用的

### 能做什么
- **发邮件**：AI帮你写邮件并发送
- **收邮件**：查看收件箱，搜索历史邮件
- **自动总结**：长邮件自动生成摘要
- **批量转发**：筛选特定邮件批量处理
- **防封号**：内置限流，不会被判定为异常

### 解决什么问题
1. **封号风险**：直接用系统邮件容易被封
2. **找不到邮件**：没法快速搜索历史邮件
3. **Token太贵**：长邮件直接传太耗Token
4. **没法批量处理**：一封一封处理太慢

---

## 安装步骤

### 第一步：安装工具

```bash
# 安装邮件助手命令行工具
npm install -g agent-mail-cli

# 验证安装是否成功
agent-mail --version
```

### 第二步：获取API密钥

1. 打开 https://agentmail.dev
2. 注册账号
3. 进入「API Keys」页面
4. 点击「Create New Key」
5. 复制密钥（格式：`am_live_xxxxxxxx`）

### 第三步：配置OpenClaw

编辑 `~/.openclaw/config.yaml`：

```yaml
skills:
  agent-mail:
    api_key: "你的Agent Mail API密钥"
    default_sender: "你的发件邮箱"
    rate_limit:
      max_per_hour: 50    # 每小时最多50封
      max_per_day: 200    # 每天最多200封
    safety:
      enable_prompt_injection_check: true
      block_suspicious_attachments: true
```

### 第四步：启用Skill

```bash
# 复制技能文件夹到OpenClaw技能目录
cp -r agent-mail-skill ~/.openclaw/skills/

# 重新加载技能列表
openclaw skills reload

# 验证技能是否安装成功
openclaw skills list | grep agent-mail
```

---

## 怎么用

### 基础用法

```
用邮件助手给 xxx@xx.com 发封邮件，主题是测试，内容是...
```

```
帮我看看今天的收件箱
```

```
搜索发件人是 xxx 的邮件
```

### 进阶用法

```
筛选今天的重要邮件，生成摘要发到我备用邮箱
```

```
把过去一周来自 github.com 的邮件批量归档
```

```
找出未读邮件里包含"会议"的，生成待办清单
```

---

## 技术细节

### 发送邮件

```bash
# 发送邮件
agent-mail send \
  --to "recipient@example.com" \      # 收件人邮箱
  --subject "邮件主题" \               # 邮件主题
  --body "邮件正文" \                  # 邮件正文内容
  --from "你的发件邮箱" \              # 发件人邮箱
  --api-key "你的API密钥"              # API密钥
```

### 搜索邮件

```bash
# 搜索邮件
agent-mail search \
  --query "from:github.com is:unread" \  # 搜索条件：来自github.com且未读
  --limit 20 \                           # 最多返回20封
  --api-key "你的API密钥"                # API密钥
```

### 获取详情

```bash
# 获取邮件详情
agent-mail get \
  --id "msg_xxxxxxxx" \       # 邮件ID
  --summary true \            # 生成摘要
  --api-key "你的API密钥"     # API密钥
```

### 转发邮件

```bash
# 转发邮件
agent-mail forward \
  --id "msg_xxxxxxxx" \          # 要转发的邮件ID
  --to "backup@example.com" \    # 转发到哪个邮箱
  --api-key "你的API密钥"        # API密钥
```

---

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| API密钥无效 | 密钥错了或过期 | 重新获取密钥 |
| 连不上服务器 | 网络问题 | 检查网络，稍后重试 |
| 发送太频繁 | 超过限流 | 等一会儿再发 |
| 邮箱格式不对 | 打错了 | 检查邮箱地址 |
| 内容被拦截 | 检测到可疑指令 | 修改邮件内容 |
| 没权限 | API密钥权限不够 | 检查密钥权限设置 |

---

## 安全说明

- **限流保护**：默认每小时50封，每天200封
- **防注入**：自动拦截包含系统指令的内容
- **加密传输**：所有数据用TLS 1.3加密
- **本地存储**：邮件数据只存在本地

---

## 示例

### 示例1：简单发邮件

```
用邮件助手给 test@example.com 发封邮件，
主题是"测试"，
内容是"这是OpenClaw发的测试邮件"
```

### 示例2：搜索并总结

```
搜索今天收到的未读邮件，
生成摘要告诉我主要内容
```

### 示例3：批量转发

```
筛选过去7天来自github.com的邮件，
批量转发到 backup@mydomain.com
```

---

**注意**：使用前确保配置好API密钥，遵守服务条款。