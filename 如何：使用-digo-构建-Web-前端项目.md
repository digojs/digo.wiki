【本文档未完成】
项目结构
-------------------------------------------
```
project/
    ┣━ assets/              存放所有被页面直接引用的脚本、样式和图片。发布到 CDN 服务器。
    ┃    ┣━ scripts/
    ┃    ┃    ┣━ common.ts
    ┃    ┃    ┣━ page1.ts
    ┃    ┃    ┗━ page2.ts
    ┃    ┣━ styles/
    ┃    ┃    ┣━ common.less
    ┃    ┃    ┣━ page1.less
    ┃    ┃    ┗━ page2.less
    ┃    ┣━ fonts/
    ┃    ┗━ images/
    ┣━ components/                存放所有模块组件和第三方框架。不直接发布上线。
    ┃    ┣━ jquery/
    ┃    ┃    ┣━ jquery-2.1.0.min.js
    ┃    ┃    ┗━ package.json
    ┃    ┣━ header/
    ┃    ┃    ┣━ images/
    ┃    ┃    ┃    ┗━ logo.png
    ┃    ┃    ┣━ header.ts
    ┃    ┃    ┣━ header.less
    ┃    ┃    ┗━ package.json
    ┃    ┗━ datePicker/
    ┃         ┣━ datePicker.tsx
    ┃         ┣━ datePicker.less
    ┃         ┗━ package.json
    ┗━ pages/               存放所有页面。发布到 Web 服务器。
         ┣━ page1.html
         ┗━ page2.html
```

### assets
assets 目录用于存放所有被页面**直接引用**的脚本、样式和图片，这些文件在发布后将可以直接通过网址访问。

如果考虑性能，assets 目录应部署到 CDN 环境。

### pages
pages 目录用于存放所有页面，pages 的任一个 html 文件都在 assets 里有一个同名的 js 和 css 文件。

pages 里的页面只能引用 assets 目录下的文件。
所有页面都必须引用 assets/scripts/common.js 和 assets/styles/common.css。

如果采用前后端分离方式开发，pages 会被发布到 Web 服务器供最终用户访问。
如果采用后端模板嵌套（如 VM、PHP...）方式，pages 并不会直接发布。

如果 pages 内的文件非常多，应该使用二级目录，如：

```
project/
    ┣━ assets/
    ┃    ┣━ scripts/
    ┃    ┃    ┣━ common.ts
    ┃    ┃    ┣━ user/
    ┃    ┃    ┃    ┣━ common.ts
    ┃    ┃    ┃    ┗━ index.ts
    ┃    ┃    ┗━ admin/
    ┃    ┃         ┣━ common.ts
    ┃    ┃         ┗━ index.ts
    ┃    ┣━ styles/ 
    ┃    ┃    ┣━ common.less
    ┃    ┃    ┣━ user/
    ┃    ┃    ┃    ┣━ common.less
    ┃    ┃    ┃    ┗━ index.less
    ┃    ┃    ┗━ admin/
    ┃    ┃         ┣━ common.less
    ┃    ┃         ┗━ index.less
    ┃    ┗━ images/
    ┃          ┣━ user/
    ┃          ┗━ admin/
    ┗━ pages/
         ┣━ user/
         ┃    ┗━ index.html
         ┗━ admin/
              ┗━ index.html
```

二级目录中的每个页面除了引用全局的 common 文件还要引用各自二级目录的 common 文件。

### components
components 所有模块组件和第三方框架。
components 目录不直接发布上线，而是被 assets 下的文件通过 `require()`、`import` 等方式导入。
打包工具会负责**按需**将 libs 的代码合并到 assets 内。

如果有多个项目且这些项目共用一些组件，则将需要共享的组件放在外部：

```
workspace/
    ┣━ lib/
    ┃     ┗━ components/
    ┃         ┗━ datePicker/
    ┃               ┣━ datePicker.ts
    ┃               ┣━ datePicker.less
    ┃               ┗━ package.json
    ┣━ project1/
    ┃     ┣━ assets/
    ┃     ┣━ components/
    ┃     ┗━ pages/
    ┗━ project2/
          ┣━ assets/
          ┣━ components/
          ┗━ pages/
```

从引用关系上，只能按 pages -> assets -> components 的方向引用，不能反向引用或者跳级引用。

构建脚本
-------------------------------------------
根据项目需求，定义 4 个任务：

- build: 常规开发。
- watch: 常规开发 - 监听方式。
- server: 常规开发 - 服务器方式。
- publish: 最终项目发布。

```js
var digo = require("digo");

exports.build = function() {
    return digo.src("./assets", "./pages").pipe("digo-web-pack", function(list, packer) {

        // 为了支持同时处理当前项目以及外部依赖项，
        // 将每个模块的处理写在这里。

        // 预编译语言
        list.src("*.js").pipe("digo-babel");
        list.src("*.ts").pipe("digo-typescript", "tsconfig.json");
        list.src("*.coffee").pipe("digo-coffeescript");
        
        list.src("*.less").pipe("digo-less");
        list.src("*.sass", "*.scss").pipe("digo-node-sass");

        // 将 pages/* -> *
        list.src("./pages").pipe("digo-rename", "{name}");

        // 模块化。
        list.src("*.js").pipe(packer.js, {
            resolve: {
                root: ["libs"] // 支持直接从 libs 下查找模块
                extensions: ["", ".ts", ".coffee", ".json", ".js"] // 支持载入其它扩展名
            }
        });
        list.src("*.css").pipe("digo-autoprefixer").pipe(packer.css);
        list.src("*.html", "*.html").pipe(packer.html);
    }).dest("_build");
};

exports.watch = function() {
    digo.watch(exports.build);
};

exports.server = function() {
    digo.startServer({
        port: 8080,
        task: exports.build
    });
};

exports.publish = function() {
    // 先执行常规开发。
    var list = exports.build();
    // 压缩 js/css/html
    list.src("*.js").pipe("digo-uglify-js");
    list.src("*.css").pipe("digo-clean-css");
    list.src("*.html", "*.htm").pipe("digo-html-minifier");
    // 保存所有文件。
    list.dest("_dist");
};
```

模块化
-------------------------------------------
在 js 中，使用 commonjs 规范的 `require()` 函数或 es5 的 `import/export` 语法导入外部模块。

#### a.js
```js
require("./b.js");
```

#### b.js
```js
require("./a.js");
```

要实现

#### digofile.js
```js
exports.default = function() {
    
};
```
