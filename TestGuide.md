## 测试手册

首先我们的代码branch和外网环境的映射如下：
```
dev    <-->dev.keepwork.com   (随时发布，without bundle)
master <-->test.keepwork.com  (随时发布 with bundle) 
master <-->keepwork.com       (测试后，发布最近的test.keepwork.com的代码) 
```
测试流程：
- 开发人员将所有本次需要测试的内容放在[`project->review/QA`](https://github.com/tatfook/wikicraft/projects/2)栏目下
- dev功能测试:dev.keepwork.com
- 合并到Master后，同样的功能需要在 test.keepwork.com上再测试一次，因为未来可能包含多个dev，目前只有一个。
- keepwork.com发布后，在生产环境再做一次测试。
- 测试与开发测试外网无误后，将`project->review/QA`栏目内容移动到`Done已经完成`