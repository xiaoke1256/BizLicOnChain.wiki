```
npm install keythereum
```
然后编辑以下脚本
```
var keythereum = require("keythereum");
 
var datadir = "C:\\Users\\sam\\AppData\\Roaming\\Ethereum";

var address= "0xc8096d713000002c77e4eb62f0000ead5f105a7e";//要小写
const password = "mypass";
var keyObject = keythereum.importFromFile(address, datadir);
var privateKey = keythereum.recover(password, keyObject);
console.log(privateKey.toString('hex'));
```
把上述内容保存为一个js文件，命名为test.js。运行文件 node test.js 就可以在命令行中看到hex的输出了。

注：如果发生安装过程缓慢等问题换用 cnpm。

https://blog.csdn.net/northeastsqure/article/details/79476831