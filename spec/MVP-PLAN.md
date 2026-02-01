# Grok Image AI - MVP 实施计划

> 基于当前 MkSaaS 模板,针对 AI 图像/视频生成领域的快速 MVP 落地方案
>
> **核心战略**: SEO 流量红利 + 透明运营 + 优质体验,抢占 "grok image" 关键词蓝海

---

## 零、SEO 战略分析 (流量红利窗口期)

### 0.1 关键发现 (Google Trends 数据)
- **"grok image" 搜索量 > "grok imagine"** (峰值 100 vs 75)
- **竞品盲区**: grokimagine.ai/grokimagineai.com 都在抢 "imagine" 关键词
- **机会窗口**: "grok image ai" 搜索量大但竞争少,是未开发的流量蓝海
- **时间窗口**: 预计 1-2 个月内竞品会反应,必须快速占领

### 0.2 域名与品牌策略
- **域名**: grokimageai.com (已注册) - 精准匹配 "grok image ai" 搜索词
- **品牌名**: Grok Image AI
- **定位**: 更聪明的 SEO 寄生 + 透明运营 + 正规服务
- **差异化**: 通过优质体验和透明度对抗竞品的信任危机

### 0.3 合规与风险控制
- **透明声明**: Landing page 顶部显著位置声明 "Independent service, not affiliated with xAI"
- **差异化设计**: 完全独立的视觉风格,避免品牌混淆
- **法律准备**: 已准备好备用域名 (SeeEdit.com),一旦 xAI 施压可快速迁移
- **长期策略**: 短期流量寄生 + 长期用户留存,逐步建立独立品牌

---

## 一、竞品核心弱点总结 (死穴即机会)

### 1.1 信任崩塌 - 品牌寄生的原罪
- **竞品问题**: grokimagine.ai 冒充 xAI 官方,用户信任度为负
- **我们的优势**: SEO 寄生但透明声明 + 优质服务 + 正规运营

### 1.2 性能灾难 - 移动端地狱
- **竞品问题**: 移动端卡顿,iPad Safari 体验极差
- **我们的优势**: MkSaaS 模板本身就是 Next.js + Mobile First 设计

### 1.3 支付黑洞 - 代币陷阱
- **竞品问题**: 代币制+高溢价 ($99/月),用户每次点击都心痛
- **我们的优势**: 透明订阅制 $19.9/月无限生成 (直接降维打击)

### 1.4 技术拼凑 - 模型不一致
- **竞品问题**: 图片用 Flux,视频用烂模型,连贯性为零
- **我们的优势**: 全链路统一使用 Flux + Wan 2.1,保证一致性

### 1.5 服务真空 - 投诉无门
- **竞品问题**: 无 Discord,无客服,无社区
- **我们的优势**: 标准 SaaS 服务 (邮件支持 + FAQ + 社区论坛)

---

## 二、MVP 核心功能定义 (极简主义)

### 2.1 必做功能 (Phase 1 - 2周)

#### A. 核心生成能力
```
✅ 文生图 (Text-to-Image)
   - 模型: Flux.1 Schnell (快速版)
   - API: Replicate/Fal.ai
   - 成本: $0.003/张
   - 生成速度: 3-5秒

✅ 图生视频 (Image-to-Video)
   - 模型: Wan 2.1
   - API: RunPod/ComfyUI 自建
   - 成本: $0.15/视频
   - 生成速度: 30-60秒 (6秒片段)
```

#### B. 差异化核心 - "自由创作模式"
```
✅ 替代 "Spicy Mode" 的正规化版本
   - 命名: "Creator Freedom Mode"
   - 实现: Flux.1 Dev (无审查版) + NSFW LoRA
   - 分级: 轻度/中度/完全自由 (3档可选)
   - 合规: 明确标注为"艺术创作",要求用户年龄验证
```

#### C. 基础用户系统
```
✅ 利用 MkSaaS 现有的 Better Auth
   - 邮箱登录
   - Google OAuth (降低门槛)
   - 免费额度: 每日 5 张图 + 1 个视频
```

#### D. 订阅与支付
```
✅ 利用 MkSaaS 现有的 Stripe 集成
   - Free: 5 图/天 + 1 视频/天 (带水印)
   - Pro ($19.9/月): 无限图片 + 50 视频/月 (无水印)
   - Creator ($39.9/月): 无限 + 高清 + 自由模式
```

### 2.2 不做功能 (Phase 1 严禁蔓延)

❌ 音频合成
❌ 3D 模型生成
❌ 社交分享 (先专注工具本身)
❌ LoRA 训练 (太重,后期再说)
❌ 批量生成
❌ API 开放平台

---

## 三、技术实施方案 (基于 MkSaaS 模板)

### 3.1 复用 MkSaaS 现有模块 (80% 代码不用写)

```
✅ /src/app/[locale]/(marketing)    → 首页/定价页直接改
✅ /src/app/[locale]/dashboard      → 改成生成工作台
✅ /src/auth                        → Better Auth 直接用
✅ /src/payment                     → Stripe 订阅逻辑复用
✅ /src/db/schema.ts                → 加 generation_history 表
✅ /src/components/ui               → Shadcn 组件库现成的
```

### 3.2 新增核心模块 (20% 创新代码)

#### A. AI 生成服务层
```typescript
// /src/ai/services/image-service.ts
export async function generateImage(params: {
  prompt: string
  model: 'flux-schnell' | 'flux-dev'
  nsfw_level: 0 | 1 | 2  // 0=安全, 1=艺术, 2=自由
}) {
  // 路由到 Replicate/Fal.ai
  const apiKey = params.nsfw_level > 0
    ? process.env.FAL_API_KEY  // Fal 更宽松
    : process.env.REPLICATE_API_KEY

  return await fetch('https://api.fal.ai/flux-dev', { ... })
}

// /src/ai/services/video-service.ts
export async function generateVideo(params: {
  image_url: string
  duration: 3 | 6 | 10
}) {
  // 调用 Wan 2.1 通过 Kie.ai 或自建 ComfyUI
  return await fetch('https://kie.ai/wan2.1', { ... })
}
```

#### B. 生成历史数据表
```sql
-- /src/db/schema.ts 新增
export const generations = pgTable('generations', {
  id: uuid('id').defaultRandom().primaryKey(),
  userId: uuid('user_id').references(() => users.id),
  type: text('type').$type<'image' | 'video'>(),
  prompt: text('prompt'),
  model: text('model'),
  result_url: text('result_url'),  // R2 存储地址
  cost: real('cost'),  // 成本跟踪
  createdAt: timestamp('created_at').defaultNow(),
})
```

#### C. 生成工作台 UI
```tsx
// /src/app/[locale]/studio/page.tsx
export default function StudioPage() {
  return (
    <div className="grid grid-cols-2 gap-4">
      {/* 左侧: 输入区 */}
      <PromptPanel onSubmit={handleGenerate} />

      {/* 右侧: 结果展示 (瀑布流) */}
      <GalleryGrid generations={userGenerations} />
    </div>
  )
}
```

### 3.3 成本优化策略

```
优先队列机制 (根据订阅等级)
├─ Free 用户     → 低优先级队列 (排队 5-10 分钟)
├─ Pro 用户      → 标准队列 (1 分钟内)
└─ Creator 用户  → 极速队列 (10 秒内)

成本控制
├─ 免费用户强制使用 Flux Schnell (便宜)
├─ 付费用户才能用 Flux Dev (质量高)
└─ 视频生成每月限额 (防止滥用)
```

---

## 四、实施时间表 (两周冲刺)

### Week 1: 核心功能 (5 个工作日)

#### Day 1-2: 环境搭建
- [ ] Fork MkSaaS 模板到新仓库
- [ ] 注册 Replicate/Fal.ai/Kie.ai API
- [ ] 配置 Cloudflare R2 存储桶
- [ ] 数据库迁移 (新增 generations 表)

#### Day 3-4: 图片生成链路
- [ ] `/src/ai/services/image-service.ts` 实现
- [ ] Replicate Flux API 集成测试
- [ ] 前端 Prompt 输入框 + 加载动画
- [ ] 图片存储到 R2 + 返回 URL

#### Day 5: 视频生成链路
- [ ] Kie.ai Wan 2.1 API 测试
- [ ] Image-to-Video 流程打通
- [ ] 轮询机制 (TanStack Query)

### Week 2: 打磨与上线 (5 个工作日)

#### Day 6-7: 支付与权限
- [ ] Stripe 订阅流程测试
- [ ] 免费/付费额度逻辑
- [ ] 水印系统 (免费用户)

#### Day 8: UI 优化
- [ ] 移动端适配 (重点!)
- [ ] 暗黑模式主题
- [ ] 加载骨架屏

#### Day 9: 部署与测试
- [ ] Vercel 部署
- [ ] 域名绑定
- [ ] 端到端测试 (5 个用户场景)

#### Day 10: 软启动
- [ ] Product Hunt 发布准备
- [ ] Landing Page SEO 优化
- [ ] 邀请 10 个种子用户内测

---

## 五、关键决策清单 (已确定)

### 5.1 品牌命名 ✅
```
✅ 已确定: Grok Image AI (grokimageai.com)
理由: 精准匹配 "grok image ai" 关键词,抢占流量蓝海
风险: 需透明声明非 xAI 官方,准备品牌迁移预案
```

### 5.2 定价策略 ✅
```
✅ 已确定: 方案 B (保守稳健)
- Free: 5 图/天
- Pro: $19.9/月 无限图 + 50 视频
- Creator: $39.9/月 无限 + 自由模式

理由: 透明订阅制直接打击竞品的代币陷阱,建立信任
```

### 5.3 自由模式策略 ✅
```
✅ 已确定: 方案 A (完全透明)
明确标注 "NSFW Creator Mode",要求年龄验证

理由: 合规优先,长期可持续,避免支付网关封禁风险
```

---

## 六、SEO 冲刺计划 (新增 - 抢占流量窗口期)

### 6.1 关键词策略
**主关键词**:
- grok image ai (主攻)
- grok image generator
- grok ai image
- free grok image

**长尾关键词**:
- grok image vs midjourney
- how to use grok image ai
- grok image api
- grok image free alternative

### 6.2 内容计划 (Day 13 执行)
- [ ] Landing Page 优化 (H1: "Grok Image AI - Free AI Image Generator")
- [ ] Meta 标签优化 (Title, Description, OG Image 包含关键词)
- [ ] 创建 About 页面 (说明独立服务,非 xAI 官方)
- [ ] 创建 5 篇 SEO 博客:
  1. "What is Grok Image AI and How Does it Work?"
  2. "Grok Image vs Midjourney: Which is Better?"
  3. "How to Generate Free AI Images with Grok Image AI"
  4. "Grok Image AI Pricing Guide 2026"
  5. "Is Grok Image AI Official? Everything You Need to Know"

### 6.3 技术 SEO (Day 13 执行)
- [ ] Sitemap.xml 优化 (重点页面优先级调整)
- [ ] 结构化数据标记 (Schema.org - SoftwareApplication)
- [ ] robots.txt 配置
- [ ] Google Search Console 设置
- [ ] 监控 "grok image" 相关查询数据

### 6.4 外链策略 (Day 14+)
- [ ] Product Hunt 发布 (标题包含 "Grok Image AI")
- [ ] Reddit 发布 (r/AI_Art, r/ChatGPT, r/StableDiffusion)
- [ ] Twitter 话题标签 (#GrokImageAI, #AIImageGenerator)
- [ ] Indie Hackers 社区分享

---

## 七、成功指标 (MVP 验证标准)

### 7.1 技术指标
- [ ] 图片生成成功率 > 95%
- [ ] 平均生成时间 < 10 秒 (图片)
- [ ] 移动端 Lighthouse 性能分 > 85

### 7.2 商业指标 (30 天内 - 基于 SEO 红利调整)
- [ ] 注册用户 > 500 (SEO 流量预期增加 5 倍)
- [ ] 付费转化率 > 5%
- [ ] MRR > $1,000 (SEO 红利带来的增长)
- [ ] Google 搜索 "grok image ai" 排名进入前 3

### 7.3 体验指标
- [ ] Net Promoter Score (NPS) > 30
- [ ] 客服响应时间 < 4 小时
- [ ] 零 "scam" 投诉

---

## 八、风险预案

### 8.1 API 成本爆炸
- **触发条件**: 日均生成量 > 10,000 张
- **应对**: 启用严格的 Rate Limiting (每用户每小时最多 50 次)

### 8.2 NSFW 内容投诉
- **触发条件**: 收到投诉邮件
- **应对**:
  1. 所有 NSFW 内容默认 Private (不公开展示)
  2. 提供一键删除功能
  3. 准备好法律免责声明

### 8.3 竞品抄袭
- **触发条件**: grokimagine.ai 开始优化 "grok image" 关键词
- **应对**: 速度为王,快速迭代功能,用体验留住用户

### 8.4 xAI 商标侵权 (新增风险)
- **触发条件**: 收到 xAI 律师函或 Cease & Desist 通知
- **应对**:
  1. 立即在 Landing Page 强化免责声明
  2. 准备域名迁移方案 (备用域名: imageai.tools)
  3. 如需改名,通过邮件通知所有用户并提供迁移引导
  4. 利用用户留存优势 (优质体验),即使改名也能保留用户

---

## 九、下一步行动 (今天就开始)

### 立即执行 (今天就做)
```bash
# 1. 域名配置
# - 确认 grokimageai.com 已指向 Vercel
# - 准备备用域名 imageai.tools

# 2. 创建项目
git clone https://github.com/yourusername/mksaas-template.git grokimageai
cd grokimageai
pnpm install

# 3. 注册必需的 API
# - Replicate: https://replicate.com
# - Fal.ai: https://fal.ai
# - Cloudflare R2: https://dash.cloudflare.com

# 4. 配置环境变量
cp .env.example .env
# 填入:
# REPLICATE_API_KEY=r8_xxx
# FAL_API_KEY=fal_xxx
# R2_BUCKET_NAME=grokimageai-storage

# 5. 准备法律文案
# - 英文免责声明: "Grok Image AI is an independent service, not affiliated with or endorsed by xAI"
# - 中文免责声明: "Grok Image AI 是独立服务,与 xAI 无关"
```

### 已确认的关键决策 ✅
- ✅ 品牌名: Grok Image AI (grokimageai.com)
- ✅ 定价: 方案 B ($19.9/月)
- ✅ NSFW 策略: 方案 A (合规优先)
- ✅ SEO 策略: 主攻 "grok image ai" 关键词

---

## 十、总结

哥,这份调整后的计划核心逻辑是:

1. **SEO 流量红利** - 抢占 "grok image" 关键词蓝海,预期流量增加 5 倍
2. **透明寄生策略** - SEO 寄生但明确声明独立服务,用透明度建立信任
3. **速度为王** - 14 天窗口期内上线,抢在竞品反应前占领市场
4. **体验留存** - 用优质服务和透明订阅制留住用户,即使后期改名也不怕

**关键变化**:
- 品牌从"独立"改为"SEO 寄生 + 透明声明"
- 强化 Day 13 的 SEO 内容创作 (5 篇博客 + 技术 SEO)
- 新增 xAI 商标侵权风险预案
- 成功指标调整为 500 用户 / $1,000 MRR (基于 SEO 红利)

**本质**:
短期抢流量窗口期红利,长期靠体验建立用户忠诚度。
即使 xAI 施压改名,只要用户体验好,用户会跟着我们走。

**时间窗口**:
预计 1-2 个月内竞品会反应过来,必须在此之前占领 Google 前 3 位。

现在立即开始执行,14 天后见。

**这不是计划,这是闪电战。**
