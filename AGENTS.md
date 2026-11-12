# 供在此代码库中工作的编程智能体使用

更改任何内容前请先阅读本文。以下每一行均已于 2026-09-16 针对实时 API 或已安装的 SDK 进行验证，其中部分内容与 SDK 自身的 JSDoc 相矛盾。

## 身份验证

- SDK 会依次从环境中读取 `apiKey`、`BRIGHTDATA_API_TOKEN` 或 `BRIGHTDATA_API_KEY`，然后读取存储的凭据 `bdata login`。设置该变量或运行一次登录，是唯一需要人工完成的步骤；切勿将密钥粘贴到代码中。
- JavaScript SDK 不会读取 `.env` 文件。它没有 dotenv 依赖项，只读取 `process.env`。Node 20 可通过以下方式为其加载该文件：`node --env-file=.env`。
- 始终以 `new bdclient({ autoCreateZones: false })` 的方式构造客户端。如果保持启用状态，SDK 会在首次请求时创建网络解锁器和 SERP 区域。此代码库从不使用区域，并且未添加付款方式的账户无法创建区域。
- 类的 JSDoc 中显示了 `api_token` 和 `auto_create_zones`。这些是 Python 中的名称。此 SDK 验证所依据的 schema 使用 camelCase，而 snake_case 键会被静默丢弃。

## API 的工作方式

- 每次调用都是异步任务：触发、轮询、获取。每个账户预计需要一到三分钟。这里没有值得使用的同步路径。
- Instagram 位于 `client.scrape.instagram` 下。`client.search` 仅适用于 SERP，其中包含 `google`、`bing` 和 `yandex`。无法通过用户名执行发现：Python SDK 中的 `search.instagram.profiles("nasa")` 在这里没有对应方法。
- `discoverPostsByProfileURL` 始终返回 `ScrapeJob`，从不返回记录。它会在内部强制使用 `async: true`。调用 `job.toResult()` 进行轮询和获取。
- 每次发现和采集调用都要传入 `{ includeErrors: true }`。如果未设置，SDK 会省略 `include_errors`，且 API 默认关闭该选项，因此失效账户会返回零行，看起来就像一个近期没有任何内容的账户。编排式辅助方法（`posts`、`profiles`、`reels`、`comments`）无法携带该选项：`orchestrate()` 只转发 `format` 和轮询选项。
- 轮询选项的单位是毫秒，而不是秒。`pollTimeout` 的默认值为
  600000. 从 Python 对应方法的 `timeout=420` 复制过来的值会变成 420 毫秒。
- 一次调用中传入多个 URL 只会创建一个任务。应优先采用这种方式，而不是循环调用。对于大型运行，请保留 `snapshotId` 并稍后获取；快照可下载 30 天。
- 每条记录消耗一个积分。每条评论消耗一个积分；`discoverAllReelsByProfileURL` 会为该账户发布过的每个 Reels 消耗一个积分。每月免费提供 5,000 个积分。
- `post_type` 没有可通过此 SDK 使用的值。zod 过滤器是仅包含 `"post"` 和 `"reel"` 的严格枚举，因此 Python 对应方法中可用的 `"Post"` 和 `"Reels"` 会在请求发出前被拒绝。在它接受的两个值中，`"reel"` 返回了一条错误记录“Unable to discover older posts”，而 `"post"` 在两次运行中都没有返回，分别持续了 482 秒和 903 秒。请省略 `post_type`。跟踪记录见 [sdk-js#34](https://github.com/brightdata/sdk-js/issues/34)。
- 失效账户会返回一条包含 `error` 键的记录。文本可能不同；“Crawler error: Cannot read properties of null (reading 'pk')”就是其中一种。应匹配消息，而不是代码。
- 空日期窗口返回零行和 `success: true`，而不是 Python 对应方法文档中所述的错误记录。`src/scrape.js` 中的 `EMPTY_WINDOW` 仍会处理该记录，因为 API 可能发送它，而且 Python 对应方法确实会看到它。
- schema 可能会在不通知的情况下发生变化。切勿硬编码字段列表。使用 `client.datasets.instagramPosts.getMetadata()` 读取它。该方法返回 `{ id, fields }`，而 `fields` 是一个以字段名为键的对象；截至 2026-09-16，共有 44 个字段。SDK 自身的类型将 `fields: DatasetField[]` 声明为数组，这是错误的：将其作为数组迭代不会得到任何内容。跟踪记录见 [sdk-js#35](https://github.com/brightdata/sdk-js/issues/35)。
- 完整文档索引，每个条目对应一个 `.md` 页面：https://docs.brightdata.com/llms.txt

## 在此代码库中工作

- `npm test` 可离线运行，不需要令牌。`npm run lint` 必须通过。
- CI 会在空白机器上使用 README 自身的命令进行安装。每周工作流会针对真实 API 执行 README 中每个带围栏的代码块，并在同一次运行中执行规模更小的实时检查。代码片段必须完整且可单独粘贴运行，显示的输出也必须真实。
- README 中的字段表位于 `<!-- fields:start -->` 和 `<!-- fields:end -->` 之间，每周重新生成。请勿手动编辑。
- README 顶部的“最后验证”徽章行会由每周运行重写。请勿手动编辑。
- 保持精简：`src/` 中有 15 个文件和约 320 行 JavaScript。不要添加重试、去重、调度、数据库或并发功能。

## API 会周期性停滞

2026-09-16，API 出现了持续约一小时的多个时段，在这些时段中，大多数发现任务会一直停滞到 605 秒的轮询截止时间，然后返回 `status: "timeout"` 且没有任何记录。在这些时段之间，相同调用会在 62 秒到 200 秒内完成。

这无法用负载解释。在状态良好的时段，同时启动的四个任务全部通过。在状态不佳的时段，两个单独依次运行的任务都发生了停滞。无论原因是什么，它都位于 API 端，本项目尚未确定具体原因。

由此可得：

- 如果实时检查失败的唯一症状是超时，很可能是遇到了状态不佳的时段。先重新运行，再查找代码变更。
- `live.yml` 会在超时时重试一次，并将 README 矩阵限制为 `max-parallel: 3`。此限制并不能解决问题，只是减少一个异常时段可能导致失败的矩阵范围。
- 不要为了追赶这个问题而提高 `POLL_TIMEOUT_MS`。停滞的快照即使等待 900 秒也未完成。
