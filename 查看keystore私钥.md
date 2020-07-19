```
npm install keythereum
```
然后运行
```
var keythereum = require("keythereum");
 
var datadir = "C:\\Users\\sam\\AppData\\Roaming\\Ethereum";
```
```
var address= "0xc8096d713000002c77e4eb62f0000ead5f105a7e";//要小写
const password = "mypass";
var keyObject = keythereum.importFromFile(address, datadir);
var privateKey = keythereum.recover(password, keyObject);
console.log(privateKey.toString('hex'));
```
把上述内容保存为一个js文件，运行文件 node test.js 就可以在命令行中看到hex的输出了

https://blog.csdn.net/northeastsqure/article/details/79476831