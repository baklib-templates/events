# 结构

范围是 cms。快速开始放入网址或文件时，只建这个模板的站点，确认栏目后再写成站点页面，不建知识库。

`seeds/` 里有一套示例站。选「先用示例体验」时用这套种子，种子自己已有栏目，会跳过编排。

## 首页和活动页

首页 `templates/index.liquid`，名字是 Events Home，没有设置项。子页面是 `channel`。

活动页是 `templates/channel.liquid`，名字是 Event Page。它自己有 `content` 以及时间、地点、报名等字段。子页面声明是 `page`。

## 导入正文

导入正文的模板名是 `page`。磁盘上没有无样式的 `page.liquid`，实际文件是这三种样式，template_name 仍是 `page`：

| 文件 | 名字 | 样式 |
| --- | --- | --- |
| `templates/page.article.liquid` | Article Page | article |
| `templates/page.asset.liquid` | Asset Page | asset |
| `templates/page.person.liquid` | Speaker Page | person |

这三种都没有子页面模板。

`search`、`tag` 和反馈流没有设置项，不是内容模板。提问入口是 `-/search`。
