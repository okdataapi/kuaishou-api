# 快手数据接口（Kuaishou API）：视频搜索、评论、用户主页、热榜

**快手数据 API · 快手视频搜索 · 快手评论采集 · 快手用户主页和作品 · 快手热榜。**

这个仓库是 [okdata](https://okdata.online/zh/?src=gh-kuaishou-api) 的快手接口示例：20 个接口在线可用，一个 API Key 调用，按次计费（$0.0025 起），不用订阅。不用登录平台账号，不用 Cookie，不开浏览器，所以也不存在账号被风控的问题。

[免费注册拿 Key（新 key 自带 $0.20 试用额度）](https://okdata.online/zh/signup/?src=gh-kuaishou-api) · [全部接口文档](https://okdata.online/zh/apis/?src=gh-kuaishou-api) · [接入 AI（MCP）](https://okdata.online/zh/mcp/?src=gh-kuaishou-api)

## 接口清单

| 接口 | 说明 | 价格 | 路径 |
|---|---|---|---|
| [快手视频搜索](https://okdata.online/zh/apis/kuaishou/videos/search/?src=gh-kuaishou-api) | 按关键词搜视频，可按最新或最多点赞排，可按发布时间和时长筛选：文案、作者、播放、点赞、评论和分享。 | $0.022 / 次 | `GET /v1/kuaishou/search/videos` |
| [快手作品详情](https://okdata.online/zh/apis/kuaishou/videos/get/?src=gh-kuaishou-api) | 按 ID 或链接（v.kuaishou.com 短链也行）取一个作品：文案、作者、播放、点赞、评论和分享。 | $0.0025 / 次 | `GET /v1/kuaishou/get/video` |
| [快手作品评论](https://okdata.online/zh/apis/kuaishou/videos/comments/list/?src=gh-kuaishou-api) | 作品的一级评论：内容、评论者、点赞、发布时间和 IP 属地。第一页条数多，常见 30 到 40 条：先是快手精选的评论，再是最新的；之后每页约 20 条，从新到旧。精选评论可能在后面的页里再出现一次，按 id 去重。 | $0.0025 / 次 | `GET /v1/kuaishou/list/video_comments` |
| [快手评论回复](https://okdata.online/zh/apis/kuaishou/comments/replies/list/?src=gh-kuaishou-api) | 按评论 ID 和所在作品 ID 取一级评论下的回复：内容、回复者、点赞、发布时间和 IP 属地。 | $0.0025 / 次 | `GET /v1/kuaishou/list/comment_replies` |
| [快手账号信息](https://okdata.online/zh/apis/kuaishou/users/get/?src=gh-kuaishou-api) | 按用户 ID 取账号：名称、快手号、简介、粉丝、关注、作品数、获赞总数、认证和 IP 属地。 | $0.022 / 次 | `GET /v1/kuaishou/get/user` |
| [快手账号搜索](https://okdata.online/zh/apis/kuaishou/users/search/?src=gh-kuaishou-api) | 按关键词找账号，可只要认证账号或正在直播的，可按性别筛选或按粉丝数排：用户 ID、名称、快手号、简介、粉丝数和认证。 | $0.022 / 次 | `GET /v1/kuaishou/search/users` |
| [快手账号作品](https://okdata.online/zh/apis/kuaishou/users/videos/list/?src=gh-kuaishou-api) | 账号发布的作品，按最新或最热排：文案、播放、点赞、评论和发布时间。 | $0.022 / 次 | `GET /v1/kuaishou/list/user_videos` |
| [快手热榜](https://okdata.online/zh/apis/kuaishou/trends/list/?src=gh-kuaishou-api) | 快手热榜：50 个热点和置顶的一条，带热度。 | $0.0025 / 次 | `GET /v1/kuaishou/list/trends` |
| [快手账号开播状态](https://okdata.online/zh/apis/kuaishou/live/users/get/?src=gh-kuaishou-api) | 按用户 ID 查快手账号此刻是否在直播。在播时带直播 ID、直播标题、开播时间、封面和主播；这里快手不给在线人数，上榜直播间的人气见 kuaishou.live.rooms.trending。 | $0.0025 / 次 | `GET /v1/kuaishou/live/users/get` |
| [快手直播榜](https://okdata.online/zh/apis/kuaishou/live/rooms/trending/?src=gh-kuaishou-api) | 快手此刻的直播榜，50 个正在直播的直播间：总榜、热门带货主播的购物榜，或按内容分的音乐、舞蹈、颜值、国艺、相亲、游戏、二次元、故事、团播、九宫格榜。每个带名次、主播昵称、用户 ID 和头像、直播标题和人气。 | $0.0025 / 次 | `GET /v1/kuaishou/live/rooms/trending` |
| [快手购物榜热销商品](https://okdata.online/zh/apis/kuaishou/live/products/trending/?src=gh-kuaishou-api) | 快手购物榜「热销商品」此刻的 50 个商品，按榜单名次排列：商品名、价格、卖家的快手用户 ID（可传给 kuaishou.users.get）、商品图、榜上显示的优惠券或好评率，以及人气值。这个榜快手不给销量。返回顺序就是名次，ext.rank（view=full）里也有名次。 | $0.0025 / 次 | `GET /v1/kuaishou/live/products/trending` |
| [快手视频转文字](https://okdata.online/zh/apis/kuaishou/videos/transcript/get/?src=gh-kuaishou-api) | 按作品 ID 或分享链接取快手作品里说的话：全文和带时间的分段，由语音识别从视频声音转写。支持 30 分钟以内的视频，更长的会被拒绝。同一个视频再次查询直接返回已转好的文字。 | $0.06 / 次 | `GET /v1/kuaishou/get/video_transcript` |
| [快手视频文件地址](https://okdata.online/zh/apis/kuaishou/videos/media/get/?src=gh-kuaishou-api) | 按作品 ID 或分享链接取快手视频的文件地址：各个清晰度及其大小和码率、备用链接、封面和时长。链接会过期，多数几小时内失效，请拿到后尽快下载。 | $0.0025 / 次 | `GET /v1/kuaishou/get/video_media` |
| [快手分类热榜](https://okdata.online/zh/apis/kuaishou/hotspots/list/?src=gh-kuaishou-api) | 快手分类热榜之一，约 50 条，带热度：文娱榜、社会榜、有用榜或挑战榜。综合热榜见 kuaishou.trends.list。 | $0.0025 / 次 | `GET /v1/kuaishou/hotspots/list` |
| [快手品牌榜](https://okdata.online/zh/apis/kuaishou/brands/trending/?src=gh-kuaishou-api) | 快手某个行业的品牌榜，最多 50 个品牌，按榜单顺序，每个带热度。 | $0.0025 / 次 | `GET /v1/kuaishou/brands/trending` |
| [快手音乐榜](https://okdata.online/zh/apis/kuaishou/music/trending/?src=gh-kuaishou-api) | 快手热歌榜，按榜单顺序，每页约 25 首：音乐 ID、歌名、歌手、时长、封面和音频链接，榜单热度在 ext 里。 | $0.0025 / 次 | `GET /v1/kuaishou/music/trending` |
| [快手直播搜索](https://okdata.online/zh/apis/kuaishou/live/search/?src=gh-kuaishou-api) | 按关键词搜快手正在直播的直播间，每页 10 个：直播间 ID、标题、封面、开播时间和点赞数，以及主播（用户 ID，即 kuaishou.get.user 用的那个，昵称和头像）。 | $0.022 / 次 | `GET /v1/kuaishou/search/live_rooms` |
| [快手热搜人物榜](https://okdata.online/zh/apis/kuaishou/users/trending/?src=gh-kuaishou-api) | 快手热搜人物榜：当前被搜得最多的 50 个账号，按榜单顺序，每个带用户 ID（即 kuaishou.get.user 用的那个）和昵称；ext 里有榜单名次、热度和上榜原因（作品更新、搜索量飙升等）。 | $0.0025 / 次 | `GET /v1/kuaishou/trending/users` |
| [快手精选推荐（首页推荐）](https://okdata.online/zh/apis/kuaishou/home/videos/list/?src=gh-kuaishou-api) | 快手「精选」推荐流给访客推的视频，每次几条：文案、链接、作者、播放数、点赞数、评论数、分享数和发布时间。内容由快手挑选。 | $0.0025 / 次 | `GET /v1/kuaishou/list/home_videos` |
| [快手音乐搜索](https://okdata.online/zh/apis/kuaishou/music/search/?src=gh-kuaishou-api) | 按关键词（歌名或歌手）搜快手音乐，每页约 48 首：音乐 ID、歌名、歌手、时长、封面、音频文件和使用它的作品数。音乐榜用 kuaishou.music.trending。 | $0.022 / 次 | `GET /v1/kuaishou/search/music` |

## 快速开始

1. 在 [okdata 控制台](https://okdata.online/zh/signup/?src=gh-kuaishou-api) 用邮箱注册，拿到 `okd_` 开头的 Key。
2. 调一次接口：

```bash
export OKDATA_API_KEY=okd_...
curl -G "https://api.okdata.online/v1/kuaishou/search/videos" \
  -H "Authorization: Bearer $OKDATA_API_KEY" \
  --data-urlencode 'query=露营装备'
```

Python 版在 [examples/quickstart.py](examples/quickstart.py)（只用标准库，会顺带演示翻页）：`python3 examples/quickstart.py`。

返回统一的结构：列表在 `data.items`，下一页用 `page.next_cursor` 传回 `cursor`，这次扣了多少钱在 `meta.billing.amount`，平台不提供的字段为 null 并在 `meta.unavailable` 里写明原因。

快手热榜不用翻页，一条命令取 51 条：

```bash
curl -G "https://api.okdata.online/v1/kuaishou/trends/list" \
  -H "Authorization: Bearer $OKDATA_API_KEY"
```

### 真实输出（2026-11-24 实跑）

上面这条命令当天取回 51 条，前三条是：

```console
1  全球之治  13,081,994
2  神舟二十四号航天员记者见面会  13,080,049
3  U17国足2比2憾平摩洛哥U17  13,075,837
花费 $0.002
```

完整响应在 [examples/kuaishou.trends.list.json](examples/kuaishou.trends.list.json)（51 条，含每条的 `rank`、`name`、`heat` 和快手搜索链接）。榜单会变，以你调用时为准。

## 让 AI 直接用（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user okdata https://api.okdata.online/mcp --header "Authorization: Bearer $OKDATA_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "okdata": {
      "url": "https://api.okdata.online/mcp",
      "headers": {
        "Authorization": "Bearer okd_..."
      }
    }
  }
}
```

接好以后直接用中文说需求，比如「快手视频搜索：露营装备」。AI 会先用免费的 `find`、`describe` 找接口和看价格，再用 `call` 取数据。

## 常见问题

**要登录平台账号吗？** 不用。数据是公开内容，okdata 在服务端获取，你的账号完全不参与。

**怎么收费？** 每个接口单独定价，表里写的就是一次调用的价格；按条计费的接口按实际返回条数算。新 key 自带 $0.20 试用额度，没有订阅。价格页：https://okdata.online/zh/pricing/?src=gh-kuaishou-api ，计费说明：https://okdata.online/zh/docs/billing/?src=gh-kuaishou-api

**和官方开放平台有什么区别？** 官方开放平台只能读授权给你的账号自己的数据，而且要企业资质和审核；这里是平台上任何人都能看到的公开数据，比如搜索结果、别人的笔记或视频、评论、热榜。

**能翻页吗？** 列表接口每页一次调用，把 `page.next_cursor` 原样传回 `cursor` 就是下一页，24 小时内有效。

**出错了怎么办？** 每个错误都有固定的 `code`、中文说明 `message_zh`，以及会不会扣费（`charged`）和要不要重试（`retry`）。全部错误码：https://okdata.online/zh/docs/errors/?src=gh-kuaishou-api

## English

Examples for the okdata Kuaishou API: 20 live endpoints behind one API key, pay per call from $0.0025, no platform login or cookies. Sign up at https://okdata.online/signup/?src=gh-kuaishou-api, docs at https://okdata.online/apis/?src=gh-kuaishou-api, MCP at https://okdata.online/mcp/?src=gh-kuaishou-api.

## License

MIT. The data comes from the okdata API; its terms apply to API use.
