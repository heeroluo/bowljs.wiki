## libPath `String`  
类库路径，模块id不以`/`开头且不是绝对路径时（例如`dom/1.1.x/index`），基于此路径进行解析。在实际项目中*不*建议设成与appPath一致。

## appPath `String`
应用路径，模块id以`/`开头时（例如`/page/home`），基于此路径进行解析。在实际项目中*不*建议设成与libPath一致。

## debug `Boolean`
是否调试模式。调试模式下会加载文件的debug版本（`*-debug.js` ）。注意：
- 可以通过在URL中增加`debug`参数（如`index.html?debug`）把值强制设为true；  
- 可以通过在URL中增加`nondebug`参数（如`index.html?nondebug`）把值强制设为false。

## map `Array<Function>`
模块地址映射。常用于添加时间戳：

    bowljs.config({
        map: [
            function(url) { url.search = '?20160215'; }
        ]
    });

## charset `String | Function`
模块文件编码。示例：

    bowljs.config({
        charset: 'utf-8'
    });

## preload `Array<String>`
预加载。常用于处理旧浏览器的兼容性：

    bowljs.config({
        preload: [
            Function.prototype.bind ? '' : 'es5-shim',
            window.JSON ? '' : 'json2'
        ]
    });

使用此配置项时要注意：
* 空字符串会被忽略。
* URL会经过与require函数一样的地址转换以及map配置项的映射。
* 预加载的文件不支持模块化机制。
* 多个预加载的文件是并行加载的，如果它们之间有依赖关系，可能会出现异常。