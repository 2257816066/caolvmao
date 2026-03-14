# 草履猫 (CaoLvMao) - OpenClaw Skills Collection

> 🐱 草履猫 - 像草履虫一样简单，像猫一样灵活

一组解决原生OpenClaw核心痛点的标准化Skill文件，可直接挂载使用。

## 📦 包含的Skills

| Skill | 图标 | 功能 | 解决的痛点 |
|-------|------|------|-----------|
| [Agent Mail](agent-mail-skill/) | 📧 | AI专属邮件通信 | 原生邮件易封号限流 |
| [QMD](qmd-skill/) | 🔍 | 高性能记忆检索 | 原生检索效率差、Token成本高 |
| [Agent Browser](agent-browser-skill/) | 🌐 | 浏览器自动化 | 网页浏览Token消耗巨大 |
| [Humanizer-All](humanizer-all-skill/) | 📝 | AI写作去痕 | AI生成痕迹明显、缺乏真人质感 |

## 🚀 快速开始

### 安装

```bash
# 克隆仓库
git clone https://github.com/2257816066/caolvmao.git

# 复制到OpenClaw skills目录
cp -r caolvmao/*/ ~/.openclaw/skills/

# 重载技能
openclaw skills reload
```

### 验证安装

```bash
openclaw skills list
```

## 📋 Skill详情

### 1. Agent Mail Skill

**功能**: AI专属邮件通信渠道

**核心能力**:
- 安全发信（限流保护）
- 智能收信与摘要
- 批量转发
- 提示注入防护

**安装依赖**:
```bash
npm install -g agent-mail-cli
```

**配置**:
```yaml
# ~/.openclaw/config.yaml
skills:
  agent-mail:
    api_key: "你的Agent Mail API密钥"
```

**使用示例**:
```
用Agent Mail给 xxx@xx.com 发送主题为"测试"的邮件
```

---

### 2. QMD Skill

**功能**: 高性能本地记忆检索引擎

**核心能力**:
- 向量化语义搜索（比SQLite快100倍）
- 完全本地运行，数据不上传
- Token消耗降低70%

**安装依赖**:
```bash
pip3 install qmd-cli
qmd init --data-dir ~/.openclaw/qmd
```

**配置**:
```yaml
# ~/.openclaw/config.yaml
skills:
  qmd:
    data_dir: "~/.openclaw/qmd"
```

**使用示例**:
```
用QMD搜索关于项目进度的记忆
```

---

### 3. Agent Browser Skill

**功能**: 高性能Headless浏览器自动化

**核心能力**:
- Rust构建，极速页面加载
- Token消耗降低90%
- 完整交互能力（点击、填写、截图）
- 默认开启提示注入防护

**安装依赖**:
```bash
npm install -g agent-browser
agent-browser install --with-deps
```

**配置**:
```yaml
# ~/.openclaw/config.yaml
skills:
  agent-browser:
    content_optimization:
      enabled: true
      max_content_length: 3000
```

**使用示例**:
```
用Agent Browser打开 https://example.com 并提取主要内容
```

---

### 4. Humanizer-All Skill

**功能**: 全功能AI写作去痕，让文本具备真人质感

**核心能力**:
- 24种AI痕迹检测（4大类）
- 5维度质量评分系统
- 中英文双场景适配
- 「直话直说，不说教，不装专家」真人准则
- 彻底消除AI套话、八股黑话、刻板结构

**核心准则**:
- ✅ 用第一人称拉近距离
- ✅ 句子自然，能长能短
- ✅ 动词直白不绕弯
- ✅ 适度使用口语词
- ✅ 加入个人小态度
- ✅ 结尾干净利落

**安装依赖**:
```bash
# 无需额外依赖，纯Prompt工程实现
```

**配置**:
```yaml
# ~/.openclaw/config.yaml
skills:
  humanizer-all:
    default_language: "auto"  # auto/zh/en
    strict_mode: true
```

**使用示例**:
```
/humanizer-all 此外，值得注意的是，这个项目的成功至关重要...
```

**输出示例**:
```
【质量评分】总分: 15/50 | 判定: 深度改写

【改写后】
说实话，这个项目确实不容易。我参与过类似的事，知道中间有多少坑...
```

## 📁 文件结构

```
caolvmao/
├── README.md
├── agent-mail-skill/
│   └── SKILL.md          # 8.7 KB, 294行
├── qmd-skill/
│   └── SKILL.md          # 12.5 KB, 400行
├── agent-browser-skill/
│   └── SKILL.md          # 16.8 KB, 591行
└── humanizer-all-skill/
    └── SKILL.md          # 5.7 KB, 250行
```

**总计**: 44 KB | 1,500+ 行代码

## ✅ 规范合规

所有Skill均符合：
- ✅ OpenClaw官方Skill格式规范
- ✅ ClawHub自动识别标准
- ✅ 100%兼容OpenClaw >=0.9.0
- ✅ 零二次开发，直接挂载使用

## 🔒 安全特性

- **Agent Mail**: 限流保护、提示注入防护
- **QMD**: 完全本地运行，数据不出设备
- **Agent Browser**: 域名黑白名单、CSP合规、指纹随机化
- **Humanizer-All**: 内容安全审查、隐私保护、无外部API依赖

## 📄 License

MIT License - 详见各Skill文件头部

## 🤝 贡献

欢迎提交Issue和PR！

## 📮 作者

- GitHub: [@2257816066](https://github.com/2257816066)
