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
            render: function(wikiBlock){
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
        function registerController(wikiBlock) {
             app.registerController("testCtrl", function($scope) {/*xxx*/});
        }
        return {
            render: function(wikiBlock){
                 registerContrller(cmdName, moduleParams);
                 return "<div ng-controller='testCtrl'>edit module example</div>"
            }
        }
    });
```

## 自定义模块渲染函数
使用config.setWikiModuleRender注册angular控制器, 示例代码:  
```
    config.setWikiModuleRender(moduleName, function(wikiBlock){
        /* code */
        var htmlResult = "<div>self module render fucntion example</div>"
        wikiBlock.render(htmlResult);   // 此函数为真正渲染函数，之所以传入手动调用，因为需要使用angular相关机制，以预留动态加载控制器等时机。
    })
```
注意：使用自定义模块渲染函数，在编辑页面需保证已设置否则体现无法使用！！！

## 编辑与视图双向通信
当模块配置参数较多时，记忆参数使用变得困难，这时需模块编写者提供模块配置参数表单视图供使用者填写完成模块配置。在编辑模式，当鼠标放入模块视图内将会选中文本编辑器对应的wiki命令块，模块编写者也使用自定义标签属性wikimodparamskey="paramKay"细化到选中对应模块参数行，同时在模块视图上方会出现操作栏(编辑，删除，隐藏三个按钮),当点击删除时会自动删除该模块，点击隐藏会隐藏操作栏，点击编辑会重绘模块并将渲染参数wikiBlock.viewEdit=true,编写者可根据此参数提供模块参数表单编辑视图，以简化使用。当提供模块参数表单编辑视图提交表单时需调用 wikiBlock.applyModParams(modParams)此函数同步模块参数到文本编辑器并再次重绘新视图。

## example
具体代码位于:www/wiki/js/mod/exmaple 目录内  
example/js/example.js  示例模块js代码
```
define(['app', 'text!wikimod/example/page/example.page'], function (app, htmlContent) {
    function registerController(wikiBlock) {
        app.registerController("exampleController", function ($scope) {
            console.log(wikiBlock);
            // 模块参数初始化相关表单值
            var modParams = wikiBlock.modParams || {};
            $scope.title = modParams.title || "title";
            $scope.content = modParams.content || "hello wiki module!!!";
            $scope.isViewEdit = wikiBlock.viewEdit;  // viewEdit 是否点击编辑按钮 <==> 视图编辑模式

            // 模块参数表单配置提交函数
            $scope.ok = function () {
                modParams.title = $scope.title;
                modParams.content = $scope.content;
                wikiBlock.applyModParams(modParams);  // 应用模块参数
            }
        });
    }

    return {
        render: function (wikiBlock) {
            registerController(wikiBlock);
            return  htmlContent;       // 返回模块标签内容
        }
    }
});
```
example/page/example.page  模块示例html标签代码
```
<div ng-controller="exampleController">
    <!-- 模块参数视图配置 -->
    <div ng-show="isViewEdit">
        <form class="form-horizontal" role="form">
            <div class="form-group">
                <label class="control-label col-sm-2">标题:</label>
                <div class="col-sm-10">
                    <input type="text" class="form-control" ng-model="title" placeholder="模块标题">
                </div>
            </div>
            <div class="form-group">
                <label class="control-label col-sm-2">内容:</label>
                <div class="col-sm-10">
                    <textarea type="text" rows="3" class="form-control" ng-model="content" placeholder="模块内容"></textarea>
                </div>
            </div>
            <div class="form-group">
                <div class="col-sm-offset-2 col-sm-10">
                    <button class="btn btn-default" ng-click="ok()">OK</button>
                </div>
            </div>
        </form>
    </div>
    <!-- 模块视图 -->
    <div>
        <div>
            <h2 wikimodparamskey="title">{{title}}</h2>  <!-- wikimodparamskey="title"  当鼠标位于title上自动选中文本编辑器该参数行-->
        </div>
        <div>
            <p wikimodparamskey="content">{{content}}</p> <!-- wikimodparamskey="content" 当鼠标位于content上自动选中文本编辑器该参数行-->
        </div>
    </div>
</div>
```

使用方式:  
访问:localhost:8099/wiki/editor, 粘贴如下模块代码
```
    ```@example/js/example
    {
        "title": "title",
        "content": "hello wiki module!!!"
    }
    ```
```
效果图展示:  
无外网资源服务器且github对图片支持有限，暂无法提供效果图片