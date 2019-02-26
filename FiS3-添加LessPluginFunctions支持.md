- 更换`fis-parser-less`为新版的 [fis-parser-less-2.x](https://www.npmjs.com/package/fis-parser-less-2.x)
- 安装 [less-plugin-functions](https://www.npmjs.com/package/less-plugin-functions)
- 修改`fis-conf.js`中的less parser。参考以下代码

```javascript
const LessPluginFunctions = require('less-plugin-functions');

fis.match('*.less',{
  parser: fis.plugin('less-2.x',{
    javascriptEnabled: true,
    plugins:[new LessPluginFunctions()]
  }),
  rExt: '.css'
})
```