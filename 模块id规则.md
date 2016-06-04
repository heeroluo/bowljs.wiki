## 默认文件名
如果模块id是目录（以 `/` 结尾`），会补充默认的文件名 `index` 。所以 `/common/header/` 等价于 `/common/header/index` 。

## 默认后缀
默认后缀为 `.js` 。所以 `/common/header/index` 等价于 `/common/header/index.js` 。

## a@b
`a@b` 等价于 `a/b/a` 。所以 `/common/header@1.0.x` 等价于 `/common/header/1.0.x/header` 。

## a/b
类库路径。基于加载器配置的 `libPath` 进行解析。

## /a/b
应用路径。基于加载器配置的 `appPath` 进行解析。

## ./a/b 和 ../a/b
相对路径。基于当前模块所在目录进行解析。