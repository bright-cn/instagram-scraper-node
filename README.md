[![使用 Instagram 爬虫工具 API 抓取 Instagram 数据：个人资料、帖子、Reels、搜索。按 URL 和用户名采集或发现。免费开始使用。](https://raw.githubusercontent.com/bright-cn/instagram-scraper-node/main/.github/banner.png)](https://www.bright.cn/products/web-scraper/instagram?utm_source=github&utm_medium=referral&utm_content=instagram-scraper-node)

# 适用于 Node.js 和 JavaScript 的 Instagram 抓取工具

使用 Node.js 和 JavaScript 将 Instagram 个人资料、帖子、Reels 和评论抓取为 JSON。无需登录 Instagram，无需访问令牌，无需浏览器。基于 [Bright Data Instagram 爬虫工具 API](https://www.bright.cn/products/web-scraper/instagram?utm_source=github&utm_medium=referral&utm_content=instagram-scraper-node) 构建。新账户每月可获得 5,000 个免费积分。

[![实时检查](https://github.com/bright-cn/instagram-scraper-node/actions/workflows/live.yml/badge.svg)](https://github.com/bright-cn/instagram-scraper-node/actions/workflows/live.yml) [![最后验证](https://img.shields.io/badge/last%20verified-30%20Nov%202026-brightgreen)](https://github.com/bright-cn/instagram-scraper-node/actions/workflows/live.yml) <!-- verified: rewritten by the weekly run -->

[快速开始](#如何使用-nodejs-抓取-instagram-数据) · [无需登录](#无需登录或访问令牌即可抓取-instagram) · [CLI](#批量-instagram-抓取-cli) · [端点](#抓取-instagram-帖子个人资料reels-和评论) · [数据](#instagram-帖子数据字段json) · [错误](#instagram-抓取工具错误) · [MCP 和 Claude Code](#instagram-mcp-服务器和-claude-code-技能) · [免费积分](#这个-instagram-爬虫工具免费吗) · [文档](https://docs.brightdata.com/products/scrapers/instagram/introduction) · [支持](#支持)

使用 JavaScript 将 Instagram 个人资料、帖子、Reels 和评论转换为 JSON。无需登录 Instagram，无需浏览器。基于 [Bright Data Instagram 爬虫工具 API](https://www.bright.cn/products/web-scraper/instagram?utm_source=github&utm_medium=referral&utm_content=instagram-scraper-node) 构建。

使用 [Bright Data JavaScript SDK](https://github.com/bright-cn/sdk-js)。完整 API 文档：[Instagram 爬虫工具 API](https://docs.brightdata.com/products/scrapers/instagram/introduction)。

此外还提供：用于抓取帖子的单命令 CLI，以及完全不需要 JavaScript 的 [Bright Data CLI](#instagram-mcp-服务器和-claude-code-技能)。

## 如何使用 Node.js 抓取 Instagram 数据

需要 Node 20 或更高版本。此软件包使用 ESM，因此请使用 `import`，而不是 `require`。

```bash
npm install @brightdata/sdk
export BRIGHTDATA_API_TOKEN=YOUR_API_KEY
```

从 [Bright Data 控制面板](https://www.bright.cn/cp/setting/users)获取令牌。此 SDK 不会读取 `.env` 文件；Node 可通过 `node --env-file=.env yourscript.mjs` 为其加载该文件。

也可以跳过令牌。运行一次 `npx -p @brightdata/cli bdata login`：它会打开浏览器，此后 SDK 会自行查找存储的凭据，供你以及在该终端中工作的任何编程智能体使用。智能体无法点击完成登录，因此请先自行操作。同一个 CLI 也可直接抓取 Instagram；请参阅 [Instagram MCP 服务器和 Claude Code 技能](#instagram-mcp-服务器和-claude-code-技能)。

还没有账户？[创建账户](https://www.bright.cn/cp/start)；新账户每月可获得 [5,000 个免费积分](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier)。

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

预计需要一到三分钟：API 会运行任务，而 `toResult` 会等待任务完成。每篇帖子消耗一个[积分](https://www.bright.cn/pricing/web-scraper)。

该代码片段中有三项设置不可省略。

`autoCreateZones: false` 可阻止 SDK 在启动时创建区域。这些区域用于网络解锁器和 SERP，即此爬虫工具完全不会接触的另外两款 Bright Data 产品。未添加付款方式的账户无法创建区域。

`includeErrors: true` 可让 API 将失效账户报告为一条记录。如果没有该选项，这条记录会被丢弃，你将得不到任何结果。

`pollTimeout` 的单位是毫秒，而不是秒。从 Python 示例中复制的数字会在首次状态检查前过期。

`discoverPostsByProfileURL` 返回的是任务，而不是记录。`toResult` 会持续轮询，直到快照准备就绪，然后获取快照。

## 无需登录或访问令牌即可抓取 Instagram

Instagram 爬虫工具 API 不需要 Instagram 账户、Meta 访问令牌或 Instagram 企业账户。唯一的凭据是 Bright Data API 密钥，可将其设置为 `BRIGHTDATA_API_TOKEN` 或通过 `bdata login` 存储。npm 上的 Instagram 私有 API 软件包通常需要使用 Instagram 用户名和密码登录；此抓取工具从不需要这样做。

## 批量 Instagram 抓取 CLI

此代码库中的命令会同时为多个账户运行 Node.js 快速入门，并写入一个 JSON 文件。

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

在终端中，`asking` 行会被以下内容原地替换，因此你可以看到它正在运行以及已经运行了多长时间：

```
⠹ @nasa 0:01:47
```

```
--limit N    posts per account, default 5, minimum 1
--out PATH   output file, default instagram.json
```

也可以导入它而不是直接运行，以便为每个账户获取 `ok`、`note` 和 `error`，而不是原始记录。`scrape` 不会因为单个无效账户而拒绝；读取 `posts` 前请先检查 `ok`：

```javascript
import { scrape } from "@brightdata/instagram-scraper";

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

账户近期没有任何内容时，也会成功返回，只是没有帖子。

## 抓取 Instagram 帖子、个人资料、Reels 和评论

该命令涵盖下表第一行。SDK 的其余 Instagram 功能对应其他各行，相关说明见 [Instagram 爬虫工具 API 文档](https://docs.brightdata.com/products/scrapers/instagram/introduction)。以下每个代码片段都是完整的，只需要 `@brightdata/sdk`：可直接按原样粘贴。它们每周一都会在 Actions 中运行，每隔一天还会运行一次规模较小的检查，顶部徽章显示最新结果。

| 你已有 | 你想要 | 调用 |
| --- | --- | --- |
| 个人资料 URL | 近期帖子 | `discoverPostsByProfileURL([{ url, num_of_posts: 5 }], { includeErrors: true })` |
| 用户名 | 个人资料 | 没有对应的 JavaScript 方法。`client.search` 仅适用于 Google、Bing 和 Yandex |
| 个人资料 URL | 个人资料 | `profiles([url])` |
| 个人资料 URL | 近期 Reels | `discoverReelsByProfileURL([{ url, num_of_posts: 2 }], { includeErrors: true })` |
| 个人资料 URL | 历史上的所有 Reels | `discoverAllReelsByProfileURL([url], { includeErrors: true })`，该账户发布的每个 Reel 消耗一个积分 |
| 帖子 URL | 这些帖子 | `posts([url, url])` |
| Reel URL | 这些 Reels | `reels([url])` |
| 帖子或 Reel URL | 其评论 | `comments([url])`，每条评论消耗一个积分 |

所有方法都位于 `client.scrape.instagram` 下。Python SDK 中接收裸用户名的 `search.instagram.profiles("nasa")` 在这里没有对应方法，因此请从个人资料 URL 开始。

这些方法都会创建异步任务。API 触发任务，SDK 进行轮询，并在准备就绪后返回调用结果。这就是每次调用需要一到三分钟，以及 JavaScript 中不存在更快路径的原因。API 的[同步端点](https://docs.brightdata.com/api-reference/scrapers/synchronous-requests)仅支持原始 HTTP，限制为 20 个 URL 和一分钟。

四个短名称会在一次调用中完成触发、轮询和获取。它们会返回一个 `ScrapeResult`。名称为 `collect` 和 `discover` 的方法会返回一个 `ScrapeJob`，需要你自行轮询。只有第二组可以传入 `includeErrors`。如果一次运行必须区分失效账户和没有近期内容的账户，就应使用该选项。

此列表特意省略了 `post_type`。SDK 的过滤器只接受 `"post"` 和 `"reel"`，而目前两者都无法返回帖子（[sdk-js#34](https://github.com/brightdata/sdk-js/issues/34)）。

### 在一个任务中抓取多个 Instagram 账户

过滤器数组只会创建一个任务，而不是为每个账户创建一个任务。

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

对于超过几个账户的任务，不要让进程阻塞一小时。触发任务、保留快照 ID，并在准备就绪后获取。快照可下载 30 天。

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

`async: true` 可让 `collectPosts` 返回任务。`ScrapeJob` 还提供 `download()` 用于将快照写入磁盘，以及 `cancel()` 用于停止任务。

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

如果时间窗口内没有任何内容，则返回零行和 `success: true`，而不是错误。`posts_to_not_include` 接收帖子 ID 数组。

### 通过 URL 抓取 Instagram 个人资料

记录中包含账户的粉丝数和帖子数。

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

### 抓取 Instagram 帖子或 Reel 的评论

每条评论消耗一个积分，且无法请求更少数量。请先检查帖子上的 `num_comments`。本 README 其他位置使用的 nasa 帖子显示有 4,334 条评论。请求这些评论时返回了 3,322 行，因此消耗了 3,322 个积分。这一次调用就会用掉每月免费额度的大部分。下面的帖子返回五条评论。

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

### 从个人资料抓取 Instagram Reels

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

Python 对应方法称 Reels 发现比帖子发现更慢。但这里并非如此。此调用单独运行时在 62 秒内完成。它曾在针对同一账户同时运行其他七个任务时，于 900 秒后过期。代码片段中额外预留的等待时间不会在任务快速完成时产生任何代价。

## Instagram 帖子数据字段（JSON）

大多数人需要的字段：

```
url  date_posted  description  hashtags  likes  num_comments  user_posted
```

代码未硬编码任何字段列表。API 返回的所有内容都会进入 `result.data`，并写入命令生成的文件。协作帖子会在 `user_posted` 中包含共同作者的用户名，因此从 nasa 获取的帖子可能显示 `nasajohnson`；`coauthor_producers` 会列出所有人。

<!-- fields:start -->
<details>
<summary>全部 44 个字段及其类型和说明</summary>

每周通过 `client.datasets.instagramPosts.getMetadata()` 从数据集 schema 重新生成，因此不会过时。帖子会携带适用于它的字段；示例文件包含这 44 个字段中的 34 个。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `url` | url | Instagram 帖子的直接 URL |
| `user_posted` | text | 帖子创建者的用户名 |
| `description` | text | 帖子文本说明 |
| `hashtags` | array | 帖子中使用的标签 |
| `num_comments` | number | 评论数量 |
| `date_posted` | date | 帖子发布日期 |
| `likes` | number | 帖子点赞数 |
| `photos` | array | 所附照片的 URL；由于 Instagram 政策，这些 URL 可能已过期 |
| `videos` | array | 所附视频的 URL；由于 Instagram 政策，这些 URL 可能已过期 |
| `location` | array | 与帖子关联的地理位置 |
| `location_details` | object | Instagram 返回的详细地理位置元数据 |
| `latest_comments` | array | 帖子的近期评论 |
| `post_id` | text | 唯一帖子标识符 |
| `discovery_input` | object | 用于触发采集的发现输入值 |
| `has_handshake` | boolean | 表示帖子是否包含握手合作关系（账户之间的协作协议） |
| `display_url` | text | 已弃用：此前用作帖子媒体的显示 URL |
| `shortcode` | text | Instagram 帖子的短代码，用于帖子 URL 路径 |
| `content_type` | text | 内容类型：Posts 或 Reels |
| `pk` | text | Instagram 分配给媒体内容的主键 |
| `content_id` | text | 媒体项目的内容 ID |
| `engagement_score_view` | number | 用作互动评分指标的视频观看次数 |
| `thumbnail` | text | 帖子显示图像或视频缩略图的 URL |
| `video_view_count` | text | 视频帖子的观看次数 |
| `product_type` | text | 与帖子关联的产品类型，例如 Reels 对应的“clips” |
| `coauthor_producers` | array | 参与帖子协作的共同作者或制作者列表 |
| `tagged_users` | array | 帖子中标记的用户列表 |
| `video_play_count` | number | 视频的播放次数 |
| `followers` | number | 采集时帖子所有者的粉丝数 |
| `posts_count` | number | 采集时该账户发布的帖子总数 |
| `profile_image_link` | text | 直接链接到帖子所有者 Instagram 个人资料图片的 URL |
| `is_verified` | boolean | 表示帖子所有者的账户是否已认证 |
| `is_paid_partnership` | boolean | 表示帖子是否为赞助内容或付费合作内容 |
| `partnership_details` | object | 与帖子关联的付费合作品牌详情 |
| `user_posted_id` | text | 发布该帖子的账户所对应的 Instagram 用户 ID |
| `post_content` | array | 帖子所附的媒体项目（照片或视频）列表，包括轮播项目 |
| `audio` | object | 与帖子或 Reel 关联的音轨元数据 |
| `profile_url` | url | 发布该帖子的 Instagram 个人资料 URL |
| `videos_duration` | array | 帖子所附每个视频的时长列表 |
| `images` | array | 帖子所附的图像对象列表 |
| `alt_text` | text | 帖子主图像的无障碍替代文本：用于向盲人或视障用户传达图像含义的描述性文本 |
| `photos_number` | number | 帖子所附照片总数 |
| `audio_url` | url | 帖子所用音轨的直接 URL |
| `thumbnail_array` | array | 已弃用：帖子媒体的缩略图 URL 数组 |
| `country` | text | 部分个人资料受地理位置限制。请使用 Alpha-2 格式设置国家/地区代码 |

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

包含一篇帖子及其所有字段的完整文件位于 [examples/sample_output.json](https://github.com/bright-cn/instagram-scraper-node/blob/main/examples/sample_output.json)。

</details>

## Instagram 抓取工具错误

| 你看到的内容 | 含义 |
| --- | --- |
| `API token required but not found.` | 退出码 2，尚未发送任何请求。请设置令牌。 |
| `failed  @name: ...` | 退出码 1。不存在此账户，通常是拼写错误。提示文字可能不同：“Sorry, this page isn't available.”和“Crawler error: Cannot read properties of null”都表示这种情况。 |
| `got     @name: 0 posts` | 退出码 0，且结果正确。搜索时段内没有公开内容。 |
| `failed  @name: Polling timed out after 605s for sd_...` | 退出码 1。请求在 600 秒后放弃。API 处于缓慢时段时会发生这种情况。请重新运行。 |

任何失败都会以状态码 1 退出，因此可安全地用其结果控制脚本。

在 SDK 中，相同情况如下所示：

| 你看到的内容 | 含义 |
| --- | --- |
| `AuthenticationError: No API token found.` | 任何位置都没有令牌：选项、环境或 CLI 登录中均不存在。 |
| 状态为 401 的 `APIError` | 已设置令牌，但令牌错误。 |
| `result.success` 为 `false`，`result.status` 为 `"timeout"` | SDK 放弃等待。请提高 `pollTimeout`（单位为毫秒），或重新运行。 |
| `result.data` 中包含 `error` 键的一条记录 | 当你请求 `includeErrors` 时，API 针对某个输入返回的结果。其他记录不受影响。 |
| 本应出现错误的位置返回零行 | 你没有传入 `includeErrors: true`，因此 API 丢弃了原本可解释问题的记录。 |

## Instagram MCP 服务器和 Claude Code 技能

无需 JavaScript，也无需安装任何内容。粘贴以下两行；第一行会打开一次浏览器，也可通过 SSH 或在 CI 中使用 `bdata login --device`：

```bash
npx -p @brightdata/cli bdata login
npx -p @brightdata/cli bdata pipelines run gd_lk5ns7kz21pck8jpis collect_by_url "https://www.instagram.com/p/DcOX3hWFiey/"
```

CLI 会根据数据集 ID 运行爬虫工具。四个 Instagram 爬虫分别接收帖子、Reel 或个人资料 URL，并返回对应的一条记录；`bdata pipelines search instagram` 会列出它们的 ID 和方法。从个人资料获取近期帖子使用[快速开始](#如何使用-nodejs-抓取-instagram-数据)中的 SDK 调用；CLI 没有对应路径。

`npx skills add brightdata/skills` 会将这些命令和文档提供给 Claude Code、Cursor 和 Codex，因此之后可以直接使用自然语言。完整指南：[面向编程智能体的 Bright Data](https://docs.brightdata.com/quickstart-coding-agent)。

如果是没有终端的托管式助手，可使用 [Bright Data MCP 服务器](https://github.com/bright-cn/brightdata-mcp#which-tool-to-use)。它在 `social` 组中提供相同的四个 Instagram 工具，每次接收一个 URL；除非你明确请求，否则该组默认关闭：

    https://mcp.brightdata.com/mcp?token=YOUR_API_TOKEN&groups=social

智能体还可以自行创建账户，无需填写注册表单：[智能体注册](https://brightdata.com/auth.md)。Bright Data 支持的其他所有集成，从 LangChain 到 Zapier 和 n8n，均可在[集成](https://docs.brightdata.com/integrations/introduction)中查看。

## 这个 Instagram 爬虫工具免费吗？

新的 Bright Data 账户每月可获得 [5,000 个免费积分](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier)。帖子、Reels 和个人资料每条记录消耗一个积分，评论每条消耗一个积分，因此免费积分每月可覆盖 5,000 篇帖子。后续费率请参阅[定价](https://www.bright.cn/pricing/web-scraper)。

## 支持

此代码库中的错误：[创建 issue](https://github.com/bright-cn/instagram-scraper-node/issues)，[CONTRIBUTING.md](https://github.com/bright-cn/instagram-scraper-node/blob/main/CONTRIBUTING.md) 中说明了需要提供哪些内容。有关 API、你的账户或积分的任何问题，请联系 [Bright Data 支持团队](https://brightdata.zendesk.com/hc/en-us/requests/new)。

## 许可证

[Apache 2.0](LICENSE)。

## 适用于 Python 的 Instagram 爬虫工具

同一个 Instagram 抓取工具也提供 Python 版本：[bright-cn/instagram-scraper-python](https://github.com/bright-cn/instagram-scraper-python)。

## Bright Data 的更多开源爬虫工具

其他以相同方式构建且示例经过实时验证的 Node.js 爬虫：

- [适用于 Node.js 的 TikTok 爬虫工具](https://github.com/bright-cn/tiktok-scraper-node)
- [适用于 Node.js 的 Facebook 爬虫工具](https://github.com/bright-cn/facebook-scraper-node)
- [适用于 Node.js 的 YouTube 爬虫工具](https://github.com/bright-cn/youtube-scraper-node)
