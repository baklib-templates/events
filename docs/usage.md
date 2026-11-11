# 怎么用

1. 用这个模板建 cms 站点。活动写在站点页面上，不要再建知识库。
2. 还没有自己的活动时，可以用种子里的示例站看结构。示例会跳过编排。
3. 首页用 `index`。它没有设置项，下面建 `channel`（Event Page）。时间、地点、报名和活动正文写在这层。
4. 从网址或文件导入时，正文的模板名是 `page`。磁盘上没有无样式的 `page.liquid`，实际是 `page.article`、`page.asset`、`page.person` 三种样式。
5. 提问入口是 `-/search`。

编排方案见 [activation.yml](activation.yml)：活动按原路径排开、顶层目录收成活动组，或全部挂在首页下。
