#### 示例：通过 Node API 调用 digo 并执行任务

```js
var digo = require("digo");
var tasks = digo.loadDigoFile("digofile.js"); // 载入配置文件。
digo.run(tasks.default); // 执行 default 任务。
digo.then(function() {
    // 任务执行完成的回调。
});
```
