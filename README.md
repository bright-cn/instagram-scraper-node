[![使用 Instagram 爬虫工具 API 抓取 Instagram 数据：个人资料、帖子、短视频和搜索结果。按 URL 和用户名采集或发现。免费开始使用。](.github/banner.png)](https://www.bright.cn/products/web-scraper/instagram?utm_source=github)

# 适用于 Node.js 和 JavaScript 的 Instagram 爬虫工具

[![实时检查](https://github.com/bright-cn/instagram-scraper-node/actions/workflows/live.yml/badge.svg)](https://github.com/bright-cn/instagram-scraper-node/actions/workflows/live.yml) [![上次验证](https://img.shields.io/badge/last%20verified-4%20Nov%202026-brightgreen)](https://github.com/bright-cn/instagram-scraper-node/actions/workflows/live.yml) <!-- verified: rewritten by the daily run -->

[快速入门](#如何使用-nodejs-抓取-instagram-数据) · [无需登录](#无需登录或访问令牌即可抓取-instagram) · [CLI](#批量-instagram-抓取-cli) · [端点](#抓取-instagram-帖子个人资料短视频和评论) · [数据](#instagram-帖子数据字段json) · [错误](#instagram-抓取工具错误) · [MCP 和 Claude Code](#instagram-mcp-服务器和-claude-code-技能) · [免费点数](#这个-instagram-爬虫工具免费吗) · [文档](https://docs.brightdata.com/products/scrapers/instagram/introduction) · [支持](#支持)

使用 JavaScript 将 Instagram 个人资料、帖子、短视频和评论获取为 JSON。无需登录 Instagram，也无需浏览器。基于 [Bright Data Instagram 爬虫工具 API](https://www.bright.cn/products/web-scraper/instagram?utm_source=github) 构建。

使用 [Bright Data JavaScript SDK](https://github.com/bright-cn/bright-data-sdk-js)。完整 API 文档：[Instagram 爬虫工具 API](https://docs.brightdata.com/products/scrapers/instagram/introduction)。

此外还提供：用于抓取帖子的单命令 CLI，以及完全不需要 JavaScript 的 [Bright Data CLI](#instagram-mcp-服务器和-claude-code-技能)。

## 如何使用 Node.js 抓取 Instagram 数据

需要 Node 20 或更高版本。此软件包使用 ESM，因此请使用 `import`，而不是 `require`。

```bash
npm install @brightdata/sdk
export BRIGHTDATA_API_TOKEN=YOUR_API_KEY
```

从 [Bright Data 控制面板](https://www.bright.cn/cp/setting/users)获取令牌。此 SDK 不会读取 `.env` 文件；Node 可通过 `node --env-file=.env yourscript.mjs` 为其加载该文件。

你也可以跳过令牌。运行一次 `npx -p @brightdata/cli bdata login`：它会打开浏览器，此后 SDK 会自行找到已存储的凭据，供你以及在该终端中工作的任何编码智能体使用。智能体无法点击完成登录，因此请先自行操作。同一个 CLI 也可以直接抓取 Instagram；请参阅 [Instagram MCP 服务器和 Claude Code 技能](#instagram-mcp-服务器和-claude-code-技能)。

还没有账户？[创建账户](https://www.bright.cn/cp/start)；新账户[每月可获得 5,000 个免费点数](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier)。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.instagram.discoverPostsByProfileURL(
  [{ url: "https://www.instagram.com/nasa/", num_of_posts: 5 }],
  { includeErrors: true },
);
const result = await job.toResult({ pollTimeout: 600_000 });
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
for (const post of result.data) {
  console.log(post.likes, post.num_comments, post.url);
}
await client.close();
```

```
73112 340 https://www.instagram.com/p/DdWojaYFDf-/
2445311 4736 https://www.instagram.com/p/Db9IVmrDvQ4/
62758 227 https://www.instagram.com/p/DdWyDLcGiqo/
573325 4334 https://www.instagram.com/p/DcOX3hWFiey/
109891 1005 https://www.instagram.com/reel/DcMXl1IPNtB/
```

预计需要一到三分钟：API 会运行任务，而 `toResult` 会等待任务完成。每篇帖子消耗一个[点数](https://www.bright.cn/pricing/web-scraper)。

该代码片段中的三项设置并非可选。

`autoCreateZones: false` 可阻止 SDK 在启动时创建区域。这些区域用于网络解锁器和 SERP，也就是此爬虫工具从不接触的另外两种 Bright Data 产品。未设置付款方式的账户无法创建区域。

`includeErrors: true` 会让 API 将无效账户报告为一行。如果没有它，该行会被丢弃，你将得不到任何结果。

`pollTimeout` 的单位是毫秒，而不是秒。从 Python 示例复制的数字会在首次状态检查前就超时。

`discoverPostsByProfileURL` 返回任务，而不是记录。`toResult` 会轮询到快照准备就绪，然后获取快照。

## 无需登录或访问令牌即可抓取 Instagram

Instagram 爬虫工具 API 不需要 Instagram 账户、Meta 访问令牌或 Instagram 企业账户。唯一需要的凭据是 Bright Data API 密钥，可将其设置为 `BRIGHTDATA_API_TOKEN` 或通过 `bdata login` 存储。npm 上的 Instagram 私有 API 软件包通常需要使用 Instagram 用户名和密码登录；此抓取工具从不需要。

## 批量 Instagram 抓取 CLI

此代码库中的命令可同时为多个账户运行 Node.js 快速入门，并写入一个 JSON 文件。

```bash
npm install -g github:bright-cn/instagram-scraper-node
instagram-scraper nasa natgeo
```

```
Fetching up to 5 recent posts per account, for: nasa, natgeo
Usually one to three minutes each. One credit per post, 5,000 free per month.
asking  @nasa...
got     @nasa: 5 posts
asking  @natgeo...
got     @natgeo: 5 posts

Saved 10 posts as JSON to instagram.json (34 fields per post)
```

在终端中，`asking` 行会被以下内容原地替换，以便你查看任务是否正在运行以及已经运行了多长时间：

```
⠹ @nasa 0:01:47
```

```
--limit N    posts per account, default 5, minimum 1
--out PATH   output file, default instagram.json
```

你也可以导入它而不是直接运行，从而获得每个账户的 `ok`、`note` 和 `error`，而不是原始行。`scrape` 不会因单个无效账户而拒绝；读取 `posts` 前请检查 `ok`：

```javascript
import { scrape } from "@brightdata/instagram-scraper-node";

for (const outcome of await scrape(["nasa", "zz_not_a_real_account_zz"], { limit: 1 })) {
  if (outcome.ok) {
    console.log(`${outcome.handle}: ${outcome.posts.length} posts`);
  } else {
    console.log(`${outcome.handle} failed: ${outcome.error}`);
  }
}
```

```
nasa: 1 posts
zz_not_a_real_account_zz failed: Crawler error: Cannot read properties of null (reading 'pk')
```

近期没有任何内容的账户属于成功结果，只是没有帖子。

## 抓取 Instagram 帖子、个人资料、短视频和评论

该命令涵盖下表的第一行。SDK 的其余 Instagram 功能列于其他行，并记录在 [Instagram 爬虫工具 API 文档](https://docs.brightdata.com/products/scrapers/instagram/introduction)中。以下每个代码片段均完整且只需要 `@brightdata/sdk`：可原样粘贴。它们每周一都会在 Actions 中运行，规模更小的检查每隔一天运行一次，顶部徽章显示最新结果。

| 你已有 | 你想要 | 调用 |
| --- | --- | --- |
| 个人资料 URL | 近期帖子 | `discoverPostsByProfileURL([{ url, num_of_posts: 5 }], { includeErrors: true })` |
| 用户名 | 个人资料 | 没有对应的 JavaScript 方法。`client.search` 仅适用于 Google、Bing 和 Yandex |
| 个人资料 URL | 个人资料 | `profiles([url])` |
| 个人资料 URL | 近期短视频 | `discoverReelsByProfileURL([{ url, num_of_posts: 2 }], { includeErrors: true })` |
| 个人资料 URL | 曾经发布的每条短视频 | `discoverAllReelsByProfileURL([url], { includeErrors: true })`，账户每发布过一条短视频消耗一个点数 |
| 帖子 URL | 这些帖子 | `posts([url, url])` |
| 短视频 URL | 这些短视频 | `reels([url])` |
| 帖子或短视频 URL | 其评论 | `comments([url])`，每条评论消耗一个点数 |

它们都挂载在 `client.scrape.instagram` 下。Python SDK 中接受纯用户名的 `search.instagram.profiles("nasa")` 在这里没有对应方法，因此请从个人资料 URL 开始。

其中每一项都是异步任务。API 会触发任务，SDK 会进行轮询，并在准备就绪时返回调用结果。这就是一次调用需要一到三分钟的原因，也解释了为什么 JavaScript 中没有更快的路径。API 的[同步端点](https://docs.brightdata.com/api-reference/scrapers/synchronous-requests)仅支持原始 HTTP，限制为 20 个 URL 和一分钟。

四个短名称会在一次调用中完成触发、轮询和获取。它们会返回 `ScrapeResult`。`collect` 和 `discover` 名称会返回需要你自行轮询的 `ScrapeJob`。只有第二组可以传入 `includeErrors`。如果一次运行必须区分无效账户和没有新内容的账户，就要使用它。

此列表有意省略 `post_type`。SDK 的筛选器只接受 `"post"` 和 `"reel"`，而目前两者都无法返回帖子（[sdk-js#34](https://github.com/brightdata/sdk-js/issues/34)）。

### 在一个任务中抓取多个 Instagram 账户

筛选器数组是一个任务，而不是每个账户一个任务。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.instagram.discoverPostsByProfileURL(
  [
    { url: "https://www.instagram.com/nasa/", num_of_posts: 1 },
    { url: "https://www.instagram.com/natgeo/", num_of_posts: 1 },
  ],
  { includeErrors: true },
);
const result = await job.toResult({ pollTimeout: 600_000 });
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
for (const post of result.data) {
  console.log(post.user_posted, post.url);
}
await client.close();
```

```
natgeo https://www.instagram.com/reel/DdG4RIxIPyf/
nasa https://www.instagram.com/p/DcOX3hWFiey/
```

### 立即触发，稍后获取

如果账户数量超过少数几个，请勿让进程阻塞一小时。触发任务、保留快照 ID，并在准备就绪后获取。快照可供下载 30 天。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.instagram.collectPosts(
  ["https://www.instagram.com/p/DcOX3hWFiey/"],
  { async: true, includeErrors: true },
);
console.log("snapshot:", job.snapshotId);
await job.wait({ pollInterval: 5_000, pollTimeout: 600_000 });
console.log("status:", await job.status());
const [record] = await job.fetch();
console.log("fetched:", record.url, "likes:", record.likes);
await client.close();
```

```
snapshot: sd_mu4iuj8j22cmvrseth
status: ready
fetched: https://www.instagram.com/p/DcOX3hWFiey/ likes: 573306
```

`async: true` 会让 `collectPosts` 返回任务。`ScrapeJob` 还提供 `download()` 用于将快照写入磁盘，以及 `cancel()` 用于停止任务。

### 按日期筛选 Instagram 帖子

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.instagram.discoverPostsByProfileURL(
  [
    {
      url: "https://www.instagram.com/nasa/",
      num_of_posts: 3,
      start_date: "08-01-2026", // MM-DD-YYYY
      end_date: "09-07-2026",
    },
  ],
  { includeErrors: true },
);
const result = await job.toResult({ pollTimeout: 600_000 });
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
for (const post of result.data) {
  console.log(post.date_posted, post.content_type, post.url);
}
await client.close();
```

```
2026-08-19T14:11:47.000Z Image https://www.instagram.com/p/DcOX3hWFiey/
2026-08-12T21:28:58.000Z Image https://www.instagram.com/p/Db9IVmrDvQ4/
2026-08-18T19:37:40.000Z Reel https://www.instagram.com/reel/DcMXl1IPNtB/
```

没有任何内容的时间范围会返回零行和 `success: true`，而不是错误。`posts_to_not_include` 接受帖子 ID 数组。

### 按 URL 抓取 Instagram 个人资料

记录包含该账户的粉丝数和帖子数。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const result = await client.scrape.instagram.profiles(["https://www.instagram.com/nasa/"]);
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
const [profile] = result.data;
console.log(profile.account, "followers:", profile.followers, "posts:", profile.posts_count);
await client.close();
```

```
nasa followers: 104352721 posts: 4925
```

### 抓取 Instagram 帖子或短视频的评论

每条评论消耗一个点数，且无法要求减少数量。请先检查帖子上的 `num_comments`。此 README 其他位置使用的 nasa 帖子显示有 4,334 条评论。请求这些评论返回了 3,322 行，因此消耗了 3,322 个点数。一次调用就会用掉每月免费额度的大部分。下方帖子会返回五条。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const result = await client.scrape.instagram.comments([
  "https://www.instagram.com/p/Dc1W1uFj-CW/",
]);
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
console.log(result.data.length, "comments; first:", JSON.stringify(result.data[0].comment.slice(0, 60)));
await client.close();
```

```
5 comments; first: "I only WISH that I could be there! What an incredible evenin"
```

### 从个人资料抓取 Instagram 短视频

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.instagram.discoverReelsByProfileURL(
  [{ url: "https://www.instagram.com/nasa/", num_of_posts: 2 }],
  { includeErrors: true },
);
const result = await job.toResult({ pollTimeout: 900_000 });
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
for (const reel of result.data) {
  console.log(reel.date_posted, reel.url);
}
await client.close();
```

```
2026-09-14T18:58:07.000Z https://www.instagram.com/p/DdRyQxKteC1/
2026-08-18T19:37:40.000Z https://www.instagram.com/p/DcMXl1IPNtB/
```

对应 Python 方法将短视频发现称为比帖子发现更慢。但这里并非如此。此调用独立运行时在 62 秒内完成。它也曾在同一账户上同时运行另外七个任务时，于 900 秒超时。代码片段中额外的等待余量不会在任务快速完成时产生任何成本。

## Instagram 帖子数据字段（JSON）

大多数人需要的字段：

```
url  date_posted  description  hashtags  likes  num_comments  user_posted
```

代码没有硬编码任何字段列表。无论 API 返回什么，都会写入 `result.data` 以及命令生成的文件中。协作帖子会将共同作者的用户名保存在 `user_posted` 中，因此从 nasa 获取的帖子可能显示 `nasajohnson`；`coauthor_producers` 会列出所有人。

<!-- fields:start -->
<details>
<summary>全部 44 个字段及其类型和说明</summary>

每天通过 `client.datasets.instagramPosts.getMetadata()` 从数据集架构重新生成，因此不会过时。帖子会包含适用于自身的字段；示例文件包含这 44 个字段中的 34 个。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `url` | url | Instagram 帖子的直接 URL |
| `user_posted` | 文本 | 帖子创建者的用户名 |
| `description` | 文本 | 帖子文本说明 |
| `hashtags` | 数组 | 帖子中使用的标签 |
| `num_comments` | 数字 | 评论数量 |
| `date_posted` | 日期 | 帖子发布日期 |
| `likes` | 数字 | 帖子的点赞数 |
| `photos` | 数组 | 所附照片的 URL；根据 Instagram 政策，这些 URL 可能会失效 |
| `videos` | 数组 | 所附视频的 URL；根据 Instagram 政策，这些 URL 可能会失效 |
| `location` | 数组 | 与帖子关联的地理位置 |
| `location_details` | 对象 | Instagram 返回的详细地理位置元数据 |
| `latest_comments` | 数组 | 帖子的近期评论 |
| `post_id` | 文本 | 唯一帖子标识符 |
| `discovery_input` | 对象 | 用于触发采集的发现输入值 |
| `has_handshake` | 布尔值 | 表示帖子是否具有握手标记（账户之间的协作协议） |
| `display_url` | 文本 | 已弃用：此前用作帖子媒体的显示 URL |
| `shortcode` | 文本 | Instagram 帖子的短代码，用于帖子 URL 路径 |
| `content_type` | 文本 | 内容类型：帖子或短视频 |
| `pk` | 文本 | Instagram 为媒体内容分配的主键 |
| `content_id` | 文本 | 媒体项的内容 ID |
| `engagement_score_view` | 数字 | 用作互动评分指标的视频观看次数 |
| `thumbnail` | 文本 | 帖子显示图片或视频缩略图的 URL |
| `video_view_count` | 文本 | 视频帖子的观看次数 |
| `product_type` | 文本 | 与帖子关联的产品类型，例如短视频的“clips” |
| `coauthor_producers` | 数组 | 参与帖子协作的共同作者或制作者列表 |
| `tagged_users` | 数组 | 帖子中标记的用户列表 |
| `video_play_count` | 数字 | 视频的播放次数 |
| `followers` | 数字 | 采集时帖子所有者的粉丝数 |
| `posts_count` | 数字 | 采集时该账户发布的帖子总数 |
| `profile_image_link` | 文本 | 直接链接到帖子所有者 Instagram 个人资料图片的 URL |
| `is_verified` | 布尔值 | 表示帖子所有者的账户是否经过验证 |
| `is_paid_partnership` | 布尔值 | 表示帖子是否为赞助内容或付费合作 |
| `partnership_details` | 对象 | 与帖子关联的付费合作品牌详情 |
| `user_posted_id` | 文本 | 发布该帖子的账户对应的 Instagram 用户 ID |
| `post_content` | 数组 | 帖子所附的媒体项（照片或视频）列表，包括轮播项 |
| `audio` | 对象 | 与帖子或短视频关联的音轨元数据 |
| `profile_url` | url | 发布该帖子的 Instagram 个人资料 URL |
| `videos_duration` | 数组 | 帖子所附各视频的时长列表 |
| `images` | 数组 | 帖子所附的图片对象列表 |
| `alt_text` | 文本 | 帖子主图的无障碍替代文本：向盲人或视障用户传达图片含义的描述性文本 |
| `photos_number` | 数字 | 帖子所附照片的总数 |
| `audio_url` | url | 帖子所用音轨的直接 URL |
| `thumbnail_array` | 数组 | 已弃用：帖子媒体的缩略图 URL 数组 |
| `country` | 文本 | 部分个人资料受地理位置限制。请以 Alpha-2 格式设置国家/地区代码 |

</details>
<!-- fields:end -->

<details>
<summary>来自 <code>instagram-scraper nasa --limit 1</code> 的真实输出文件开头</summary>

```json
{
  "generated_at": "2026-09-16T20:31:01.098Z",
  "handles": [
    {
      "handle": "nasa",
      "posts": [
        {
          "url": "https://www.instagram.com/p/DcOX3hWFiey/",
          "user_posted": "nasa",
          "description": "With your powers combined…\n\nThis colorful picture of the cosmos is the product of teamwork between our @NASAHubble, @NASAWebb, and @NASAChandraXray telescopes. Scientists brought their data together to get a vibrant look at this star-forming region known as the Tarantula Nebula, located 160,000 light-years from Earth.\n\nChandra’s X-ray data fills in the deep blue parts of the image, showing the gas blown away by the stellar winds created by the nebula’s young stars. Webb’s infrared data shows up as red, displaying the thousands of stars and the dust that gives rise to them. Hubble’s visible data is represented in green, showing warmer gas and other stars.\n\nCredit: NASA\n\n#NASA #Universe #Nebula",
          "hashtags": [
            "#NASA",
            "#Universe",
            "#Nebula"
          ],
          "num_comments": 4341,
          "date_posted": "2026-08-19T14:11:47.000Z",
          "likes": 573346,
          "photos": [
  ...
```

完整文件包含一篇带有所有字段的帖子，位于 [examples/sample_output.json](examples/sample_output.json)。

</details>

## Instagram 抓取工具错误

| 你看到的内容 | 含义 |
| --- | --- |
| `API token required but not found.` | 在发送任何请求前以代码 2 退出。请设置令牌。 |
| `failed  @name: ...` | 以代码 1 退出。不存在该账户，通常是拼写错误。措辞会有所不同：“Sorry, this page isn't available.”和“Crawler error: Cannot read properties of null”均表示这种情况。 |
| `got     @name: 0 posts` | 以代码 0 退出，这是正确结果。搜索期间内没有公开内容。 |
| `failed  @name: Polling timed out after 605s for sd_...` | 以代码 1 退出。请求在 600 秒后放弃。API 的缓慢时段会导致这种情况。请重新运行。 |

任何失败都会以代码 1 退出，因此可安全地使用运行结果控制脚本是否继续。

在 SDK 中，相同情况表现如下：

| 你看到的内容 | 含义 |
| --- | --- |
| `AuthenticationError: No API token found.` | 任何位置都没有令牌：选项、环境或 CLI 登录中均未提供。 |
| 状态为 401 的 `APIError` | 令牌已设置，但不正确。 |
| `result.success` 为 `false`，`result.status` 为 `"timeout"` | SDK 放弃等待。请提高以毫秒为单位的 `pollTimeout`，或重新运行。 |
| `result.data` 中包含 `error` 键的一行 | 当你请求 `includeErrors` 时，API 针对某个输入返回的结果。其他行不受影响。 |
| 预期出现错误的位置返回零行 | 你没有传入 `includeErrors: true`，因此 API 丢弃了本应说明原因的那一行。 |

## Instagram MCP 服务器和 Claude Code 技能

无需 JavaScript，也无需安装任何内容。粘贴以下两行；第一行会打开一次浏览器，也可以通过 SSH 和 CI 使用 `bdata login --device`：

```bash
npx -p @brightdata/cli bdata login
npx -p @brightdata/cli bdata pipelines run gd_lk5ns7kz21pck8jpis collect_by_url "https://www.instagram.com/p/DcOX3hWFiey/"
```

CLI 按数据集 ID 运行爬虫工具。四个 Instagram 爬虫工具分别接受帖子、短视频或个人资料 URL，并返回对应的一条记录；`bdata pipelines search instagram` 会列出它们的 ID 和方法。从个人资料获取近期帖子需要使用[快速入门](#如何使用-nodejs-抓取-instagram-数据)中的 SDK 调用；CLI 没有对应路径。

`npx skills add brightdata/skills` 会将这些命令和文档提供给 Claude Code、Cursor 和 Codex，之后即可使用自然语言操作。完整指南：[面向编码智能体的 Bright Data](https://docs.brightdata.com/quickstart-coding-agent)。

使用托管助手而没有终端？[Bright Data MCP 服务器](https://github.com/bright-cn/brightdata-mcp#which-tool-to-use)在其 `social` 组中提供相同的四个 Instagram 工具，每个工具接受一个 URL；除非你主动请求，否则该组默认关闭：

    https://mcp.brightdata.com/mcp?token=YOUR_API_TOKEN&groups=social

智能体还可以自行开设账户，无需填写注册表单：[智能体注册](https://brightdata.com/auth.md)。Bright Data 支持连接的其他所有工具，从 LangChain 到 Zapier 和 n8n：[集成](https://docs.brightdata.com/integrations/introduction)。

## 这个 Instagram 爬虫工具免费吗？

新的 Bright Data 账户[每月可获得 5,000 个免费点数](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier)。帖子、短视频和个人资料按每条记录一个点数计费，评论按每条评论一个点数计费，因此免费点数每月可覆盖 5,000 篇帖子。后续费率请参阅[定价](https://www.bright.cn/pricing/web-scraper)。

## 支持

此代码库中的错误：[提交问题](https://github.com/bright-cn/instagram-scraper-node/issues)，[CONTRIBUTING.md](CONTRIBUTING.md) 中说明了需要提供的内容。有关 API、你的账户或点数的任何问题，请联系 [Bright Data 支持团队](https://brightdata.zendesk.com/hc/en-us/requests/new)。

## 许可证

[Apache 2.0](LICENSE)。

## 适用于 Python 的 Instagram 爬虫工具

同一款 Instagram 抓取工具也提供 Python 版本：[bright-cn/instagram-scraper-python](https://github.com/bright-cn/instagram-scraper-python)。
