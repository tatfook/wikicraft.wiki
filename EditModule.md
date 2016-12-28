## 模块用法
```
格式：
     ```cmdName                          
        moduleParams
     ```
解释：
cmdName:
    为正则表达式可匹配内容  /^\s*([\/@][\w_\/]+)/, 如/word, @word, /world/js/3dWord，@world/js/3dWord 
    路径的第一节为模块名, 当cmdName只有模块名一节则默认定位该模块目录下的render.js渲染文件
    / 开头为绝对定位模块渲染的js文件
    @ 开头为相对定位模块渲染的js文件
    
moduleParams： 
    为模块参数字符串，当字符串为JSON.parse可解析的json字符串时会自动解析成js对象作为模块参数，否则直接将字符串做模块参数
```

## 编写方式
wikimod默认目录为/wiki/js/mod/,即使用@开头的wiki模块命令均在此目录定位模块实现， 编写步骤:  
1. cd /wiki/js/mod/; mkdir moduleName    # 进入模块根目录，以模块名为名创建子目录  
2. cd moduleName; touch render.js        # 进入模块目录，编辑渲染模块文件render.js，模块应返回包含render方法的js对象  
```
    ## render.js
    define([], function() {
        return {
            render: function(cmdName, moduleParams){
                 return "<div>edit module example</div>"
            }
        }
    });
```

## 使用自定义渲染模块名和路劲
1. 当渲染名不为render.js时，可在cmdName里指定渲染模块名: 如 @moduleName/renderFilename 即使用moduleName目录的renderFilename.js  
2. 当渲染文件不在默认目录下时cmdName需使用绝对定位, 如 /wiki/mod/wikimod/render将直接使用此路径的渲染js文件  

## 渲染模块使用angular
注入app依赖模块，使用app.registerController注册angular控制器, 示例代码:
```
    ## render.js
    define(['app], function(app) {
        function registerController(cmdName, moduleParams) {
             app.registerController("testCtrl", function($scope) {/*xxx*/});
        }
        return {
            render: function(cmdName, moduleParams){
                 registerContrller(cmdName, moduleParams);
                 return "<div ng-controller='testCtrl'>edit module example</div>"
            }
        }
    });
```

## 自定义模块渲染函数
使用config.setWikiModuleRender注册angular控制器, 示例代码:  
```
    config.setWikiModuleRender(moduleName, function(cmdName, moduleParams, render){
        /* code */
        var htmlResult = "<div>self module render fucntion example</div>"
        render(htmlResult);   // 此函数为真正渲染函数，之所以传入手动调用，因为需要使用angular相关机制，以预留动态加载控制器等时机。
    })
```
注意：使用自定义模块渲染函数，在编辑页面需保证已设置否则体现无法使用！！！

## 编辑与视图双向通信
实现待定。。。
