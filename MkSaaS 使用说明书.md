# MkSaaS 使用说明书

文档：https://mksaas.com/docs
Vercel 演示站点：https://demo.mksaas.com
Cloudflare 演示站点：https://cf.mksaas.com
部署在dokploy (VPS)：https://do.mksaas.com

https://tweakcn.com

## 网站配置

1. 模板目录结构：Nextjs App Router项目结构，模块清晰，最佳实践

https://mksaas.com/zh/docs/structure

2. 网站核心配置：统一的配置中心，server/client components引用

https://mksaas.com/zh/docs/config

3. 网站配置功能演示：控制不显示Github登录，控制只有暗黑模式

https://mksaas.com/zh/docs/config/website

### 主要功能配置

> MkSaaS模板的网站自定义教程：https://www.youtube.com/watch?v=W0e7B8uajas

#### 模板目录结构

https://mksaas.com/zh/docs/structure

* /content 大部分是 mdx 文件，博客文章/文档里面所有的文档，博客，隐私政策，服务条款等
* messages/ 多语言中英文字符串
* /public 网站的图片资源，如静态文件，图片，视频等，Logo、Favicon、og 图片等
* /scripts 存放脚本文件
  * list-contacts.ts 导出网站中所有用户的 Email 列表
* /src 源代码
  * /src/actions 定义了网站中所有 API 接口
  * /src/ai  AI 生图和 AI 生文的 Demo
  * /src/analytics 谷歌分析、Clarity、Plauible 等
  * /src/app Next.js 14 App Router 所有前端页面，布局，路由等。sitemap.ts 自动生成 sitemap 的脚本文件
  * /src/assets/ 存放静态资源，如字体相关的
  * /src/components 各种功能组件，包括 shadcn/ui, Animate UI 组件，以及各个功能模块业务相关的组件
  * /src/config 网站配置文件，定义了整个网站核心配置的入口
    * website.ts 网站配置，跨客户端共用
    * navbar-config.tsx 导航栏配置
    * footer-config.tsx 页脚-页面底部菜单配置
  * /src/credit 积分
  * /src/db 数据库
  * /src/hooks 定义了一些 React Hooks，如 useToast
  * /src/i18n 多语言国际化
  * /src/lib 定义了网站的工具类
  * /src/mails 定义邮件模块
  * /src/notification 通知，如 Discord 通知
  * /src/payment 支付，主要是 Stripe 支付
  * /src/storage
  * /src/stores
  * /src/styles CSS 样式
  * /src/types 定义网站声明的一些类型
  * /routes.ts 定义整个网站的关键路径

#### 网站核心配置

/src/config/website.tsx

```ts
export const websiteConfig: WebsiteConfig = {
  ui: {
    // UI 设置
  },
  metadata: {
    // 元数据设置
    mode: {
      defaultMode: 'system', // 选择：light、dark、system
      enableSwitch: true,    // 允许用户切换明亮/暗黑模式
    },
    images: {
      ogImage: '/og.png',      // 社交分享的 Open Graph 图片
      logoLight: '/logo.png',  // 明亮模式下显示的 logo
      logoDark: '/logo-dark.png', // 暗黑模式下显示的 logo
    },
    social: {
      github: 'https://github.com/YourOrganization',
      twitter: 'https://twitter.com/YourHandle',
      discord: 'https://discord.gg/your-invitation-code',
      youtube: 'https://youtube.com/@YourChannel',
      // 根据需要添加其他社交平台
    },
    // ...
  },
  features: {
    // 功能设置
    enableUpgradeCard: true, // 升级卡片，默认为 true
    enableUpdateAvatar: true, // 更新头像，默认为 true
    enableAffonsoAffiliate: false, // Affonso 联盟营销，默认为 false
    enablePromotekitAffiliate: false, // PromoteKit 联盟营销，默认为 false
    enableDatafastRevenueTrack: false, // Datafast 收入跟踪，默认为 false
    enableCrispChat: process.env.NEXT_PUBLIC_DEMO_WEBSITE === 'true', // Crisp Chat 网站留言反馈，默认为 true
    enableTurnstileCaptcha: process.env.NEXT_PUBLIC_DEMO_WEBSITE === 'true', // Cloudflare Turnstile 验证码，默认为 false
  },
  routes: {
    // 路由设置，默认为 /dashboard
    defaultLoginRedirect: '/settings/profile', // 默认登录重定向
  },
  analytics: {
    // 分析设置
    enableVercelAnalytics: true,  // 启用 Vercel Web Analytics
    enableSpeedInsights: true,    // 启用 Vercel Speed Insights
  },
  auth: {
    // 认证设置：至少启用一种登录方式，否则用户无法登录
    enableGoogleLogin: true,  // 允许 Google 登录
    enableGithubLogin: true,  // 允许 GitHub 登录
    enableCredentialLogin: true,  // 允许邮箱密码登录
  },
  i18n: {
    // 国际化设置：i18n 多语言支持
    // 键是区域设置代码（例如 en、es、fr）
    // flag 是可选的表情符号，用于直观地表示语言，若不需要，可以留空
    // name 是语言的本地形式显示名称
    // hreflang 是 hreflang 值用于 SEO，更多详情请参阅 ISO 3166-1 alpha-2
    defaultLocale: 'en',
    locales: {
      en: {
        flag: '🇺🇸',
        name: 'English',
        hreflang: 'en',
      },
      zh: {
        flag: '🇨🇳',
        name: '中文',
        hreflang: 'zh-CN',
      },
    // 根据需要添加更多语言
    },
  },
  blog: {
    // 博客设置
    enable: true, // 禁用的话，博客菜单不会显示在导航栏和页脚中，且不会包含在 sitemap，但不会禁止对 /blog 路由的访问
    paginationSize: 6, // 每页显示的博客数量
    relatedPostsSize: 3, // 显示的相关文章数量
  },
  docs: {
    // 文档设置
    enable: true, // 禁用的话，文档菜单不会显示在导航栏和页脚中，且不会包含在 sitemap，但不会禁止对 /docs 路由的访问
  },
  mail: {
    // 邮件设置
    provider: 'resend', // 目前仅支持 Resend
    fromEmail: 'contact@example.com', // 发送邮件的邮箱
    supportEmail: 'support@example.com', // 接收邮件的邮箱
  },
  newsletter: {
    // 邮件订阅设置
    enable: true, // 启用邮件订阅
    provider: 'resend', // 邮件订阅服务提供商，目前仅支持 Resend
    autoSubscribeAfterSignUp: true, // 注册后是否自动订阅
  },
  storage: {
    // 存储设置：如果禁用后台设置界面的更新用户头像功能将不可用
    enable: true, // 是否启用存储
    provider: 's3', // 存储服务提供商，目前仅支持 S3
  },
  payment: {
    // 支付设置
    provider: 'stripe', // 支付服务提供商，目前仅支持 Stripe
  },
  price: {
    // 价格设置
    // https://mksaas.com/zh/docs/config/website#%E4%BB%B7%E6%A0%BC
    plans: {
    free: {
      id: 'free',
      prices: [],
      isFree: true,
      isLifetime: false,
      credits: {
        enable: true,
        amount: 50,
        expireDays: 30,
      },
    },
    pro: {
      id: 'pro',
      prices: [
        {
          type: PaymentTypes.SUBSCRIPTION,
          priceId: process.env.NEXT_PUBLIC_STRIPE_PRICE_PRO_MONTHLY!,
          amount: 990,
          currency: 'USD',
          interval: PlanIntervals.MONTH,
        },
        {
          type: PaymentTypes.SUBSCRIPTION,
          priceId: process.env.NEXT_PUBLIC_STRIPE_PRICE_PRO_YEARLY!,
          amount: 9900,
          currency: 'USD',
          interval: PlanIntervals.YEAR,
        },
      ],
      isFree: false,
      isLifetime: false,
      popular: true,
      credits: {
        enable: true,
        amount: 1000,
        expireDays: 30,
      },
    },
    lifetime: {
      id: 'lifetime',
      prices: [
        {
          type: PaymentTypes.ONE_TIME,
          priceId: process.env.NEXT_PUBLIC_STRIPE_PRICE_LIFETIME!,
          amount: 19900,
          currency: 'USD',
          allowPromotionCode: true,
        },
      ],
      isFree: false,
      isLifetime: true,
      credits: {
        enable: true,
        amount: 1000,
        expireDays: 30,
      },
    },
  },
  },
  credits: {
    // 积分设置
    enableCredits: false,
    enablePackagesForFreePlan: false,
    registerGiftCredits: {
      enable: true,
      credits: 50,
      expireDays: 30,
    },
    packages: {
      basic: {
        id: 'basic',
        popular: false,
        credits: 100,
        expireDays: 30,
        price: {
          priceId: process.env.NEXT_PUBLIC_STRIPE_PRICE_CREDITS_BASIC!,
          amount: 990,
          currency: 'USD',
          allowPromotionCode: true,
        },
      },
      // ... 其他积分套餐 ...
    },
  },
};
```


#### 导航菜单

定义网站头部的导航菜单链接，每个项目都是 NestedMenuItem。

`src/config/navbar-config.tsx`

导航栏支持简单链接和带有嵌套项的下拉菜单。下拉菜单可以包含图标和描述，以提供更丰富的用户体验。

如何改变导航栏的菜单布局？
导航栏的菜单布局定义在 src/components/shared/navbar.tsx 文件中，使用的是 Shadcn UI 中的 [NavigationMenu](https://ui.shadcn.com/docs/components/radix/navigation-menu) 组件。如图所示，如果您想将菜单布局更改为垂直菜单，可以参考 Shadcn UI 文档中的代码。


#### 页脚菜单

`src/config/footer-config.tsx`

定义网站页脚中的链接，每个项目都是 [NestedMenuItem](https://mksaas.com/zh/docs/config#nestedmenuitem)。

页脚链接按列组织，每列都有标题。每列都有一个标题和一个链接列表。这种结构允许按类别清晰地组织链接。


#### 侧边栏菜单

定义后台管理页面的左侧边栏导航菜单，每个项目都是 NestedMenuItem。

`src/config/sidebar-config.tsx`

侧边栏配置类似于导航栏，但专门为仪表盘区域设计。它支持：
* 带图标的顶级链接
* 带嵌套可展开的菜单
* 通过 authorizeOnly 属性实现菜单只有特定角色可见

侧边栏非常适合根据用户角色提供不同的菜单，例如普通用户只能看到仪表盘，管理员可以看到用户管理页面等。


#### 头像按钮下拉菜单

`src/config/avatar-config.tsx`

定义用户头像下拉菜单中的菜单项，每个项目都是 MenuItem。

头像配置定义了用户点击个人头像时出现的下拉菜单。通常包括以下链接：

* 积分余额（通过 enableCredits 在 website.tsx 中启用）
* 用户仪表盘
* 账户设置
* 账单/订阅管理
* 退出登录选项（已默认配置，无需额外配置）

此菜单为用户提供特定功能的快速访问，而不会使主导航变得混乱。


#### 社交媒体

管理网站上显示的社交媒体链接，每个项目都是 MenuItem。

`src/config/social-config.tsx`

它根据 website.tsx 配置中提供的 URL 动态生成社交媒体链接，确保配置和向用户显示的内容之间的一致性。


#### 价格计划

返回带有翻译内容的价格计划，为每个计划添加翻译内容。

`src/config/price-config.tsx`

> 何时将价格计划或价格设置为禁用？
> 当价格计划不再对新客户开放，但您需要为已购买的现有用户保留它时，可将价格计划设置为 disabled: true。
当特定价格不再可用，但该价格的现有订阅者仍应能够在账单页面中看到它时，可将价格设置为 disabled: true。


#### 积分套餐

https://mksaas.com/zh/docs/config/credits

扩展在 website.tsx 中定义的积分套餐，添加翻译内容。

`src/config/credits-config.tsx`

```ts
// 返回带有翻译内容的积分套餐
export function getCreditPackages(): Record<string, CreditPackage> {
  const t = useTranslations('CreditPackages');
  const creditsConfig = websiteConfig.credits;
  const packages: Record<string, CreditPackage> = {};

  // 为每个套餐添加翻译内容
  if (creditsConfig.packages.basic) {
    packages.basic = {
      ...creditsConfig.packages.basic,
      name: t('basic.name'),
      description: t('basic.description'),
    };
  }
  ...
}
```

问：website.tsx 中的价格配置和 price-config.tsx 中的价格计划有什么区别？

答：website.tsx 文件定义了价格计划的基本信息，不包括特定于语言环境的信息，而 price-config.tsx 文件通过添加翻译内容来显示这些价格计划。

拆开来的原因是 price-config.tsx 文件只能在客户端组件中使用，而 website.tsx 文件既可以在服务器端组件中使用，也可以在客户端组件中使用。



### 其他功能配置

> MkSaaS模板的其他功能配置教程：https://www.youtube.com/watch?v=H9UsdyP7XXA

#### 用户管理

#### 统计分析：https://mksaas.com/zh/docs/analytics

#### 通知

支持 Discord+飞书

https://mksaas.com/zh/docs/notification

接收通知：新的订单的 discord 通知
https://mksaas.com/zh/docs/notification

1. 支持discord和飞书通知，配置简单，创建频道，复制webhook配置到环境变量

2. 推荐discord，操作简单，构建产品的专属频道，用于接收产品的所有重要通知

https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks

#### 聊天框

1. 聊天框：Crisp Chat 网站留言反馈
https://mksaas.com/zh/docs/chatbox

2. Crisp Chat：支持用户在网站上留言反馈，管理员在后台回复用户的咨询，支持配置知识库
https://app.crisp.chat/

#### 验证码

https://mksaas.com/zh/docs/captcha

验证码：Cloudflare Turnstile 验证码
https://mksaas.com/zh/docs/captcha

Cloudflare Turnstile：安全可靠，保护网站免受攻击和滥用，目前主要用于注册和登录场景

https://dash.cloudflare.com/b84ee5b2c0cdee9b0371c366945b0ab1/turnstile


#### 联盟营销

联盟营销：PromoteKit + Affonso
https://mksaas.com/zh/docs/affiliates

1. 联盟营销是一种不错的产品宣传和盈利模式，建议在产品成熟之后可以上线联盟营销，持续获得收入

https://x.com/indie_maker_fox/status/1883741742689882485

2. MkSaaS支持PromoteKit和Affonso，如果你是选择其中之一，那么只需要配置一个环境变量即可

Affonso：一次性支付$99美刀，在营销收入没有到达$10K之前，不需要再付费了

https://mksaas.link/affonso

PromoteKit：按年订阅每月$29美刀，特点是后台操作界面简单，比Affonso简单

https://mksaas.link/promotekit

#### 企业邮箱

企业邮箱：Resend + Cloudflare + Gmail
1. 用户在网站contact页面留言，以邮件的形式发到supportEmail (企业邮箱)

https://demo.mksaas.com/contact

2. Resend绑定域名，Cloudflare配置邮件转发，Gmail收发邮件 (免费，稳定)

📚 参考资料：

https://mksaas.me/blog/email

https://www.youtube.com/watch?v=zL-i54BrS2w


#### 接收邮件

https://mksaas.com/zh/docs/newsletter

#### AI 功能

AI 功能：Vercel AI SDK + AI 生文 + AI 生图
https://mksaas.com/zh/docs/ai

Vercel AI SDK：https://www.youtube.com/watch?v=mojZpktAiYQ

1. AI 功能使用的是 Vercel AI SDK v5，所有主流 AI 模型的适配器

关于AI SDK的功能介绍推荐看这个视频，博主Matt是个技术专家

https://www.youtube.com/watch?v=mojZpktAiYQ

2. AI 生文：支持抓取任意网站内容，并使用 AI 模型对内容进行总结

https://demo.mksaas.com/ai/text

3. AI 生图：支持根据提示词，利用各种 AI 模型生成图像

https://demo.mksaas.com/ai/image

#### 同步代码

更新代码：如何高效同步模板代码
https://mksaas.com/zh/docs/updates

1. 同步代码：配置upstream、fetch 远端仓库、合并分支

正确：创建开发分支，构建部署测试通过，合入main分支

2. 代码同步之后，检查并更新依赖项、数据库schema等

3. 如果数据库schema有冲突怎么办？

目前建议先去掉同步代码带来的migration文件，只保留数据库schema的更新，

同步更新到数据库schema文件，再重新执行 `pnpm db:generate` 和 `pnpm db:migrate`

---

## 自定义配置

### 元数据

https://mksaas.com/zh/docs/metadata


### 字体

https://mksaas.com/zh/docs/fonts


### 主题

https://mksaas.com/zh/docs/themes


### 图片

https://mksaas.com/zh/docs/images


### 国际化

https://mksaas.com/zh/docs/i18n


### 博客

https://mksaas.com/zh/docs/blog


### 文档

https://mksaas.com/zh/docs/docs


### 组件

https://mksaas.com/zh/docs/components


### 页面

https://mksaas.com/zh/docs/pages


### 落地页

https://mksaas.com/zh/docs/landingpage


### 用户管理

https://mksaas.com/zh/docs/usermanagement


---

## 注册登录

### **身份验证**

https://mksaas.com/zh/docs/auth

### 注册登录：better auth + Google登录

https://mksaas.com/zh/docs/auth

1. better auth，开源免费，使用简单，插件机制，易于扩展

https://www.better-auth.com/docs/introduction

Google OneTap、Magic Link、手机号登录都可以扩展支持

2. Google登录：本地开发时登录失败，确保梯子开启tun模式

Mac系统推荐使用Clash Verge

3. Github登录：新建2个应用，开发环境 + 线上环境

### 邮件：邮箱密码注册登录 + 邮件订阅

MkSaaS 使用 Resend 进行邮件发送，使用 React Email 创建美观的邮件模板。这种组合为您的应用程序提供了现代化、开发者友好的邮件通信方式。

#### 邮箱注册登录

https://mksaas.com/zh/docs/email

支持社媒登录的账号通过重置密码的流程转为使用邮箱登录

https://mksaas.com/zh/docs/email

#### 邮件模板

本地开发环境中直接预览邮件内容，支持多语言，新增邮件模板

#### 邮件订阅

定期发送邮件，让客户感觉到产品在持续更新迭代，建立信任感

https://mksaas.com/zh/docs/newsletter

---
## 支付

### 支付：stripe 订阅制支付 + 一次性支付

https://mksaas.com/zh/docs/payment

1. MkSaaS默认支持stripe支付，将来会扩展支持creem支付 (或者stripe自己的新支付产品)

⭐ 个人账号可通过护照+港卡注册，企业账号可通过stripe atlas先注册美国公司再注册账号

https://mksaas.link/pay

2. stripe相关的环境变量，注意区分 测试环境 (test/sandbox) 和 线上环境，环境变量要修改

3. 本地测试，创建sandbox，创建产品和价格，使用stripe cli转发事件，以便测试支付流程

https://mksaas.com/zh/docs/payment#webhooks

4. 开启客户门户，查看订单历史，用户可以切换price plan，演示从按月订阅切到按年订阅

https://mksaas.com/zh/docs/payment#%E8%AE%BE%E7%BD%AE

---

## 统计分析

https://mksaas.com/zh/docs/analytics

统计分析：Google + Plausible 分析：https://mksaas.com/zh/docs/analytics

1. 非自部署推荐 Google analytics：新建Property，填写基本信息，获取ID

https://analytics.google.com/

2. 自部署推荐 Plausible：自建的Plausible实例，需额外配置统计脚本的链接

https://pa.indieapp.site/sites/new?flow=provisioning

3. 其他工具推荐 DataFast，marc的产品，方便追踪每一单收入的流量来源

https://mksaas.link/datafast

4. 在本地开发环境，统计分析功能默认是禁用，即只统计线上对网站的访问


---

## 数据库

https://mksaas.com/zh/docs/database

数据库架构
![alt text](database.png)

主要介绍的是 Postgres 类型数据库的创建和配置，即如果你使用的是 main 分支或者 cloudflare 分支，请参考本文档。

如果你使用的是 cloudflare-d1 分支，即使用 Cloudflare D1 数据库，请参考 [Cloudflare 部署（使用 D1 数据库）](https://mksaas.com/zh/docs/deployment/cloudflare-d1)。

ORM选择的是Drizzle，简单高效，支持各种类型数据库和运行环境，建议读下文档，熟悉常用命令。

```bash
pnpm  run db:generate
pnpm  run db:migrate
```

MkSaaS模板默认支持Postgres数据库，如果想要用MySQL、SQLite、MangoDB数据库需自定义。

本地和远程数据库的创建和初始化
https://mksaas.com/zh/docs/deployment/cloudflare

1. cloudflare分支在本地开发需要安装Postgres数据库  （目前强制要求）

https://mksaas.com/zh/docs/database#%E8%87%AA%E6%89%98%E7%AE%A1-postgresql

1.1 以Docker方式启动Postgres数据库服务  （推荐使用OrbStack）

https://orm.drizzle.team/docs/guides/postgresql-local-setup

1.2 电脑本地安装并启动Postgres数据库服务 （推荐使用Postgres.app）

https://www.postgresql.org/download/

2. 远程数据库创建，推荐使用neon，将数据库连接的URL保存到环境变量文件中

3. 连接数据库的工具：推荐 Navicat Premium Lite 或者 Drizzle Studio Gateway

https://www.navicat.com/en/products/navicat-premium-lite

http://gateway.drizzle.team/

2.1 创建完成本地数据库之后，需要初始化数据库

2.2 创建完成远程数据库之后，需要初始化数据库

https://mksaas.com/zh/docs/database

4. 对远程数据库执行hyperdrive绑定，更新wrangler配置，在设置中禁用cache

注：禁用cache的原因是它在积分制功能中引入了新的问题，如果将来可以开启我会更新文档

https://dash.cloudflare.com/b84ee5b2c0cdee9b0371c366945b0ab1/workers/hyperdrive

---

## 环境变量

配置环境变量 + 本地开发和构建测试
https://mksaas.com/zh/docs/deployment/cloudflare

1. 配置环境变量，参考部署在vercel的视频，按需配置必要的环境变量

注：为了简化演示，本视频直接复用之前mksaas-video项目的环境变量

注：环境变量保存在.env和.dev.vars文件，请保持文件命名跟视频一致

https://mksaas.com/zh/docs/env

2. 更新wrangler配置文件中的name，执行pnpm run cf-typegen等命令

3. 本地测试时，只能使用本地数据库 (本地cloudflare worker环境不支持远程数据库)

① 执行pnpm run dev的话，以普通的nodejs运行环境运行，本地服务端口使用3000

NEXT_PUBLIC_BASE_URL="http://localhost:3000"
DATABASE_URL="postgresql://postgres:video@localhost:5437/postgres"
② 执行pnpm run preview的话，以cloudflare worker环境运行，本地服务端口使用8787

NEXT_PUBLIC_BASE_URL="http://localhost:8787"
DATABASE_URL="postgresql://postgres:video@localhost:5437/postgres"

4. 本地执行preview命令下运行，修改代码不会立即生效，需重新执行preview才行

注：以修改网站主题颜色为例，所以执行preview命令不是日常开发时最佳的使用方式

5. 最佳实践：平时开发使用pnpm run dev命令，测试部署才执行pnpm run preview

或者，如果cloudflare worker线上环境下出现问题，则在本地执行preview进行复现

https://opennext.js.org/cloudflare/howtos/dev-deploy

## 存储：Cloudflare R2配置，上传图片

https://mksaas.com/zh/docs/storage

1. 用户更换头像功能涉及到文件存储，如果去掉这个功能，那么可以不用配置存储

```bash
websiteConfig.features.enableUpdateAvatar=false
```

2. 存储模块支持任何兼容S3接口的服务，推荐Cloudflare R2，容量和流量免费够用

https://github.com/good-lly/s3mini

3. 我没有验证Amazon S3，有验证过的朋友可以给我一个反馈，确认文档没有问题

最佳实践
* 文件组织：使用文件夹按类型或用途组织文件（例如 uploads/images、documents/contracts）
* 文件大小限制：设置合理的文件大小限制以防止滥用
* 文件类型验证：在客户端和服务器端验证文件类型以确保安全

---

## 落地页

### AI 自动生成

原理：MkSaaS模板内置大量美观的落地页组件，告诉Cursor/Kiro组件在哪里，让它根据图片去找最合适的，然后拼接 (搭积木) 出落地页就行了。

```
基于提供的 landing page 的页面结构图，分析它的各个模块特点，从 src/components/tailark/preview 目录的各个模块中，找到最符合图片要求的那个组件，然后在 src/components 目录下新建 landing 目录，将符合要求的组件源码复制过来，定义为一个新组件，最后生成一个新页面，直接引用这些组件拼接而成，页面路径是 /landing
```

---

## 代码同步更新

https://mksaas.com/zh/docs/updates

```markdown
# 获取最新更改
git fetch upstream

# 为更新创建新分支
git checkout -b update-mksaas
# 合并更改（如有必要解决冲突）
git merge upstream/main
```

若有数据库表结构更新，需要执行

```bash
pnpm run db:migrate
```

更新后测试

```bash
# 运行开发服务器
pnpm run dev

# 运行代码检查和格式化
pnpm run lint
pnpm run format

# 构建
pnpm run build
```

Biome 配置文件 biome.json

---

## MkSaaS模板的支付模块的方案和流程

https://mksaas.com/zh/docs/payment

https://www.youtube.com/watch?v=zaM8ubnDGqY

支付：新版本的技术实现方案
20250914更新：目前MkSaaS模板中的支付模块实现方案跟视频录制时所说的略有差异，具体参见下面的消息：

https://discord.com/channels/1300839113142046730/1300839113594769431/1416793186332049542

主要改动点：

1. payment表格新增paid字段，标识这次支付是否真的完成，如果收到invoice.paid事件就会标记paid为true，支付确认界面是以支付记录存在且paid=true为判断依据。

2. 创建payment记录的时机也有变更，checkout session completed事件会创建payment记录，此时paid字段是false，其他字段会根据订阅制还是一次性支付填充信息。

3. 改动原因：旧版本在0元购的场景下，收到invoice.paid事件时，没有payment_intent字段，没法拿到原来checkout session中的信息，只能通过customerId+time模糊查询， 我认为模糊查询不稳妥，而另外新增表格关联invoice和checkout session会增加太多复杂度，所以复用payment表修改了生成支付记录的时机，同时payment表新增paid字段。

4. 当前这个方案是跟cc、cursor、GPT 5、perplexity 等反复沟通之后得到的，实现过程也是千小心万小心，最后自测了10个核心场景没有问题，所以合入主干，建议同步更新。

最佳实践
* 保护 API 密钥：永远不要在客户端代码中暴露您的 Stripe 密钥
* 验证 Webhook 签名：始终验证 Webhook 事件的签名
* 优雅处理错误：当支付失败时提供用户友好的错误消息
* 彻底测试 Webhooks：确保所有 Webhook 事件都得到正确处理

---

1. Stripe最佳实践的参考资料：https://github.com/t3dotgg/stripe-recommendations

几乎所有开源的SaaS模板都有类似的问题，SaaS网站接入Stripe主要解决需要下面3个问题：

webhook事件很多：要选择正确的事件进行监听和处理

事件顺序可能是乱的，时间是不确定的：要兼容，要等待

事件可能重复触发：处理逻辑要考虑幂等性，避免重复处理

2. 旧版本的支付方案

视频教程：https://mksaas.link/mksaas-video

支付文档：https://mksaas.com/zh/docs/payment

监听事件：

checkout.session.completed： 用户在 Checkout Session 已经完成支付

customer.subscription.created：创建订阅

customer.subscription.updated：更新订阅

customer.subscription.deleted：删除订阅

潜在问题：checkout.session.completed事件达到时，并不总是意味着支付真的成功了！

原因是某些支付方式需要时间来处理和确认，如果支付最终失败或被取消，这个事件仍可能触发！

但是旧方案在checkout.session.completed时会创建新的payment记录，标记用户支付完成。

3. 新版本的支付方案

新版本流程图：https://www.mermaidchart.com/app/projects/1d503e36-c998-4e95-9fc2-a9345c485fb5/diagrams/fc67ca8d-efed-4dd0-8579-590317333b83/version/v0.1/edit

新版本流程演示：https://demo.mksaas.com/dashboard

变更1：新增监听事件：

invoice.paid：收到这个事件才表示真正的完成了支付！才能更新订阅状态和发放积分

变更2：新增支付确认页面：

checkout支付完成后，跳转到支付确认页面，待确认成功后重定向回账单或积分页面

变更3：新增数据库字段：

payment表增加invoiceId字段，记录成功支付的发票编号，编号值唯一避免重复处理

解决方案：

①  checkout.session.completed和customer.subscription.created事件不再创建payment记录，

只有收到invoice.paid事件时，才创建payment记录保存到数据库，更新用户的订阅状态或者发放积分。

为什么不用invoice.payment_succeed事件？因为它不包括0元购（例如使用优惠券支付）等场景。

②  事件时机是不确定的：引入支付确认界面，每隔2s轮询检查payment记录是否已生成，最多检查时长是 1 分钟。

确认方式是通过payment记录中的session id，，支付确认界面的地址是/payment?session_id=xxx&callback=yyy，

如果payment记录已生成，那么就自动跳转到对应的页面，可能是账单界面(/billing)，可能是积分界面(/credits)。

③  事件可能重复触发：能用session id吗？不能！因为订阅自动续订的时候，invoice.paid事件是没有session id的。

虽然没有session id，但是一定有invoice id，所以在payment表中新增invoice id字段，记录发票编号，数值唯一。

invoice id字段设置为唯一的话，就可以确保数据库不可能插入2条相同invoice id的payment记录，也就做到去重。

4. 源码探索

整个流程中各个模块解耦，代码命名保持一致性：

/pricing：PricingPage + PricingCard

/payment：PaymentPage + PaymentCard

/billing：BillingPage + BillingCard

/credits：CreditsPage + CreditsCard

5. 模板的局限性

不可能考虑到任何的场景，如果产品的价格方案比较复杂，请一定阅读源码，在完全理解的基础之上进行定制

产品的价格计划的变化，有可能对支付模块造成影响，尽可能减少变化，设置原计划为disabled，再新增计划

6. 如何更新？

同步代码文档：https://mksaas.com/zh/docs/updates

同步最新代码，更新依赖和数据库，更新stripe webhook监听事件

其他配置无须修改，本地测试验证通过，即可提交到云端部署上线

---

## MkSaaS模板的积分模块配置教程

https://mksaas.com/zh/docs/credits

https://www.youtube.com/watch?v=kSCyFQRjCBI

积分制：开启和配置积分制模块

功能齐全，配置灵活，模块化的积分系统，建议 AI SaaS 直接开启，如有需要可自行定制

1. 积分制功能架构图，3种积分操作：消费积分 + 获取积分 + 积分过期

2. 开启积分制：在website config中开启积分

代码重构，将Billing和Credits解耦，在关闭积分制功能时代码更加干净

3. 订阅制+积分包：模板默认的收费组合形式

去掉订阅制，那么就是纯卖积分包；去掉积分包，那么就是纯卖订阅制

4. 定时任务：注意通过设置基础的账号密码确保接口的安全

cron-job：配置简单，可以看到历史，耗时限制在30s以内

n8n：配置简单，可以看到历史，方便修改，需要有n8n实例

使用dokploy、Github actions都可以，可能在配置和监控上没有前面2种方式方便

5. 演示：

积分相关界面，积分余额，积分记录，

新用户注册送积分，免费用户送积分，

订阅发放积分，购买积分套餐，消费积分

1. registerGiftCredits：注册时是否赠送积分、赠送的积分数量和有效期

适用于给新用户体验产品功能的初始积分

2. enablePackagesForFreePlan：是否允许免费用户购买积分套餐，默认是不允许的

默认只有付费的订阅用户可以购买积分套餐，类似手机套餐，当月套餐内的流量不够就额外购买流量套餐

3. 配置产品价格计划中的积分：针对产品的每个价格计划，配置积分数量和有效期

如果是免费价格计划，设置的积分是每个月赠送给免费用户的积分数量；

如果是按月/年订阅计划，设置的积分是每个月发放给订阅用户的积分数量；

如果是终身价格计划，设置的积分是每个月发放给订阅用户的积分数量；

---

## 定时任务

https://mksaas.com/zh/docs/cronjobs

## 部署

### 部署：Vercel / Cloudflare / Dokploy

1. 本地开发环境 和 线上运行环境，有很多环境变量是需要修改的

https://mksaas.com/zh/docs/env

🚨 主要是 NEXT_PUBLIC_BASE_URL、社媒登录和支付的key 等

2. Vercel部署：main分支，部署简单，适用于早期快速上线验证

https://mksaas.com/zh/docs/deployment/vercel

示例： https://demo.mksaas.com

实际项目： https://mksaas.com

3. Cloudflare部署：切cloudflare分支，后续录制单独视频细说

https://mksaas.com/zh/docs/deployment/cloudflare

🚨 注：MkSaaS构建产物已超过3M，需付费Worker Paid Plan，$5/月

示例： https://cf.mksaas.com

实际项目： https://haitang.app

4. Docker部署：项目内置Dockerfile，配置基于Dockerfile构建

https://mksaas.com/zh/docs/deployment/docker

示例： https://do.mksaas.com

### Vercel

https://mksaas.com/zh/docs/deployment/vercel

重要环境变量：NEXT_PUBLIC_BASE_URL

NEXT_PUBLIC_BASE_URL 环境变量用于设置应用程序的基础 URL。

如果您要部署到自定义域名 (例如，https://=YOUR-DOMAIN.com)，您需要按照自定义域名部分的步骤将 NEXT_PUBLIC_BASE_URL 环境变量设置为自定义域名，然后在部署成功后使用自定义域名访问您的应用程序。

如果您没有自定义域名，可以使用 Vercel 提供的域名。例如，如果您的项目部署到 https://your-project.vercel.app，您需要将 NEXT_PUBLIC_BASE_URL 环境变量设置为 https://your-project.vercel.app。

但是 Vercel 提供的域名在成功部署后才可用，所以您需要在部署成功后将 NEXT_PUBLIC_BASE_URL 环境变量设置为 Vercel 提供的域名。然后重新部署项目以使环境变量生效。之后，您可以使用 Vercel 提供的域名访问您的应用程序。

* 自定义域名

* 更新环境变量
* 自动部署：Vercel 在以下情况下提供自动部署功能：
  * 推送代码到主分支
  * 创建新的 Pull Request
  * 推送到启用预览部署的分支
  每个 Pull Request 都会获得一个唯一的预览 URL，允许您在合并到主干分支 (通常是 main 分支) 之前进行测试。

### Docker 部署

https://mksaas.com/zh/docs/deployment/docker

```Dockerfile
# syntax=docker/dockerfile:1
FROM node:20-alpine AS base

# Install dependencies only when needed
FROM base AS deps
# Check https://github.com/nodejs/docker-node/tree/b4117f9333da4138b03a546ec926ef50a31506c3#nodealpine to understand why libc6-compat might be needed.
RUN apk add --no-cache libc6-compat
WORKDIR /app

# Install dependencies
COPY package.json pnpm-lock.yaml* ./
# Copy config files needed for fumadocs-mdx postinstall
COPY source.config.ts ./
COPY content ./content
RUN npm install -g pnpm && pnpm i --frozen-lockfile

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Next.js collects completely anonymous telemetry data about general usage.
# Learn more here: https://nextjs.org/telemetry
# Uncomment the following line in case you want to disable telemetry during the build.
# ENV NEXT_TELEMETRY_DISABLED 1

RUN npm install -g pnpm \
  && DOCKER_BUILD=true pnpm build

# Production image, copy all the files and run next
FROM base AS runner
WORKDIR /app

ENV NODE_ENV=production
# Uncomment the following line in case you want to disable telemetry during runtime.
# ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public

# Set the correct permission for prerender cache
RUN mkdir .next
RUN chown nextjs:nodejs .next

# Automatically leverage output traces to reduce image size
# https://nextjs.org/docs/advanced-features/output-file-tracing
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT=3000
ENV HOSTNAME="0.0.0.0"

# server.js is created by next build from the standalone output
# https://nextjs.org/docs/pages/api-reference/next-config-js/output
CMD ["node", "server.js"]
```

```.dockerignore
.cursor
.claude
.conductor
.kiro
.github
.next
.open-next
.source
.vscode
.git
.wrangler
.dockerignore
node_modules
**/node_modules
Dockerfile
LICENSE
```

使用 Docker 在本地运行
如果您的本地机器上安装了 Docker 并想在本地运行您的 MkSaaS 网站以测试 docker 镜像，只需从项目根目录运行以下命令：

```bash
docker build . --no-cache -t mksaas-template
docker run -p 3000:3000 mksaas-template
```

现在您可以将 MkSaaS 网站部署到任何支持 docker 镜像的服务器。

参考资料
Dokploy Documentation: https://dokploy.com/docs
Dokploy 部署教程:https://mksaas.me/blog/dokploy

### Cloudflare 部署(使用 PG 数据库)

https://mksaas.com/zh/docs/deployment/cloudflare

### Cloudflare (使用 D1 数据库)

https://mksaas.com/zh/docs/deployment/cloudflare-d1


### Cloudflare 部署

MkSaaS模板的Cloudflare部署教程：https://www.youtube.com/watch?v=ThSoHVq1bEM

cloudflare分支部署到CF Worker
https://mksaas.com/zh/docs/deployment/cloudflare

📢 注：不建议编程初学者部署在cloudflare上，请直接在vercel上部署，节省时间

📢 注：必须先把前面部署在vercel上的视频看完，环境变量的配置本视频不再赘述

1. 部署到 Cloudflare Workers 上需要使用 cloudflare 分支而不是 main 分支

分支模型：核心分支是main和cloudflare分支，其他功能开发分支都在dev/xxx

https://github.com/MkSaaSHQ/mksaas-template/tree/cloudflare

2. cloudflare分支包含 OpenNext.js 配置（针对 Cloudflare 特定平台的适配）

https://opennext.js.org/cloudflare

3. Cloudflare Worker 有部署文件的大小限制，免费计划的上限只有 3 MB，

MkSaaS模板默认已经超过3M，需每月付费$5，部署文件大小上限为 10 MB

https://developers.cloudflare.com/workers/platform/limits/#account-plan-limits

4. 如果开始使用main分支部署在vercel，等流量大了再迁移到cloudflare，是否可行？

可行，先用main分支，等迁移时同步下面PR的代码，将来同步cloudflare分支

https://github.com/MkSaaSHQ/mksaas-template/pull/47/files

目前(20250808)这个PR共涉及到10个文件的修改，变更并不算多，迁移耗时可接受

5. 拉取代码，安装依赖，安装Wrangler CLI，登录Cloudflare账号

---

部署到Cloudflare Worker + 自动部署
https://mksaas.com/zh/docs/deployment/cloudflare

1. 新建worker项目，配置名称，要求name跟wrangler.jsonc中name保持一致

2. 构建命令留空，部署命令填 pnpm run deploy，构建环境变量只配置URL，触发构建

注：等待构建部署完成，演示落地页、文档页等界面

注：Cloudflare部署的耗时是远大于Vercel部署耗时，一般需要7-8分钟，并且不稳定

3. 配置worker运行时的环境变量，有2种方式：

① 手动在worker设置中添加环境变量，Cloudflare dashboard很卡，比较耗时，

② 复制.env文件到新文件.env.production，部分环境变量修改为线上环境的值，

执行 wrangler secret bulk .env.production命令，将环境变量批量上传到dashboard，

https://developers.cloudflare.com/workers/wrangler/commands/#secret-bulk

注：如果只是新增或者更新几个环境变量，那么可以使用secret put命令

https://developers.cloudflare.com/workers/wrangler/commands/#put

注：等待构建部署完成，演示邮箱注册+登录的流程

4. 如果想要本地构建部署到cloudflare worker，执行pnpm run deploy

注：有些情况下你可能需要本地构建部署，比如线上构建失败、线上构建耗时等

5. 建议开启worker的日志功能，这样才能看到网站后台日志，便于日后跟踪问题

📢 注：构建环境变量只配置URL，不确定是否足够，如果遇到问题，请以文档为主
📢 注：不建议编程初学者部署在cloudflare上，请直接在vercel上部署，节省时间
📢 注：必须先把前面部署在vercel上的视频看完，环境变量的配置本视频不再赘述
📢 注：如果按照上面的流程部署遇到问题可在Discord群交流，也欢迎提出改进建议


---

## 给编程初学者们推荐的入门资料

1. React入门教程 (Vercel出品)

https://nextjs.org/learn/react-foundations

2. Nextjs入门教程 (Vercel出品)

https://nextjs.org/learn

3. 其他工具库文档

https://mksaas.com/zh/docs/ide

例如，better auth文档

https://www.better-auth.com/docs/introduction

例如，drizzle ORM文档

https://orm.drizzle.team/docs/overview

甚至，阅读cursor文档（内功不够，手拿屠龙宝刀也没用）

https://cursor.com/docs

4. 配合AI助手，边学边做，不懂就问，事半功倍

谨记：不积跬步，无以至千里；不积小流，无以成江河

⭐ 搞独立开发上线网站出海挣钱，没有捷径，脚踏实地，步步为营
