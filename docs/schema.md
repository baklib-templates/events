# 字段

以设置项的 `id` 为准。下面每个 id 都可写。

## 全站

| id | 类型 | 作用 |
| --- | --- | --- |
| `logo_url` | 图片 | 页头 Logo |
| `event_type` | 多行文本 | 活动类型选项，一行一项 |
| `event_status_options` | 多行文本 | 活动状态选项，一行一项 |
| `head_html` | HTML | 页头注入 |
| `header_html` | HTML | 页头 HTML |
| `footer_html` | HTML | 页脚 HTML |

## 首页 `index`

名字是 Events Home。没有设置项。子页面是 `channel`。

## 活动页 `channel`

名字是 Event Page。子页面声明是 `page`。全站的 `event_type` 是选项列表，这里的 `event_type` 是这一场选中的类型。

| id | 类型 | 作用 |
| --- | --- | --- |
| `description` | 多行文本 | 简介 |
| `tags` | 标签 | 标签 |
| `content` | 富文本 | 正文 |
| `key_points` | 多行文本 | 要点 |
| `thumb_image_url` | 图片 | 缩略图 |
| `hero_image_url` | 图片 | 头图 |
| `video_url` | 视频 | 视频 |
| `asset_url` | 资源 | 活动资源 |
| `start_datetime` | 日期 | 开始日期 |
| `end_datetime` | 日期 | 结束日期 |
| `event_type` | 选择 | 活动类型 |
| `address` | 文本 | 地址 |
| `registration_url` | 文本 | 报名链接 |
| `featured` | 开关 | 在首页推荐 |

## 正文样式

导入正文的模板名是 `page`。没有无样式的 `page.liquid`。

### `page.article`（Article Page，样式 article）

| id | 类型 | 作用 |
| --- | --- | --- |
| `subtitle` | 文本 | 副标题 |
| `thumb_image` | 图片 | 封面 |
| `description` | 多行文本 | 摘要 |
| `content` | 富文本 | 正文 |

### `page.asset`（Asset Page，样式 asset）

| id | 类型 | 作用 |
| --- | --- | --- |
| `asset_url` | 资源 | 资源文件 |
| `description` | 多行文本 | 说明 |
| `content` | 富文本 | 详情 |

### `page.person`（Speaker Page，样式 person）

| id | 类型 | 作用 |
| --- | --- | --- |
| `organization` | 文本 | 机构 |
| `contact` | 文本 | 联系方式 |
| `avatar_url` | 图片 | 头像 |
| `description` | 多行文本 | 一句话介绍 |
| `content` | 富文本 | 人物简介 |

`search`、`tag` 和反馈流没有设置项，不是内容模板。
