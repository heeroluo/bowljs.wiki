##define

* *仅*在 `.js` 文件中使用 `define` 定义模块，*不要*在 `.html` 文件中声明模块。
* *不要*在一个 `.js` 文件中声明多个模块。


##require

###全局require
即全局变量 `require` 。函数原型：

    /**
     * 调用模块
     * @param {String|Array<String>} ids 模块id
     * @param {Function} [callback] 回调函数。各参数依次为调用模块的exports
     */

主要用于在 `.html` 文件中加载JS模块。例如：

    require('/page/home');

要加载多个模块时，以数组传入：

    require(['/common/header', '/page/home']);

也可以在回调函数中使用模块的接口：

    require(['/common/header', '/page/home'], function(header, home) {
        // ...    
    });

###局部require
即声明模块时， `define(function(require, exports, module) { ... });` 内部的 `require` 函数。
此函数唯一的参数*必须*为**字符串字面量**（此规定与模块化的实现机制有关），例如：

    // 正确写法
    require('dom');

    // 错误写法
    var id = 'dom';
    require(id);

此外，在分支语句中的所有模块都会被加载，例如：

    if (value == 1) {
        require('a');
    } else if (value == 2) {
        require('b');
    } else {
        require('c');
    }

a、b、c三个模块都会被加载。如果想避免这种情况，可以使用 `require.async` 方法，其函数原型与全局require一致，且参数不一定要为字符串字面量：

    var id;
    if (value == 1) {
        id = 'a';
    } else if (value == 2) {
        id = 'b';
    } else {
        id = 'c';
    }
    require.async(id, function(module) {
        // ...
    });

注意，在这种调用方式下，所有依赖于模块接口的后续逻辑要放到回调函数中。