# 独居日记

[shioriblog.org](https://shioriblog.org/) 的 Jekyll 源文件。推送到 `main` 分支后，GitHub Pages 会自动重新生成网站，通常一两分钟内生效。

## 发表一篇文章

1. 复制 `_drafts/post-template.md`，放进 `_posts`，文件名写成 `YYYY-MM-DD-标题.md`。
2. 修改顶部的 `title`、`date`、`categories` 和 `excerpt`（首页显示的简介）。
3. 写正文，然后用 GitHub Desktop Commit 并 Push。

首页文章列表会在右边放一张方形小图，默认用正文里的第一张图；没有图的文章就不显示。想换一张图，在 front matter 写 `cover: /assets/images/posts/...`；不想显示，写 `cover: false`。小图（`assets/images/covers/`）由 GitHub Actions 的「生成缩略图」在推送后自动生成，也可以在本地运行 `python3 tools/make_cover_thumbs.py`。

网址默认由 `date` 和文件名生成。如果写了 `permalink`，**发表后不要再改**：留言和点赞都跟着网址或日期走，改了会对不上。网址里最好不要有空格。

### 分类

| 分类 | 内容 | 页面 |
| --- | --- | --- |
| `うたかたの日々` | 日记·月记·年终：日記の練習（日记）、日記の本番（月记）、一年の終わり、誕生日、友人閑話（用标签区分） | `/categories/utakata/` |
| `暮らしの冒険` | 日常随笔：生活和吃 | `/categories/daily/` |
| `灯火親しむべし` | 读书·随想：读书观影和观点随笔 | `/categories/toka/` |
| `言葉と歩く日記` | 旅行随笔 | `/categories/words/` |
| `食べたり、歩いたり` | 旅行吃喝记录 | `/travel/` |

`食べたり、歩いたり` 的文章需要多写几项，旅行页面会用到：

```yaml
travel_date: '2026-09-04'      # 旅行日期（一定要加引号），旅行页按它排序，显示它的月份
travel_city: Tainan            # 旅行页上显示的英文地名
travel_image: /assets/images/posts/2026/09/封面.jpg   # 旅行页上的小图
travel_place: 台南             # （可选）中文地名，显示在旅行页和游记开头的车票上
travel_route: [台北, 台南, 台北]  # （可选）路线，显示在车票上
```

- 游记开头是一张「车票」：英文地名、中文地名、路线，右边写旅行起止日期和天数（从正文里每一天的小标题算出来，比如 `### 6月7日 @ 阿那亚, 北戴河`）。
- 游记里每一天的小标题会变成「日期印章 + 地点」，写成 `### 6月7日 @ 地点` 最好认。

- 旅行页是一整条竖着的纸飞机航线，每一年一块翻牌，每一趟旅行一张登机牌（照片、三字代码航段、日期、「读游记 →」）。
- 一趟旅行去了几个城市、写了几篇的，每篇都加一行 `trip:`，写同一个名字（比如 `trip: 2025-欧洲`），没写游记的城市会并进那一篇的登机牌，航段按旅行顺序写（比如 TNN → TPE）。每篇游记都单独一张登机牌，一趟写了几篇的（柏林、布拉格）会分开。
- 去过但没写游记的城市写在 `_data/travel_log.yml`；和某篇游记同一趟的会并进那张登机牌，单独的会是一张灰色的「未使用」票。
- 登机牌上的三字代码写在 `_data/travel_codes.yml`（`城市英文名: 代码`）。新城市没写的话，用英文名前三个字母。
- 文章页上显示的日期是 `date`（发布日期），不是旅行日期。

旅行页用的小图（`assets/images/thumbs/`）会在推送后由 GitHub Actions 的「生成缩略图」自动生成，也可以在本地运行 `python3 tools/make_travel_thumbs.py`。

### 引文

```markdown
> 原文
> <br>_（译文）_
> <br>—— 出处
```

译文会显示成浅灰色、不斜体的一行；出处显示成右对齐的小字。出处也可以单独成段（`> —— 出处`）。

### 开头的小提示

系列文章的说明、前几篇的链接这类「正文之前的小字」，用一个浅灰色的框：

```html
<div class="post-preface">
<p>说明文字。</p>
<p>上一篇见：<a href="/2026/09/28/标题/">《标题》</a></p>
</div>
```

### 日记

复制 `_drafts/monthly-diary-template.md`，里面已经写好了各部分的写法：

- 开头一句 `<p class="diary-lede">`，下面是题词（引文后面加一行 `{: .diary-epigraph}`）。
- 每一天用 `<h3 class="diary-entry-date">10月1日（木）</h3>`，会显示成一个红色的长方形日期印章。
- 日记整篇写在一张白纸上：标题旁是圆形邮戳；有 3 天以上时，标题下面会自动出现一张用图钉钉着的小月历（写了的日子画圈，点了跳过去）；题词和引用只留左边一条竖线和横线；照片是拍立得。
- 两天之间没写的日子会自动盖一排灰色日期章；下半月的日记，最后一天离月底只差一到三天时，月底之前的日子也会盖灰章。这些都是自动的，不用写。
- 和朋友的对话用 `conversation-log diary-conversation` 的列表，「我」加 `is-self`。

### 图片

- 放在 `assets/images/posts/年/月/` 下面，文件名用英文、数字或连字符。
- 上传前把照片缩到最长边 2000px 左右，存成 JPG，单张最好在 1 MB 以内。
- **上传前关掉照片的位置信息**：iPhone 分享时点「选项」关掉「位置」，或在相册里上滑选「调整」→「无位置」。
  - 保险措施：推送后，GitHub Actions 的「去掉照片里的附带信息」会自动删掉照片里的 GPS 位置、拍摄时间、手机型号、修图软件等信息（只保留拍摄方向和颜色描述），并重建网站（`.github/workflows/strip-photo-location.yml`）。但最初上传的那一版仍留在 git 历史里，所以上传前关掉位置仍然是最重要的一步。
- 写上图片说明：`![早饭的纳豆和味噌汤](/assets/images/posts/...)`，方便读屏软件和图片加载失败时显示。

文章里的图片会自动延迟加载。网站不经过 Cloudflare 代理，图片按原样显示，所以上传前把图片缩小很重要。

## ZINE

1. 在 GitHub 的 Releases 里上传 PDF（下载按钮和下载统计用的是 Release 里的文件）。
2. 同一份 PDF 也放进 `assets/zines/`，在线阅读器读的是这里的文件。
3. 在 `_data/zines.yml` 最上面加一期，按文件里的注释填写。

## 网站用到的外部服务

| 功能 | 服务 | 设置在哪里 |
| --- | --- | --- |
| 留言 | Twikoo，后端在 Netlify | `_config.yml` 的 `twikoo_env_id` |
| 邮件订阅 | Brevo | `_includes/footer.html`（文章页）、`index.html`、`about.md` 里的表单 |
| 访问统计 | Cloudflare Web Analytics | `_config.yml` 的 `cloudflare_beacon_token` |
| 点赞、阅读统计页 | 自己的 Cloudflare Worker（`shiori-stats`） | `cloudflare-worker/`，网址在 `_config.yml` 的 `dashboard_api_url` |
| ZINE 下载数 | GitHub Releases 的下载计数 | `_data/zines.yml` 的 `release_asset_id` |
| 域名和 DNS | Cloudflare Registrar（每年 11 月自动续费；DNS 记录只解析、不开代理） | Cloudflare 的 Domain Registration 和 DNS 页面 |

换服务或加服务时，记得同步更新 `privacy.md`。

### Cloudflare Worker

代码在 `cloudflare-worker/src/index.js`，配置是根目录的 `wrangler.jsonc`。Cloudflare 已经连接了这个仓库（Workers Builds），推送到 `main` 后会自动重新部署，不需要手动操作。需要手动部署时，在仓库根目录运行 `npx wrangler deploy`。

需要的密钥（已经设置过，换 token 时才需要重新设置）：

```sh
npx wrangler secret put CF_API_TOKEN
npx wrangler secret put CF_ACCOUNT_ID
```

阅读统计页在 `/dashboard/`，不会被搜索引擎收录。数据要密码才能读：在 Cloudflare 的 Worker 设置里加一个 secret `DASHBOARD_KEY`（就是密码）。没设置时保持公开。在某台设备上输入过一次，浏览器会记住；换密码后各设备要重新输入。

阅读手记最上面的五个数字：
- **总浏览**：开站（2026-09-14）以来每天的浏览数，Worker 算好后存在 Durable Object 里（`daily:日期`），再加上今天到现在的。存下的数不会因为 Cloudflare 不再保留旧数据而变少。
- **收到的心、ZINE 下载**的「这一周 +几」：Worker 每天零点左右记一次快照（`snap:日期`），和起点那天的快照比。刚开始记录的头几天，会写成「11 月 23 日起 +几」。
- ZINE 下载数从 GitHub Releases 读，每小时一次；如果经常读不到（GitHub 对没登录的请求有次数限制），可以加一个只读的 `GITHUB_TOKEN`。

Worker 每 10 分钟（`wrangler.jsonc` 里的 cron）把 24 小时、7 天、30 天三档统计算好存起来，统计页直接读这份存档，所以打开很快；数据最多晚 10 分钟左右。Cloudflare 的统计接口临时出错时，统计页会继续显示上一份存档。

统计页顶部有「这台设备不计入统计」开关，勾选后这个浏览器访问博客不会被 Cloudflare 统计。每台设备、每个浏览器要分别勾选，清除浏览器数据后需要重新勾选。

## 其他页面

- `about.md` 关于、`friends.md` 友链、`privacy.md` 隐私说明
- 页脚在 `_includes/footer.html`：左边是运行天数、文章数和字数（字数来自构建时生成的 `/assets/site-stats.json`），右边是邮件订阅。页面 front matter 写 `footer_subscribe: false` 可以只隐藏页脚的订阅框（关于页就是这样）。页脚订阅框出现在屏幕上时，左下角的「订阅更新」按钮会自动隐藏。
- `newsletter.xml` 是全站唯一对外的 RSS（最近 10 篇的摘要），页脚、订阅弹窗和关于页都链接到它；`feed.xml` 由插件自动生成（只给摘要，`_config.yml` 的 `feed.excerpt_only`），网站上不再链接，但保留给已经订阅它的读者
- **不让搜索引擎收录**：`_config.yml` 里的 `robots: noindex` 让每个页面都带 `<meta name="robots" content="noindex">`。想重新开放，删掉那一行。
- `robots.txt`：搜索引擎可以抓取（这样才读得到 noindex），不要在这里屏蔽它们；列出的 AI 训练爬虫不允许抓取（只对守规矩的爬虫有效）。新出现的 AI 爬虫可以加进那一组
