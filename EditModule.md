## 模块用法
```
格式：
     ```cmdName                          
        moduleParams
     ```
解释：
cmdName:
    为正则表达式可匹配内容  /^\s*([\/@][\w_\/]+)/, 如/word, @word, /world/js/3dWord，@world/js/3dWord 路径的第一节为模块名
    / 开头为绝对定位模块渲染的js文件
    @ 开头为相对定位模块渲染的js文件
moduleParams： 
    为模块参数字符串，当字符串为JSON.parse可解析的json字符串时会自动解析成js对象作为模块参数，否则直接将字符串做模块参数
```
