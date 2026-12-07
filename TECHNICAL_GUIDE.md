# 红岩铸魂——3D 文创季网站技术复盘与复用指南

复盘基准为 2026 年 12 月 6 日的 `red-rock-web`，Git 提交 `f1cc4f6`。源码和 SQL 用于核对网站行为，项目开发记录用于核对使用过的 Skills、开发工具和发布过程。

这个网站提供公开作品展和管理员后台。同一模式也适用于校园竞赛、课程作品集和小型展览，访客扫码查看作品，由少量管理员持续维护内容。

## 1. 架构与技术栈

```mermaid
flowchart LR
    G["访客"] --> P["index.html · 首页与作品详情"]
    A["管理员"] --> M["admin.html · 后台"]
    P -->|演示数据| D["data.js"]
    P -->|正式作品查询| DB["Supabase Database · participants"]
    P -->|读取封面| S["Supabase Storage · artworks"]
    M -->|邮箱密码登录| AUTH["Supabase Auth"]
    M -->|授权校验与作品写入| DB
    M -->|封面管理| S
```

GitHub Pages 托管 HTML、CSS、JavaScript 和素材。浏览器通过 Supabase JS SDK 连接托管后端，数据库、认证、文件存储各有明确入口。前端文件直接发布，作品数据更新通过后台完成。历史上也试用过 Netlify。最近一次有记录的 GitHub Pages 发布将 `f1cc4f6` 同步到了 `main`。 [项目 README](./README.md) · [GitHub Pages 发布源说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

| 部分 | 实现 | 入口 |
| --- | --- | --- |
| 公开展览 | HTML、CSS、原生 JavaScript ES Modules。首页内有活动介绍、赛道、作品列表。赛道与筛选按类别文本匹配，详情使用 `?id=作品ID`。 | [index.html](./index.html) · [app.js](./app.js) |
| 管理后台 | 独立 HTML 页面和原生表单，支持邮箱密码登录、参赛者增删改、封面预览与上传。 | [admin.html](./admin.html) · [admin.js](./admin.js) |
| 样式与字体 | `styles.css` 提供全站基础样式，`exhibition.css` 和 `exhibition-scenes.css` 负责展览视觉与场景，`admin.css` 负责后台。标题和校名包含本地 WOFF2 字体子集，页面也从 Google Fonts 加载字体。 | [基础样式](./styles.css) · [展览样式](./exhibition.css) · [场景样式](./exhibition-scenes.css) · [后台样式](./admin.css) |
| 三维展台 | Three.js `0.160.0` 与 `RoomEnvironment` 随站发布，由 Import Map 解析。赛道区 3D 会在接近视口时加载，首帧完成后切换到画布。WebGL 失败时保留静态图，移出视口、标签页隐藏或开启减少动效时暂停连续动画。 | [场景加载](./hero-3d.js) · [模型构建](./3d.js) |
| 分享 | QRCode.js `1.0.0` 由 cdnjs 加载。二维码源地址使用当前站点的路径与作品 ID，浏览器生成可下载的 PNG，并支持复制链接。 | [二维码入口](./index.html) · [分享逻辑](./app.js) |
| 数据访问 | Supabase JS SDK v2 从 jsDelivr 加载。前端适配层将数据库的 `student_id` 转成页面使用的 `studentId`。数据库由 PostgreSQL 保存结构化数据，Auth 和 Storage 负责登录与图片。 | [backend.js](./backend.js) · [schema.sql](./supabase/schema.sql) |
| 批量导入 | Node.js 与内置 `fetch` 调用 Storage 和 Data REST API，读取本地示例并生成导入计划。 | [导入脚本](./scripts/sync-data-to-supabase.mjs) |

仓库中的 `contest-site` 是一份包含 Next.js、Prisma 和 R2 的目录草案。当前可运行网站的入口是根目录下的 `index.html` 和 `admin.html`。 [目录草案](./contest-site)

## 2. 开发中使用的 Skills 与工具

以下用法来自 2026 年 11 月 19 日的后台配置、11 月 24 日的 UI 美化，以及 12 月 5 日至 6 日的视觉与文案修订记录。

| 有开发记录的 Skill | 在本项目里的用法 | 可复用的阶段 |
| --- | --- | --- |
| `landing-page-design` | 参与首页和展览页面的布局、排版、入口设计与响应式调整。 | 做公开页的内容层级、导航和移动端布局。 |
| `hallmark` | 审查并沿用现有页面结构，统一首页、活动介绍、赛道和展览区的图像与样式。 | 对已定型的页面判断应保留的结构和需要调整的细节。 |
| `playwright` | 在浏览器中打开本地预览，切换视口、查看快照、截屏对比和检查页面交互。 | 在上线前检查桌面、移动端、详情深链与关键交互。 |
| `cua-driver` | 辅助操作桌面浏览器及 Supabase Dashboard，进入 SQL Editor、表编辑等界面。 | 通过图形界面配置和检查托管服务。 |
| `documents` | 在文案修订时读取活动策划书，核对活动背景与展览文案。 | 有通知、策划书等 Word 来源时，先核对正式内容。 |

| 开发工具 | 实际用途 |
| --- | --- |
| PowerShell、Git、GitHub | 在 Windows 工作区管理文件、提交代码、维护视觉更新分支和发布分支。 |
| Python `http.server` | 本地通过 HTTP 提供静态文件，便于验证 ES Modules、素材路径和管理页。 |
| Playwright CLI 与 `npx` | 执行浏览器预览和截图。仓库保留桌面及移动端截图、前后对比图和作品计数动图。 [Playwright 截图](./output/playwright/) · [视觉对比图](./output/visual-review/) |
| Python Pillow、fontTools | Pillow 用于裁切、合成和压缩展览图、制作移动端 WebP。fontTools 用于生成或调整书法字、校名的字体子集。 [图片](./assets/images/) · [字体](./assets/fonts/) |
| Supabase Dashboard、SQL Editor | 建表、建立管理员授权名单、配置数据库与存储策略。 |
| Node.js CLI | 检查本地数据并按需执行初始导入。 |

## 3. 数据策略

### 3.1 数据来源与展示

| 情况 | 当前行为 |
| --- | --- |
| 演示环境 | Supabase 配置未通过前端格式检查时，作品页读取 `data.js` 的 `window.PARTICIPANTS`。脚本预演确认基准版本有 8 条示例。 |
| 正式环境 | 有效配置下，页面查询 `public.participants`，按 `created_at` 升序排列。列表和详情共用查询结果。前端根据实际类别生成筛选项，并在内存中匹配姓名、学号、院系、标题和简介。 |
| 空库或查询失败 | 空库显示空结果。请求出错显示“作品资料暂时无法加载”，让正式数据故障可见。 |
| 浏览器内状态 | 访客入口选择和每件作品的 1–5 星评分写入 `localStorage`。评分保存在当前浏览器中，按站点来源（协议、域名和端口）隔离。同一站点的列表和详情读取同一份评分。 |

实现见 [数据样例](./data.js) · [初始化与页面状态](./app.js) · [Supabase 查询](./backend.js)。

### 3.2 数据表、文件与访问权限

| 对象 | 保存内容 | 访问方式 |
| --- | --- | --- |
| `public.participants` | 每条记录关联参赛者及其展示作品，包含稳定文本 `id`、姓名、学号、院系、分类、作品标题、简介、故事、封面 URL、主题色和时间戳。 | 访客和登录用户可读。管理员可新增、修改、删除。更新时触发器维护 `updated_at`。 |
| `public.admin_users` | 有管理员资格的 Supabase Auth 用户 ID。 | 登录用户可查询自己的授权记录。RLS 写入策略调用 `is_site_admin()`，根据当前登录身份复核权限。 |
| `artworks` 存储桶 | 作品封面文件，支持 JPEG、PNG、WebP、SVG，单图上限 10 MB。 | 可公开访问图片 URL。上传、替换及删除要求管理员权限。 |

前端配置文件只使用项目 URL 和公开 `publishable` 或旧版 `anon` key。Auth 识别登录身份，PostgreSQL 和 Storage 的行级安全（RLS）决定实际访问权限。 [数据库策略](./supabase/schema.sql) · [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security) · [API 密钥](https://supabase.com/docs/guides/getting-started/api-keys) · [存储桶](https://supabase.com/docs/guides/storage/buckets/fundamentals)

目前 `participants` 对访客开放整表 `SELECT`，读取策略为 `USING (true)`。作品写入后可被访客查询，`student_id` 也会从接口返回并显示在卡片和详情。复用到校园项目时，应先列清哪些字段允许公开。需要采集学号时，可放入仅管理员可读的私有资料表。需要草稿时，增加发布状态，让公开读取策略只匹配已发布记录，并把草稿图片放入私有存储桶。 [读取与写入策略](./supabase/schema.sql) · [公开卡片与详情](./app.js)

### 3.3 封面更新与数据导入

- **编辑与删除。** 有新封面时，后台先上传到 `{personId}/{随机UUID}.{扩展名}`，再保存记录。记录保存失败时，后台尝试删除刚上传的对象。保存成功后清理旧封面。删除作品时先删除记录，再清理归属于本站存储桶的封面。数据库和存储是两次请求，清理失败时可能留有孤立文件。 [后台保存逻辑](./admin.js)
- **批量初始化。** 脚本检查必填字段、重复 ID 和本地封面扩展名。执行 `--apply` 时先上传本地封面到 `seed/{id}/{文件名}`，外部图片 URL 原样保留，最后按 `id` 批量 upsert。再次导入会用本地数据覆盖相同 ID 的记录，其他 ID 的记录继续保留。批量导入适合初始化，日常作品修改由后台维护。 [同步脚本](./scripts/sync-data-to-supabase.mjs)
- **评分。** 当前评分可用于个人浏览标记。如果新站需要跨设备统计或评委打分，为其增加独立评分表，使用 `作品ID + 投票人ID` 或 `作品ID + 评委ID` 的唯一约束，并为写入和汇总分别定义权限。 [当前评分逻辑](./app.js)

## 4. 复用步骤

1. **先定页面和数据。** 列出首页、作品详情、管理员后台三个入口。确定公开字段、私有字段、分类和作品 ID。若同一参赛者需要提交多件作品，设计独立的作品表并以作品 ID 生成分享链接。
2. **用示例数据做前端。** 用 `data.js` 对齐字段，先做列表、筛选、详情、空结果与二维码，再用 `landing-page-design` 和 `hallmark` 调整排版、图像与移动端。赛道入口与作品分类使用同一套值。
3. **搭建 Supabase。** 在目标项目执行 `schema.sql`，通过 Auth 建立管理员用户并把 ID 写入 `admin_users`。按运营需要配置注册，并在 `supabase-config.js` 填目标项目 URL 和公开 key。 [初始化步骤](./README.md)
4. **准备素材和初始数据。** 题图按桌面和移动端分别压缩，作品封面放 Storage。先运行本地导入预演，再按本节命令导入目标项目。
5. **验证三种角色。** 用 Playwright 测试游客、已登录但未授权的用户、管理员。检查搜索和详情深链、空库与查询失败，以及新增、换图、删除后的公开展示。对匿名和未授权身份验证数据库与存储拒绝写入。移动端额外检查二维码、横向溢出和 3D 备用图。 [Playwright 设备模拟](https://playwright.dev/docs/emulation)
6. **发布并验证公网入口。** 将静态站发布到 GitHub Pages 选定的实际分支与目录。为项目路径保留相对资源链接。用发布后的网址重新下载二维码，在目标用户的网络下用手机扫码检查作品详情、封面和外部依赖。更新页面样式走 Git 发布，更新正式作品走后台。 [GitHub Pages 分支发布](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

当作品库增大时，可以先把搜索、分类、分页移到数据库查询，并让详情通过 ID 单独加载。当前列表和详情都在初始化时发起同一个列表查询。 [当前查询路径](./backend.js) · [详情入口](./app.js)

### 本地命令

在项目根目录运行。单独预览示例时，可在一个独立副本里把 `supabase-config.js` 设为 `window.SUPABASE_CONFIG = {};`。

```powershell
python -m http.server 8000
```

公开页访问 `http://localhost:8000/`，后台访问 `http://localhost:8000/admin.html`。在另一个终端运行导入预演，核对记录和列出的封面路径。预演检查字段和扩展名，实际导入时读取本地封面文件。

```powershell
node scripts/sync-data-to-supabase.mjs
```

确认目标项目后，在导入终端设置 `SUPABASE_SERVICE_ROLE_KEY` 并运行 `node scripts/sync-data-to-supabase.mjs --apply`。项目 URL 来自 `SUPABASE_URL` 或连接配置。脚本按旧版 `service_role` JWT 编写，导入凭据仅供终端使用。若使用新式 `sb_secret_…`，按官方迁移说明调整脚本，使用 `apikey` 请求头传递该密钥。 [同步脚本](./scripts/sync-data-to-supabase.mjs) · [Supabase 密钥迁移](https://supabase.com/docs/guides/getting-started/migrating-to-new-api-keys)

复盘时已通过 JavaScript 语法检查和 8 条示例记录的导入预演。权限与存储行为依据仓库 SQL、前端代码及历史开发记录描述，远端写入测试在目标项目上线时执行。

