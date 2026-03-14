---
name: agent-browser
description: 让AI能自动看网页、点按钮、填表单。比原生的省90% Token，速度更快。
version: 1.0.0
author: OpenClaw Community
openclaw_version: ">=0.9.0"
requirements:
  - nodejs >= 18
  - npm package: agent-browser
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
        label: "安装 Agent Browser CLI"
---

# 网页浏览

让AI能自动看网页、点按钮、填表单。

## 干嘛用的

### 能做什么
- **打开网页**：自动加载并提取内容
- **智能提取**：过滤广告和无用内容，只留正文
- **点击交互**：点按钮、填表单、下拉菜单
- **截图保存**：网页截图给AI看
- **会话保持**：登录状态可以保存

### 解决什么问题
1. **Token太贵**：直接传HTML太耗Token
2. **没法交互**：只能看静态页面
3. **容易失效**：页面一改就找不到元素
4. **加载太慢**：传统浏览器启动慢

### 优势
- **速度快**：Rust写的，启动不到100ms
- **省Token**：只提取有用内容，省90%
- **稳定**：用语义引用，页面变了也能找
- **功能全**：点击、填写、截图都能做

---

## 安装步骤

### 第一步：安装

```bash
# 安装网页浏览命令行工具
npm install -g agent-browser

# 可选：安装浏览器依赖（用于调试用）
agent-browser install --with-deps

# 验证安装是否成功
agent-browser --version
```

### 第二步：配置OpenClaw

编辑 `~/.openclaw/config.yaml`：

```yaml
skills:
  agent-browser:
    content_optimization:
      enabled: true
      remove_scripts: true
      remove_styles: true
      max_content_length: 3000
    security:
      enable_prompt_injection_protection: true
      allowed_domains: []
      blocked_domains:
        - "恶意网站.com"
    performance:
      default_timeout: 30000
```

### 第三步：启用Skill

```bash
# 复制技能文件夹到OpenClaw技能目录
cp -r agent-browser-skill ~/.openclaw/skills/

# 重新加载技能列表
openclaw skills reload

# 验证技能是否安装成功
openclaw skills list | grep agent-browser
```

---

## 怎么用

### 基础用法

```
用网页浏览打开 https://example.com 并提取内容
```

```
截图这个网页给我看看
```

```
打开网页，找到搜索框，输入"OpenClaw"
```

### 进阶用法

```
打开GitHub登录页，填写用户名密码，点击登录
```

```
访问新闻网站，提取头条新闻标题
```

```
打开商品页面，截图价格区域
```

---

## 技术细节

### 打开网页

```bash
# 打开网页（设置30秒超时）
agent-browser open "https://example.com" --timeout 30000
```

### 提取内容

```bash
# 提取网页内容（精简模式，只保留正文）
agent-browser snapshot -c
```

### 点击元素

```bash
# 点击页面上的第5个元素
agent-browser click @e5
```

### 填写表单

```bash
# 在第3个输入框中填写内容
agent-browser type @e3 "要输入的内容"
```

### 截图

```bash
# 截取整个网页的截图
agent-browser screenshot --full-page
```

### 关闭浏览器

```bash
# 关闭浏览器
agent-browser close
```

---

## 常见问题

| 问题 | 原因 | 解决 |
|------|------|------|
| 打不开网页 | 网络问题 | 检查网络，或换URL试试 |
| 找不到元素 | 页面还没加载完 | 增加等待时间 |
| 点击没反应 | 元素被遮挡 | 先滚动到元素位置 |
| Token还是多 | 页面内容太多 | 调整max_content_length |
| 被网站拦截 | 检测到爬虫 | 调整请求头或使用代理 |

---

## 安全说明

- **防注入**：自动拦截恶意脚本
- **域名限制**：可以设置黑白名单
- **内容过滤**：自动移除危险代码
- **沙箱运行**：在隔离环境执行

---

## 示例

### 示例1：提取文章内容

```
用网页浏览打开 https://example.com/article，
提取正文内容
```

### 示例2：自动登录

```
打开 https://github.com/login，
填写用户名和密码，
点击登录按钮
```

### 示例3：搜索信息

```
打开 https://duckduckgo.com，
在搜索框输入"OpenClaw教程"，
点击搜索，
提取前3个结果
```

---

**注意**：第一次用会自动下载浏览器（约100MB），需要联网。