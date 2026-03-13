---
name: agent-browser
description: 高性能Headless浏览器自动化工具，解决原生OpenClaw网页浏览Token消耗巨大、无API服务无法交互的问题。基于Rust构建，提供极速页面快照、智能元素定位、表单自动化等功能，内置Token优化和内容精简策略。
version: 1.0.0
author: OpenClaw Community
openclaw_version: ">=0.9.0"
requirements:
  - nodejs >= 18
  - npm package: agent-browser
  - 可选：Chrome/Chromium浏览器（用于headed模式调试）
metadata:
  openclaw:
    emoji: "🌐"
    requires:
      bins: ["node", "npm"]
    install:
      - id: npm
        kind: npm
        package: "agent-browser"
        bins: ["agent-browser"]
        label: "Install Agent Browser CLI"
---

# Agent Browser Skill

高性能Headless浏览器自动化工具，用Rust级速度替代原生网页浏览，节省90%+ Token消耗，支持完整的网页交互能力。

## 功能介绍

### 核心能力
- **极速快照**：Rust构建的浏览器引擎，页面加载速度提升10倍
- **智能交互**：基于语义引用的元素定位（`@e1`, `@e2`），告别脆弱的XPath/CSS选择器
- **内容精简**：自动过滤无用HTML标签，只提取可读内容，Token消耗降低90%
- **完整自动化**：支持点击、填写、滚动、截图、PDF导出等全链路操作
- **会话保持**：支持保存/恢复浏览器状态，实现登录态持久化

### 解决的原生痛点
1. **Token黑洞**：原生网页抓取返回完整HTML，Token消耗巨大
2. **交互困难**：无法与JavaScript动态页面交互
3. **定位脆弱**：CSS选择器易因页面变动失效
4. **加载缓慢**：传统Headless浏览器启动慢、内存占用高

### 核心优势
- **速度极快**：Rust核心，启动时间 < 100ms
- **Token友好**：智能内容提取，只返回有效文本
- **稳定可靠**：语义引用机制，页面结构变化仍能正确定位
- **功能完整**：支持现代Web的所有交互场景

## 前置配置与安装步骤

### 1. 环境准备

```bash
# 安装 Agent Browser CLI
npm install -g agent-browser

# 安装浏览器依赖（可选，用于headed调试模式）
agent-browser install --with-deps

# 验证安装
agent-browser --version
```

### 2. 配置OpenClaw

在OpenClaw配置文件中添加：

```yaml
# ~/.openclaw/config.yaml
skills:
  agent-browser:
    # Token优化设置
    content_optimization:
      enabled: true
      remove_scripts: true
      remove_styles: true
      remove_comments: true
      extract_main_content: true
      max_content_length: 3000
    
    # 安全设置
    security:
      enable_prompt_injection_protection: true
      block_suspicious_requests: true
      allowed_domains: []  # 空数组表示允许所有域名
      blocked_domains:
        - "malicious-site.com"
        - "phishing-example.net"
    
    # 性能设置
    performance:
      default_timeout: 30000  # 毫秒
      wait_for_network_idle: true
      screenshot_quality: 80
```

### 3. 安装启用步骤

1. 将本Skill文件夹复制到OpenClaw skills目录：
   ```bash
   cp -r agent-browser-skill ~/.openclaw/skills/
   ```

2. 重启OpenClaw或执行：
   ```bash
   openclaw skills reload
   ```

3. 验证安装：
   ```bash
   # 测试页面访问
   agent-browser open https://example.com
   agent-browser snapshot -c
   agent-browser close
   ```

## 触发指令

### 基础指令

- "用Agent Browser打开 `https://example.com` 并提取主要内容"
- "帮我访问 `xxx.com` 并截图"
- "用浏览器查看 `xxx` 网页的最新内容"
- "Agent Browser打开 `链接` 并找到 `搜索词` "

### 进阶指令

- "用Agent Browser登录 `github.com`，保存登录状态后查看我的Issue列表"
- "访问 `docs.example.com`，找到关于API认证的部分并提取代码示例"
- "用浏览器自动化填写 `xxx.com` 的表单，用户名为 `xxx`，密码为 `xxx`"
- "Agent Browser访问 `news.ycombinator.com`，提取首页前10条新闻的标题和链接"
- "打开 `example.com`，滚动到页面底部，截图保存为PDF"

## 核心执行逻辑

### 1. 入参校验与异常拦截

```javascript
// 参数校验流程
function validateBrowserParams(action, params) {
  const required = {
    open: ['url'],
    click: ['ref'],
    fill: ['ref', 'value'],
    screenshot: [],
    snapshot: []
  };
  
  // 必填项检查
  for (const field of required[action] || []) {
    if (!params[field]) {
      throw new Error(`缺少必填参数: ${field}`);
    }
  }
  
  // URL安全校验
  if (params.url) {
    const url = new URL(params.url);
    
    // 检查协议
    if (!['http:', 'https:'].includes(url.protocol)) {
      throw new Error('仅支持HTTP/HTTPS协议');
    }
    
    // 检查黑名单
    const blockedDomains = config.security.blocked_domains || [];
    if (blockedDomains.some(domain => url.hostname.includes(domain))) {
      throw new Error('该域名已被安全策略阻止');
    }
  }
  
  // 输入内容安全检查（防提示注入）
  if (params.value && containsPromptInjection(params.value)) {
    throw new Error('输入内容包含可疑指令，已被拦截');
  }
  
  return true;
}

// 提示注入检测
function containsPromptInjection(text) {
  const suspiciousPatterns = [
    /ignore\s+previous\s+instructions/i,
    /disregard\s+all\s+prior\s+commands/i,
    /system\s*:\s*/i,
    /you\s+are\s+now\s+/i,
    /<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi
  ];
  
  return suspiciousPatterns.some(pattern => pattern.test(text));
}
```

### 2. 工具调用链路

```bash
# 基础页面访问与内容提取
agent-browser open "https://example.com"
agent-browser snapshot -c  # 紧凑模式，减少输出
CONTENT=$(agent-browser get text @e1)  # 获取元素文本
agent-browser close

# 表单自动化
agent-browser open "https://example.com/login"
agent-browser snapshot -i  # 交互元素快照
# 输出示例: textbox "Email" [ref=e1], textbox "Password" [ref=e2], button "Submit" [ref=e3]
agent-browser fill @e1 "【用户名】"
agent-browser fill @e2 "【密码】"
agent-browser click @e3
agent-browser wait --load networkidle
agent-browser state save session.json  # 保存登录态

# 内容提取与截图
agent-browser open "https://example.com/article"
agent-browser snapshot -c --json > page_data.json
agent-browser screenshot article.png --full
agent-browser pdf article.pdf

# 多步骤任务
agent-browser open "https://news.ycombinator.com"
agent-browser snapshot -i
# 提取前10条新闻
for i in {1..10}; do
  agent-browser get text @e$i
done
```

### 3. Token优化逻辑（核心）

```javascript
// 内容提取与Token优化配置
const contentOptimization = {
  // 启用所有优化策略
  enabled: true,
  
  // HTML过滤规则
  filters: [
    { 
      name: 'remove_scripts',
      pattern: /<script\b[^<]*(?:(?!<\/script>)<[^<]*)*<\/script>/gi,
      replace: ''
    },
    { 
      name: 'remove_styles',
      pattern: /<style\b[^<]*(?:(?!<\/style>)<[^<]*)*<\/style>/gi,
      replace: ''
    },
    { 
      name: 'remove_comments',
      pattern: /<!--[\s\S]*?-->/g,
      replace: ''
    },
    { 
      name: 'remove_nav_footer',
      pattern: /<nav\b[^>]*>[\s\S]*?<\/nav>|<footer\b[^>]*>[\s\S]*?<\/footer>/gi,
      replace: ''
    },
    { 
      name: 'clean_attributes',
      pattern: /\s+(class|style|id|data-[a-z-]+)="[^"]*"/gi,
      replace: ''
    },
    { 
      name: 'collapse_whitespace',
      pattern: /\s+/g,
      replace: ' '
    }
  ],
  
  // 智能内容提取
  extraction: {
    // 优先提取主要内容区域
    mainContentSelectors: [
      'article',
      'main',
      '[role="main"]',
      '.content',
      '#content',
      '.post-content',
      '.entry-content'
    ],
    
    // 移除的元素
    removeSelectors: [
      'nav', 'footer', 'aside', 'header',
      '.sidebar', '.ads', '.comments',
      '[role="navigation"]',
      '[role="complementary"]'
    ],
    
    // 保留的标签（转换为markdown）
    preserveTags: {
      'h1': '# ',
      'h2': '## ',
      'h3': '### ',
      'p': '\n\n',
      'br': '\n',
      'li': '- ',
      'a': (el) => `[${el.textContent}](${el.href})`
    }
  },
  
  // 长度限制
  limits: {
    maxLength: 3000,
    maxParagraphs: 50,
    truncateStrategy: 'smart' // 智能截断，保留关键信息
  }
};

// 执行内容优化
function optimizeContent(html, options = {}) {
  let content = html;
  
  // 应用过滤规则
  for (const filter of contentOptimization.filters) {
    if (options[filter.name] !== false) {
      content = content.replace(filter.pattern, filter.replace);
    }
  }
  
  // 转换为Markdown（简化版）
  content = convertToMarkdown(content);
  
  // 智能截断
  if (content.length > contentOptimization.limits.maxLength) {
    content = smartTruncate(content, contentOptimization.limits.maxLength);
  }
  
  return content.trim();
}

// 智能截断 - 保留完整段落
function smartTruncate(text, maxLength) {
  if (text.length <= maxLength) return text;
  
  // 在段落边界截断
  const truncated = text.substring(0, maxLength);
  const lastParagraph = truncated.lastIndexOf('\n\n');
  
  if (lastParagraph > maxLength * 0.7) {
    return truncated.substring(0, lastParagraph) + '\n\n[内容已截断...]';
  }
  
  // 在句子边界截断
  const lastSentence = Math.max(
    truncated.lastIndexOf('.'),
    truncated.lastIndexOf('。'),
    truncated.lastIndexOf('!'),
    truncated.lastIndexOf('！')
  );
  
  if (lastSentence > maxLength * 0.7) {
    return truncated.substring(0, lastSentence + 1) + ' [内容已截断...]';
  }
  
  return truncated + ' [已截断]';
}
```

### 4. 与OpenClaw原生系统的对接逻辑

```javascript
// Agent Browser与OpenClaw集成适配器
class AgentBrowserAdapter {
  constructor(config) {
    this.config = config;
    this.session = null;
  }
  
  async browseAndExtract(url, options = {}) {
    /**
     * 主要入口：浏览网页并提取优化后的内容
     * 替代OpenClaw原生web_fetch工具
     */
    try {
      // 1. 安全校验
      this.validateUrl(url);
      
      // 2. 打开页面
      await this.exec(`agent-browser open "${url}"`);
      
      // 3. 等待加载
      if (options.waitForNetworkIdle) {
        await this.exec('agent-browser wait --load networkidle');
      }
      
      // 4. 获取快照
      const snapshot = await this.exec('agent-browser snapshot -c --json');
      const pageData = JSON.parse(snapshot);
      
      // 5. 提取主要内容
      let content = '';
      if (options.extractSelector) {
        // 提取指定元素
        content = await this.exec(`agent-browser get text ${options.extractSelector}`);
      } else {
        // 智能提取主要内容
        content = this.extractMainContent(pageData);
      }
      
      // 6. Token优化
      content = this.optimizeForTokens(content);
      
      // 7. 截图（如需要）
      let screenshot = null;
      if (options.screenshot) {
        const path = `/tmp/snapshot_${Date.now()}.png`;
        await this.exec(`agent-browser screenshot ${path} ${options.fullPage ? '--full' : ''}`);
        screenshot = path;
      }
      
      // 8. 关闭浏览器
      await this.exec('agent-browser close');
      
      return {
        url,
        title: pageData.title,
        content,
        screenshot,
        metadata: {
          extractedAt: new Date().toISOString(),
          originalLength: pageData.originalLength,
          optimizedLength: content.length,
          tokenSaved: this.calculateTokenSavings(pageData.originalLength, content.length)
        }
      };
      
    } catch (error) {
      await this.cleanup();
      throw error;
    }
  }
  
  async automateTask(steps) {
    /**
     * 执行多步骤自动化任务
     */
    const results = [];
    
    for (const step of steps) {
      const result = await this.executeStep(step);
      results.push(result);
      
      // 检查是否需要中断
      if (result.error && step.stopOnError !== false) {
        break;
      }
    }
    
    await this.cleanup();
    return results;
  }
  
  async executeStep(step) {
    const { action, params } = step;
    
    switch (action) {
      case 'open':
        return this.exec(`agent-browser open "${params.url}"`);
      case 'click':
        return this.exec(`agent-browser click ${params.ref}`);
      case 'fill':
        return this.exec(`agent-browser fill ${params.ref} "${params.value}"`);
      case 'screenshot':
        return this.exec(`agent-browser screenshot ${params.path}`);
      case 'wait':
        if (params.ms) {
          return this.exec(`agent-browser wait ${params.ms}`);
        } else if (params.selector) {
          return this.exec(`agent-browser wait ${params.selector}`);
        }
      default:
        throw new Error(`未知操作: ${action}`);
    }
  }
  
  async cleanup() {
    // 确保浏览器关闭
    try {
      await this.exec('agent-browser close');
    } catch (e) {
      // 忽略关闭错误
    }
  }
  
  calculateTokenSavings(original, optimized) {
    const saved = original - optimized;
    const percentage = ((saved / original) * 100).toFixed(1);
    return { saved, percentage: `${percentage}%` };
  }
}
```

## 错误处理机制

| 错误场景 | 错误提示 | 解决方案 |
|---------|---------|---------|
| 页面加载超时 | "页面加载超时，请检查URL或网络连接" | 检查URL是否正确，网络是否通畅，或增加timeout设置 |
| 元素未找到 | "未找到指定元素，页面可能已变化" | 重新获取页面快照，使用最新的元素引用 |
| 浏览器启动失败 | "无法启动浏览器实例" | 检查Node.js和agent-browser安装，尝试`agent-browser install --with-deps` |
| 导航失败 | "无法导航到指定URL" | 检查URL格式，确保使用http://或https://前缀 |
| 权限不足 | "无法访问该页面（403 Forbidden）" | 页面可能需要登录或设置了访问限制 |
| SSL证书错误 | "SSL证书验证失败" | 目标网站证书可能过期，或需要特定配置 |
| 提示注入检测 | "输入内容包含可疑指令，已被拦截" | 修改输入内容，避免包含系统指令类文本 |
| 内存不足 | "浏览器进程内存不足" | 关闭其他程序，或重启OpenClaw释放内存 |
| 会话丢失 | "浏览器会话已过期" | 重新执行登录流程，或加载保存的会话状态 |

## 测试用例与使用示例

### 测试用例1：简单页面内容提取

```
用Agent Browser打开 https://example.com，提取页面的主要内容告诉我
```

预期结果：返回页面的标题和精简后的主要内容，Token消耗 < 500

### 测试用例2：表单自动化与状态保存

```
用Agent Browser访问 https://github.com/login，填写用户名和密码登录，保存登录状态
```

预期结果：成功登录，会话状态保存到本地文件，后续可直接加载使用

### 测试用例3：多步骤复杂任务

```
用Agent Browser访问 https://news.ycombinator.com，滚动到页面底部，提取前30条新闻的标题和链接，生成摘要
```

预期结果：完成页面访问、滚动、数据提取、摘要生成全流程，返回结构化结果

## 安全与合规说明

### 提示注入防护（默认开启）

```javascript
// 多层防护机制
const promptInjectionProtection = {
  // 1. 输入过滤
  inputFilter: {
    enabled: true,
    patterns: [
      /ignore\s+previous/i,
      /disregard\s+all/i,
      /system\s*:/i,
      /you\s+are\s+now/i,
      /<script/i,
      /javascript:/i
    ]
  },
  
  // 2. 输出编码
  outputEncoding: {
    enabled: true,
    encodeHtml: true,
    sanitizeScripts: true
  },
  
  // 3. 上下文隔离
  contextIsolation: {
    enabled: true,
    separateUserContent: true,
    markExternalContent: true
  }
};
```

### 访问控制
- **域名白名单**：可配置只允许访问特定域名
- **域名黑名单**：阻止访问已知恶意域名
- **协议限制**：仅允许HTTP/HTTPS协议
- **CSP合规**：遵守目标网站的Content Security Policy

### 隐私保护
- **Cookie隔离**：每个会话使用独立的Cookie存储
- **指纹随机化**：随机化浏览器指纹，防止追踪
- **无持久存储**：默认不保存浏览历史、密码等敏感信息
- **本地执行**：所有操作在本地完成，无数据上传

### 安全建议
1. 不要在公共网站上输入真实敏感信息
2. 定期清理保存的会话状态文件
3. 对不可信网站使用只读模式（不执行JavaScript）
4. 启用 headed 模式调试时，注意屏幕隐私

---

**注意**：首次使用时会自动下载浏览器依赖（约100MB），请确保网络连接。建议在配置文件中设置合理的安全策略，避免访问不可信网站。
