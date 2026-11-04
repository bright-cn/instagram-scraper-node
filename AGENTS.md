# 供在此代码库中工作的编码智能体使用

更改任何内容前请先阅读本文。以下每一行均已于 2026-09-16 根据实时 API 或已安装的 SDK 进行验证，其中部分内容与 SDK 自身的 JSDoc 相矛盾。

## 身份验证

- SDK 会先从环境中读取 `apiKey`，然后读取 `BRIGHTDATA_API_TOKEN` 或 `BRIGHTDATA_API_KEY`，最后读取已存储的凭据 `bdata login`。设置该变量或运行一次登录，是必须由人工完成的唯一一步；切勿将密钥粘贴到代码中。
- JavaScript SDK 不会读取 `.env` 文件。它没有 dotenv 依赖项，只读取 `process.env`。Node 20 可为其加载该文件：`node --env-file=.env`。
- 始终以 `new bdclient({ autoCreateZones: false })` 的方式构造客户端。如果保持启用，SDK 会在首次请求时创建网络解锁器和 SERP 区域。此代码库从不使用区域，而且未设置付款方式的账户无法创建区域。
- 类的 JSDoc 显示 `api_token` 和 `auto_create_zones`。这些是 Python 中的名称。此 SDK 验证所用的架构采用 camelCase，snake_case 键会被静默丢弃。

## API 的行为方式

- 每次调用都是异步任务：触发、轮询、获取。每个账户预计需要一到三分钟。这里没有值得使用的同步路径。
- Instagram 位于 `client.scrape.instagram`。`client.search` 仅用于 SERP，包含 `google`、`bing` 和 `yandex`。无法按用户名发现：Python SDK 的 `search.instagram.profiles("nasa")` 在这里没有对应方法。
- `discoverPostsByProfileURL` 始终返回 `ScrapeJob`，绝不返回记录。它会在内部强制使用 `async: true`。调用 `job.toResult()` 进行轮询和获取。
- 每次发现和采集调用都要传入 `{ includeErrors: true }`。如果未设置，SDK 会省略 `include_errors`，而 API 默认将其关闭，因此无效账户会返回零行，看起来就像近期没有任何内容的账户。编排式辅助方法（`posts`、`profiles`、`reels`、`comments`）无法携带此参数：`orchestrate()` 只转发 `format` 和轮询选项。
- 轮询选项的单位是毫秒，而不是秒。`pollTimeout` 默认为
  600000. 从对应 Python 方法的 `timeout=420` 复制过来的值会是 420 毫秒。
- 一次调用中的多个 URL 属于同一个任务。应优先使用这种方式，而不是循环。对于大规模运行，请保留 `snapshotId` 并稍后获取；快照可供下载 30 天。
- 每条记录消耗一个点数。评论按每条评论一个点数计费；`discoverAllReelsByProfileURL` 会按该账户曾经发布的每条短视频各消耗一个点数。每月免费提供 5,000 个点数。
- `post_type` 没有可在此 SDK 中正常使用的值。zod 筛选器是仅包含 `"post"` 和 `"reel"` 的严格枚举，因此对应 Python 方法中可用的 `"Post"` 和 `"Reels"` 会在请求发送前被拒绝。在它接受的两个值中，`"reel"` 返回了一行错误“Unable to discover older posts”，而 `"post"` 在两次运行中都始终没有返回，分别持续了 482 秒和 903 秒。请省略 `post_type`。已在 [sdk-js#34](https://github.com/brightdata/sdk-js/issues/34) 中跟踪。
- 无效账户会以包含 `error` 键的行返回。文本会有所不同，其中一种是“Crawler error: Cannot read properties of null (reading 'pk')”。请匹配消息，而不是代码。
- 空日期范围会返回零行和 `success: true`，而不是对应 Python 方法文档中所述的错误行。`src/scrape.js` 中的 `EMPTY_WINDOW` 仍会处理该行，因为 API 可能发送它，而且对应 Python 方法可以看到它。
- 架构可能在不另行通知的情况下发生变化。切勿硬编码字段列表。使用 `client.datasets.instagramPosts.getMetadata()` 读取它。它返回 `{ id, fields }`，而 `fields` 是一个以字段名为键的对象，截至 2026-09-16 共包含 44 个字段。SDK 自身的类型将 `fields: DatasetField[]` 声明为数组，这是错误的：将其作为数组迭代不会得到任何内容。已在 [sdk-js#35](https://github.com/brightdata/sdk-js/issues/35) 中跟踪。
- 完整文档索引，每个条目对应一个 `.md` 页面：https://docs.brightdata.com/llms.txt

## 在此代码库中工作

- `npm test` 可离线运行且不需要令牌。`npm run lint` 必须通过。
- CI 会在空白机器上使用 README 自身的命令进行安装。每周工作流会针对真实 API 执行 README 中的每个围栏代码块，每日工作流则运行规模更小的实时检查。代码片段必须完整且可单独粘贴运行，展示的输出也必须是真实结果。
- README 中的字段表位于 `<!-- fields:start -->` 和 `<!-- fields:end -->` 之间，每天重新生成。请勿手动编辑。
- README 顶部的“上次验证”徽章行由每日运行任务重写。请勿手动编辑。
- 保持精简：`src/` 中有 15 个文件和大约 320 行 JavaScript。请勿添加重试、去重、调度、数据库或并发功能。

## API 会周期性卡住

2026-09-16，API 曾多次出现持续约一小时的异常时段，大多数发现任务会一直停滞到 605 秒的轮询截止时间，随后返回 `status: "timeout"` 且没有任何行。在这些异常时段之间，相同调用可在 62 至 200 秒内完成。

负载无法解释这一现象。在正常时段，同时启动的四个任务都能通过。在异常时段，两个独立运行且依次执行的任务都会停滞。无论原因是什么，它都发生在 API 端，且尚未在此确定。

由此可以得出：

- 如果实时检查失败的唯一症状是超时，很可能只是遇到了异常时段。先重新运行，再查找代码变更。
- `live.yml` 会在超时时重试一次，并将 README 矩阵限制为 `max-parallel: 3`。此限制并非修复方案，只是为了减少单个异常时段对矩阵的影响范围。
- 不要为追赶此问题而提高 `POLL_TIMEOUT_MS`。停滞的快照即使等待 900 秒也没有完成。
