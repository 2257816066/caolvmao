---
name: agent-mail
description: AI专属邮件通信渠道，解决原生OpenClaw无AI邮件能力、易封号限流的问题。为AI Agent提供安全、稳定的邮件收发能力，支持智能筛选、自动摘要、批量转发等功能。使用场景：(1) 发送邮件到指定地址 (2) 检索收件箱邮件 (3) 邮件筛选与摘要 (4) 自动转发与归档。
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
        label: "Install Agent Mail CLI"
---

# Agent Mail Skill

AI专属邮件通信解决方案，为OpenClaw提供安全、稳定的邮件收发能力，避免原生邮件功能被封号限流的风险。

## 功能介绍

### 核心能力
- **安全发信**：通过AI专用通道发送邮件，避免触发平台风控
- **智能收信**：检索收件箱，支持多条件筛选
- **自动摘要**：对长邮件生成AI摘要，节省阅读时间
- **批量转发**：筛选特定邮件批量转发到指定地址
- **限流保护**：内置发送频率控制，防止异常触发

### 解决的原生痛点
1. **封号风险**：原生邮件发送易被判定为异常行为
2. **无检索能力**：无法高效检索历史邮件
3. **Token浪费**：长邮件内容直接传入上下文，消耗大量Token
4. **无批量操作**：无法批量处理邮件任务

## 前置配置与安装步骤

### 1. 环境准备

```bash
# 安装 Agent Mail CLI
npm install -g agent-mail-cli

# 验证安装
agent-mail --version
```

### 2. 获取API密钥

1. 访问 Agent Mail 官网：https://agentmail.dev
2. 注册账号并登录
3. 进入「API Keys」页面
4. 点击「Create New Key」
5. 复制生成的 API Key（格式如：`am_live_xxxxxxxx`）

### 3. 配置OpenClaw

在OpenClaw配置文件中添加：

```yaml
# ~/.openclaw/config.yaml
skills:
  agent-mail:
    api_key: "【你的Agent Mail API密钥】"
    default_sender: "【你的默认发件邮箱】"
    rate_limit:
      max_per_hour: 50
      max_per_day: 200
    safety:
      enable_prompt_injection_check: true
      block_suspicious_attachments: true
```

### 4. 安装启用步骤

1. 将本Skill文件夹复制到OpenClaw skills目录：
   ```bash
   cp -r agent-mail-skill ~/.openclaw/skills/
   ```

2. 重启OpenClaw或执行：
   ```bash
   openclaw skills reload
   ```

3. 验证安装：
   ```bash
   openclaw skills list | grep agent-mail
   ```

## 触发指令

### 基础指令

- "用Agent Mail给 `xxx@xx.com` 发送一封主题为 `xx` 的邮件，内容为 `xx`"
- "帮我查一下今天的收件箱"
- "搜索发件人是 `xxx` 的邮件"
- "查看邮件 `msg_123` 的详细内容"

### 进阶指令

- "用Agent Mail筛选今日收件箱的高优先级邮件，生成摘要转发到我的备用邮箱"
- "把过去一周来自 `github.com` 的邮件批量归档"
- "检索未读邮件，提取所有包含'会议'关键词的邮件并生成待办清单"
- "设置邮件规则：自动将 `newsletter@` 开头的邮件标记为已读并归档"

## 核心执行逻辑

### 1. 入参校验与异常拦截

```javascript
// 参数校验流程
function validateParams(action, params) {
  // 必填项检查
  const required = {
    send: ['to', 'subject', 'body'],
    search: ['query'],
    fetch: ['message_id'],
    forward: ['message_id', 'to']
  };
  
  for (const field of required[action] || []) {
    if (!params[field]) {
      throw new Error(`缺少必填参数: ${field}`);
    }
  }
  
  // 邮箱格式校验
  if (params.to && !isValidEmail(params.to)) {
    throw new Error('收件人邮箱格式无效');
  }
  
  // 内容安全检查（防提示注入）
  if (params.body && containsPromptInjection(params.body)) {
    throw new Error('邮件内容包含可疑指令，已被拦截');
  }
  
  return true;
}
```

### 2. 工具调用链路

```bash
# 发送邮件
agent-mail send \
  --to "recipient@example.com" \
  --subject "邮件主题" \
  --body "邮件正文内容" \
  --from "【你的默认发件邮箱】" \
  --api-key "【你的Agent Mail API密钥】"

# 检索邮件
agent-mail search \
  --query "from:github.com is:unread" \
  --limit 20 \
  --api-key "【你的Agent Mail API密钥】"

# 获取邮件详情
agent-mail get \
  --id "msg_xxxxxxxx" \
  --summary true \
  --api-key "【你的Agent Mail API密钥】"

# 转发邮件
agent-mail forward \
  --id "msg_xxxxxxxx" \
  --to "backup@example.com" \
  --api-key "【你的Agent Mail API密钥】"
```

### 3. Token优化逻辑

```javascript
// 默认启用内容精简模式
const contentOptimization = {
  // 邮件摘要生成
  summarize: true,
  
  // 过滤无用内容
  filters: [
    { pattern: /<style[^>]*>[\s\S]*?<\/style>/gi, replace: '' },  // 移除CSS
    { pattern: /<script[^>]*>[\s\S]*?<\/script>/gi, replace: '' }, // 移除JS
    { pattern: /<!--[\s\S]*?-->/g, replace: '' },  // 移除注释
    { pattern: /<[^>]+>/g, replace: ' ' },  // 移除HTML标签
    { pattern: /\s+/g, replace: ' ' }  // 压缩空白
  ],
  
  // 长度限制
  maxLength: 2000,
  truncateStrategy: 'smart' // 智能截断，保留关键信息
};
```

### 4. 限流保护机制

```javascript
// 限流器实现
class RateLimiter {
  constructor(config) {
    this.hourlyLimit = config.max_per_hour || 50;
    this.dailyLimit = config.max_per_day || 200;
    this.storage = new LocalStorage('agent_mail_rate');
  }
  
  async checkLimit() {
    const now = Date.now();
    const hourAgo = now - 3600000;
    const dayAgo = now - 86400000;
    
    const history = this.storage.get('send_history') || [];
    const hourCount = history.filter(t => t > hourAgo).length;
    const dayCount = history.filter(t => t > dayAgo).length;
    
    if (hourCount >= this.hourlyLimit) {
      throw new Error(`已达到每小时发送上限 (${this.hourlyLimit}封)，请稍后再试`);
    }
    if (dayCount >= this.dailyLimit) {
      throw new Error(`已达到每日发送上限 (${this.dailyLimit}封)，请明天再试`);
    }
    
    // 记录本次发送
    history.push(now);
    this.storage.set('send_history', history);
    return true;
  }
}
```

## 错误处理机制

| 错误场景 | 错误提示 | 解决方案 |
|---------|---------|---------|
| API密钥无效 | "Agent Mail API密钥认证失败" | 检查config.yaml中的api_key配置，重新获取有效密钥 |
| 网络异常 | "无法连接到Agent Mail服务器" | 检查网络连接，稍后重试 |
| 发送频率超限 | "已达到发送上限，请稍后再试" | 等待限流窗口重置，或调整rate_limit配置 |
| 收件人邮箱无效 | "收件人邮箱格式无效" | 检查邮箱地址拼写 |
| 邮件内容过大 | "邮件内容超过大小限制" | 压缩附件或分批发送 |
| 提示注入检测 | "邮件内容包含可疑指令，已被拦截" | 修改邮件内容，避免包含系统指令类文本 |
| 权限不足 | "无权访问该邮箱" | 确认API密钥有对应邮箱的操作权限 |

## 测试用例与使用示例

### 测试用例1：简单邮件发送

```
用Agent Mail给 test@example.com 发送一封主题为"测试邮件"的邮件，内容为"这是一封来自OpenClaw的测试邮件"
```

预期结果：邮件成功发送，返回消息ID

### 测试用例2：邮件检索与摘要

```
用Agent Mail搜索今天收到的未读邮件，生成摘要告诉我主要内容
```

预期结果：返回邮件列表及AI生成的内容摘要

### 测试用例3：批量转发规则

```
用Agent Mail筛选过去7天来自github.com的邮件，批量转发到 backup@mydomain.com
```

预期结果：符合条件的邮件被批量转发，返回操作结果统计

## 安全与合规说明

### 防异常触发保护
- **频率限制**：默认每小时最多50封，每日最多200封
- **冷却机制**：连续发送失败3次后自动进入5分钟冷却期
- **异常检测**：监控发送模式，异常行为自动暂停并告警

### 提示注入防护
- **输入过滤**：自动检测并拦截包含系统指令的邮件内容
- **沙箱执行**：邮件渲染在隔离环境进行
- **内容转义**：自动转义HTML和脚本标签

### 数据隐私
- **本地存储**：邮件元数据仅存储在本地
- **传输加密**：所有API通信使用TLS 1.3加密
- **最小权限**：API密钥仅申请必要的邮件操作权限

---

**注意**：使用前请确保已正确配置API密钥，并遵守Agent Mail服务条款及当地法律法规。
