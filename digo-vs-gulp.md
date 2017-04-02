任务文件
-------------------------------
#### 示例：编译 less & sass 文件

##### gulp:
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

##### digo:
```js
var digo = require("digo");

exports.default = function() {
    digo.src("*.less").pipe("digo-less").dest("./build");
    digo.src("*.sass").pipe("digo-node-sass").dest("./build");
};
```

1. 显然，digo 更短更直观。
2. 在书写有时序的多任务时 digo 会更轻松且不容易出错。
3. 通过 `digo -d` 可以快速调试 digofile，而调试 gulpfile 比较麻烦。
4. 通过 VSCode 编写 digofile.js 会有良好的智能提示。

报错提示
-------------------------------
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

监听
-------------------------------

1. gulp 监听需要手写任务，需要再次指定需要监听的路径；digo 则可以直接使用 `digo -w` 监听已有的任务，无需额外代码。
2. gulp 监听时会全量重新生成；digo 则只重新生成改动的文件，大幅提升监听性能。
3. 即使使用 gulp-changed 等插件，gulp 也无法实现类似 webpack 的增量更新的效果。digo 的设计机制使得增量更新效果更完美。
4. 出现错误后 gulp 监听会退出；digo 则优雅报错但不退出。
5. digo 的监听占用 CPU 和内存比 gulp 低很多。
6. digo 监听支持新增和删除文件，gulp 不支持。
