# 关于动态页面与WIKI模块
我们的wiki页面是由模版+（自然语言+HTML+WIKI命令）组成的。 

每个页面只能有一个模版，如果不添则为网站的默认全局模版，  模版可以包含其他页面（例如Github的WIKI页面，包含了bottom, side两个页面）
除了模版，整个页面是由（自然语言+HTML+WIKI命令） 类似糖葫芦一样， 是一串下来的。 通过插入WIKI命令实现其中某一截的动态显示
所有命令（模块）都提供编辑UI。

```
[/template default]()
[/org_header]()
[/org_stats]()
[/org_recent_works]()

任意markdown文字

[/org_footer]()
```

## Markdown module

## lesson 课程模块
```
[/lesson](title:"", teacher:"", hours:1, difficulty:1, desc:"some desc", image:"", content:[{url:""}])
```

## template 模块
出现在第一行，指定页面模版。 每个页面只能有一个模版，如果不添则为网站的默认全局模版，  模版可以包含其他页面（例如Github的WIKI页面，包含了bottom, side两个页面）

## org_header 模块
## org_stats 模块
显示当前组织的统计信息。
