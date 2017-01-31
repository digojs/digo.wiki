digo 是一个构建引擎，本身并不提供打包网站的功能。

digo 的插件 [digo-web-pack](https://github.com/digojs/digo-web-pack) 提供了和 webpack 类似的功能。

##### webpack:
```js
module.exports = {
    entry: "entry.less",
    loaders: [
        { test: /\.less$/, loader: "style!css!less" }
    ]
};
```

##### digo:
```js
digo.src("entry.less").pipe("digo-web-pack", function(list, packer) {
    list.src("*.less").pipe("digo-less").pipe(packer.css);
});
```
得益于 digo 的设计，digo-web-pack 让用户具有更多的自定义空间，总体配置起来比 webpack 更简单、直观。