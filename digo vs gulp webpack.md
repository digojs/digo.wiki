## digo vs gulp
1. digofile 比 gulpfile 简短很多。
2. digo 有更友好的报错和监听界面。
3. digo 监听性能更高，可以只编译修改的文件，gulp 比较困难。
4. 从源码上看，digo 比 gulp 轻量很多，但从功能上看 digo 却内置实现了更多国内项目常见需求。

### 示例：编译 less & sass 文件
#### digo:
```js
var digo = require("digo");

exports.default = function() {
    digo.src("*.less").pipe("digo-less").dest("./build");
    digo.src("*.sass").pipe("digo-node-sass").dest("./build");
};
```

#### gulp:
```js
var gulp = require("gulp");
var less = require("gulp-less");
var sass = require("gulp-sass");

gulp.task("less", function() {
    return gulp.src("**/*.less").pipe(less()).pipe(gulp.dest("./build"));
});

gulp.task("sass", function() {
	return gulp.src("**/*.sass").pipe(sass()).pipe(gulp.dest("./build"));
});

gulp.task("default", ["less", "sass"], function() {
	
});
```

### 报错提示
如果要编译的代码有错...

gulp 会看到这样且程序意外退出：
```
Potentially unhandled rejection [2] variable @color is undefined in file D:\项目\digojs\test\compare\test.less line no. 2
```

digo 会看到这样：
```
error 1: [Less]test.less(2,8): variable @color is undefined

   1 | color {
 > 2 |     font: @color;
     |           ^
   3 | }

```

在 VSCode 可以直接在错误面板中查看并跳到错误位置。

### 监听
1. gulp 监听需要手写任务，需要再次指定需要监听的路径；digo 则可以直接使用 `digo -w` 监听已有的任务，无需额外代码。
2. gulp 监听时会全量重新生成；digo 则只重新生成改动的文件，大幅提升监听性能。
3. 即使使用 gulp-changed 等插件，gulp 也无法实现类似 webpack 的增量更新的效果。digo 的设计机制使得增量更新效果更完美。
4. 出现错误后 gulp 监听会退出；digo 则优雅报错但不退出。
5. digo 的监听占用 CPU 和内存比 gulp 低很多。
6. digo 监听支持新增和删除文件，gulp 不支持。

## digo vs webpack
digo 是一个构建引擎，本身并不提供打包网站的功能。因此 digo 和 webpack 没有比较意义。

你可以将 digo 和 webpack 组合使用来构建网站。

或者选择为 digo 专门开发的插件 [digo-web-pack](https://github.com/digojs/digo-web-pack) 来实现和 webpack 相似的功能。

##### digo-web-pack
```js
digo.src("entry.less").pipe("digo-web-pack", function(list, packer) {
    list.src("*.less").pipe("digo-less").pipe(packer.css);
});
```

##### webpack
```js
module.exports = {
    entry: "entry.less",
    loaders: [
        { test: /\.less$/, loader: "style!css!less" }
    ]
};
```

得益于 digo 的设计，digo-web-pack 让用户具有更多的自定义空间，总体配置起来比 webpack 更简单、直观。
如果是针对单页应用打包，两者差别不大。
如果你的项目只有 HTML 和 CSS，则 digo-web-pack 会更易用很多。

要了解更多请点击：[如何：使用 digo 构建 Web 前端项目](如何：使用-digo-构建-Web-前端项目)