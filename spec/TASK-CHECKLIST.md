# Grok Image AI - MVP 任务清单

> **执行模式**: 每完成一项就打勾,严格按顺序执行
>
> **目标**: 14 天内上线可运营的 MVP,抢占 "grok image" 流量蓝海
>
> **核心战略**: SEO 寄生 + 透明运营 + 优质体验

---

## 阶段一: 基础设施 (Day 1-2)

### 1.1 项目初始化
- [x] Fork MkSaaS 模板到新仓库 `grokimageai`
- [x] 修改 `package.json` 项目名称为 "Grok Image AI"
- [x] 更新 `src/config/website.tsx` 品牌信息为 "Grok Image AI"
- [x] 删除模板中的示例内容 (`/content/blog`, `/content/docs`)
- [x] 本地启动验证 `pnpm dev`

### 1.1.5 法律与合规准备 (新增)
- [ ] 准备英文免责声明: "Grok Image AI is an independent service, not affiliated with or endorsed by xAI"
- [ ] 准备中文免责声明: "Grok Image AI 是独立服务,与 xAI 无关"
- [ ] 设计独立 Logo (避免任何 xAI 元素)
- [x] 已准备备用域名 SeeEdit.com (以防 xAI 施压)

### 1.2 第三方服务注册
- [ ] 注册 Replicate 账号 → 获取 API Key
- [ ] 注册 Fal.ai 账号 → 获取 API Key
- [ ] 注册 Kie.ai 账号 → 获取 API Key (备用)
- [ ] 开通 Cloudflare R2 → 创建 Bucket `grokimageai-assets`
- [ ] 生成 R2 Access Key 和 Secret

### 1.3 环境变量配置
```bash
# .env 文件新增以下内容:

# === AI API Keys ===
REPLICATE_API_KEY="r8_xxxxx"
FAL_API_KEY="fal_xxxxx"
KIE_API_KEY="kie_xxxxx"  # 备用

# === Cloudflare R2 ===
R2_ACCOUNT_ID="your_account_id"
R2_ACCESS_KEY_ID="your_access_key"
R2_SECRET_ACCESS_KEY="your_secret"
R2_BUCKET_NAME="grokimageai-assets"
R2_PUBLIC_URL="https://assets.yourdomain.com"

# === 成本控制 ===
MAX_FREE_GENERATIONS_PER_DAY=5
MAX_PRO_VIDEOS_PER_MONTH=50
```

- [ ] 填写所有环境变量
- [ ] 测试 R2 连接 (上传一张测试图)

### 1.4 数据库迁移
- [ ] 创建 `generations` 表 schema
- [ ] 创建 `usage_quota` 表 (记录用户额度)
- [ ] 运行 `pnpm db:generate`
- [ ] 运行 `pnpm db:migrate`
- [ ] 验证数据库表结构

---

## 阶段二: 核心生成功能 (Day 3-5)

### 2.1 图片生成服务
- [ ] 创建 `/src/ai/services/image-generator.ts`
- [ ] 实现 `generateWithFlux()` 函数
- [ ] 接入 Replicate Flux.1 Schnell API
- [ ] 接入 Fal.ai Flux.1 Dev API (付费用户)
- [ ] 实现重试机制 (API 失败时)
- [ ] 写单元测试 (至少 3 个场景)

### 2.2 R2 存储集成
- [ ] 创建 `/src/lib/r2-client.ts`
- [ ] 实现图片上传到 R2
- [ ] 生成带签名的公开 URL
- [ ] 实现自动过期清理 (免费用户 7 天后删除)

### 2.3 视频生成服务
- [ ] 创建 `/src/ai/services/video-generator.ts`
- [ ] 接入 Kie.ai Wan 2.1 API
- [ ] 实现长轮询状态检查 (视频生成需等待)
- [ ] 视频文件上传到 R2
- [ ] 实现进度回调 (0% → 50% → 100%)

### 2.4 Server Actions
- [ ] 创建 `/src/actions/generate-image.ts`
- [ ] 创建 `/src/actions/generate-video.ts`
- [ ] 实现用户额度检查逻辑
- [ ] 实现成本记录 (每次生成记录花费)
- [ ] 错误处理 (余额不足/API 失败/内容审查)

---

## 阶段三: 前端工作台 (Day 6-7)

### 3.1 生成工作台页面
- [ ] 创建 `/src/app/[locale]/studio/page.tsx`
- [ ] 设计 Prompt 输入框 (Textarea + 发送按钮)
- [ ] 添加模型选择器 (Flux Schnell / Flux Dev)
- [ ] 添加自由模式开关 (Creator 订阅用户可见)
- [ ] 移动端适配 (竖屏布局优化)

### 3.2 结果展示区
- [ ] 实现瀑布流画廊 (Masonry Grid)
- [ ] 图片卡片组件 (显示 Prompt + 下载按钮)
- [ ] 加载动画 (Skeleton Loader)
- [ ] 实时进度条 (使用 TanStack Query 轮询)

### 3.3 历史记录
- [ ] 创建 `/src/app/[locale]/history/page.tsx`
- [ ] 分页加载历史生成记录
- [ ] 按日期/类型筛选
- [ ] 批量删除功能

---

## 阶段四: 订阅与支付 (Day 8-9)

### 4.1 定价页优化
- [ ] 修改 `/src/app/[locale]/pricing/page.tsx`
- [ ] 设计 3 档价格卡片:
  - Free (5 图/天 + 1 视频/天)
  - Pro ($19.9/月 无限图 + 50 视频)
  - Creator ($39.9/月 + 自由模式)
- [ ] 添加功能对比表

### 4.2 Stripe 产品配置
- [ ] 在 Stripe Dashboard 创建 Pro 产品
- [ ] 创建 Pro Monthly 价格 ($19.9)
- [ ] 创建 Creator Monthly 价格 ($39.9)
- [ ] 配置 Webhook 接收成功支付事件
- [ ] 测试订阅流程 (使用测试卡)

### 4.3 额度系统
- [ ] 实现每日免费额度重置 (Cron Job)
- [ ] Pro 用户无限图片额度
- [ ] Creator 用户视频月度限额检查
- [ ] 显示剩余额度 UI (右上角)

---

## 阶段五: 打磨与优化 (Day 10-12)

### 5.1 移动端优化 (重点!)
- [ ] iOS Safari 测试 (iPad + iPhone)
- [ ] 修复任何卡顿问题
- [ ] 优化触控交互 (按钮大小 48px+)
- [ ] 暗黑模式适配

### 5.2 性能优化
- [ ] 图片 Lazy Loading
- [ ] R2 CDN 缓存配置
- [ ] Code Splitting (减少首屏 JS)
- [ ] Lighthouse 性能测试 (目标 > 85 分)

### 5.3 错误处理
- [ ] 友好的错误提示 Toast
- [ ] API 超时重试机制
- [ ] 内容审查被拦截时的提示
- [ ] 支付失败引导

---

## 阶段六: 内容与合规 (Day 13) - SEO 冲刺重点!

### 6.1 Landing Page SEO 优化 (核心!)
- [ ] 修改首页 Hero 区 H1 为 "Grok Image AI - Free AI Image Generator"
- [ ] 顶部显著位置添加免责声明 (独立服务,非 xAI 官方)
- [ ] 添加功能展示 (图片生成 + 视频生成)
- [ ] 客户案例/示例作品展示
- [ ] SEO Meta 标签优化:
  - Title: "Grok Image AI - Free AI Image Generator | Create Images Instantly"
  - Description: 包含 "grok image", "grok image ai", "ai image generator" 关键词
  - OG Image: 包含 "Grok Image AI" 品牌标识

### 6.2 SEO 内容创作 (5 篇博客 - 关键!)
- [ ] 博客 1: "What is Grok Image AI and How Does it Work?"
- [ ] 博客 2: "Grok Image vs Midjourney: Which is Better in 2026?"
- [ ] 博客 3: "How to Generate Free AI Images with Grok Image AI"
- [ ] 博客 4: "Grok Image AI Pricing Guide: Free vs Pro vs Creator"
- [ ] 博客 5: "Is Grok Image AI Official? Everything You Need to Know"

### 6.3 技术 SEO 配置
- [ ] Sitemap.xml 优化 (重点页面优先级设置)
- [ ] 结构化数据标记 (Schema.org SoftwareApplication)
- [ ] robots.txt 配置
- [ ] Google Search Console 设置
- [ ] 提交 sitemap 到 Google

### 6.4 About 页面 (透明度建设)
- [ ] 创建 `/about` 页面说明独立服务
- [ ] 说明与 xAI 无关,避免混淆
- [ ] 介绍团队和服务理念
- [ ] 添加联系方式和支持渠道

### 6.5 法律文档
- [ ] 服务条款 (禁止非法内容)
- [ ] 隐私政策 (说明 R2 存储位置)
- [ ] NSFW 内容警告页面
- [ ] 年龄验证流程 (进入自由模式前)

### 6.6 客服准备
- [ ] 创建支持邮箱 support@grokimageai.com
- [ ] 准备 FAQ 页面 (常见问题 10 条,包含 "Is this official?" 问题)
- [ ] 设置邮件自动回复 (24 小时内响应)

---

## 阶段七: 部署与测试 (Day 14)

### 7.1 Vercel 部署与域名配置
- [ ] 连接 GitHub 仓库到 Vercel
- [ ] 配置环境变量 (生产环境)
- [ ] 首次部署测试
- [ ] 绑定 grokimageai.com 域名
- [ ] 配置 SSL 证书
- [ ] 验证免责声明在所有页面可见

### 7.2 端到端测试
- [ ] 测试用例 1: 免费用户注册 → 生成 5 张图
- [ ] 测试用例 2: Pro 订阅 → 生成 100 张图
- [ ] 测试用例 3: Creator 订阅 → 自由模式生成
- [ ] 测试用例 4: 额度耗尽提示
- [ ] 测试用例 5: 移动端完整流程

### 7.3 监控与日志
- [ ] 设置 Sentry 错误追踪
- [ ] 配置 Vercel Analytics
- [ ] 设置 Cloudflare R2 用量警报
- [ ] 成本监控 Dashboard (每日 API 花费)
- [ ] Google Search Console 监控 "grok image ai" 搜索数据

---

## 阶段八: 软启动与 SEO 推广 (Day 14+)

### 8.1 种子用户测试
- [ ] 邀请 10 个朋友内测
- [ ] 收集反馈 (使用 Google Form)
- [ ] 修复关键 Bug
- [ ] 确认免责声明清晰可见

### 8.2 Product Hunt 发布 (SEO 外链!)
- [ ] 撰写发布文案 (标题包含 "Grok Image AI")
- [ ] 准备演示视频 (30 秒)
- [ ] 设计 Banner 图
- [ ] 预约发布时间 (PST 早上 12:01)
- [ ] 在评论中强调 "独立服务,非官方"

### 8.3 SEO 推广冲刺
- [ ] Reddit 发布:
  - r/AI_Art: "Introducing Grok Image AI - Free AI Image Generator"
  - r/ChatGPT: "New alternative to Midjourney: Grok Image AI"
  - r/StableDiffusion: "Free Flux-based image generation"
- [ ] Twitter 推广:
  - 发布产品介绍 (#GrokImageAI, #AIImageGenerator)
  - @相关 AI 工具测评账号
- [ ] Indie Hackers 分享创业故事
- [ ] 监控 Google 排名 (目标: "grok image ai" 进入前 10)

---

## 关键检查点 (每日 Stand-up)

### ✅ Day 2 检查点
- 能本地跑起来?
- API Key 都测试通过?
- 数据库能连上?
- 免责声明文案准备好了吗?
- 独立 Logo 设计完成了吗?

### ✅ Day 5 检查点
- 能生成一张图?
- 能生成一个视频?
- 存储到 R2 成功?

### ✅ Day 9 检查点
- 能完成支付流程?
- 额度系统工作正常?

### ✅ Day 13 检查点 (SEO 冲刺!)
- 5 篇 SEO 博客都发布了吗?
- Landing Page 的 H1 是 "Grok Image AI" 吗?
- Meta 标签包含关键词了吗?
- Google Search Console 设置好了吗?
- 免责声明在首页显著位置吗?

### ✅ Day 14 检查点
- 线上能访问?
- 移动端流畅吗?
- 成本在控制内?
- Google 搜索 "grok image ai" 能找到我们吗?
- 免责声明清晰可见吗?

---

## 紧急联系人

如果遇到阻塞问题:
- Replicate API 问题 → 查看 https://replicate.com/docs
- Stripe 集成问题 → 参考 MkSaaS 文档
- R2 上传问题 → Cloudflare Discord
- 数据库迁移问题 → Drizzle ORM 文档
- SEO 问题 → Google Search Central 文档

---

## 完成标志

当以下全部打勾,MVP 即完成:
- [ ] 一个新用户能在 3 分钟内生成第一张图
- [ ] 付费用户能无限生成
- [ ] 移动端体验流畅 (你自己用着不难受)
- [ ] 成本可控 (每个付费用户月成本 < $5)
- [ ] 零安全漏洞 (npm audit 通过)
- [ ] Google 搜索 "grok image ai" 能找到我们 (目标排名前 10)
- [ ] 免责声明在所有关键页面清晰可见
- [ ] 5 篇 SEO 博客已发布并被 Google 索引

---

## SEO 流量监控 (Day 14+ 每日检查)

- [ ] Google Search Console: "grok image ai" 搜索排名
- [ ] Google Search Console: 点击量和展示量趋势
- [ ] Google Analytics: 自然搜索流量占比
- [ ] 竞品监控: grokimagine.ai 是否开始优化 "grok image" 关键词

**目标**: 30 天内 "grok image ai" 排名进入前 3,自然搜索流量占比 > 60%

---

**这份清单就是你接下来 14 天的圣经。**

打勾的快感 > 完美主义的焦虑。

**抢占流量窗口期,速度决定一切。**

Go ship it. 🚀
