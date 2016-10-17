Webpack进行React开发入门

# Webpack浅尝
使用今天参考 Webpack 和 ES6 进行 React 开发 小小尝试了一下。
先把网上的示例代码git clone到本地，然后运行
```sh
1.  npm install  
2.  npm run build  
3.  npm run dev  
```
# 试验过程中遇到的问题
1.发现原工程的package.json 文件缺少相关联的文件 less 和file-loader，然后修改package.json添加这两个文件

      ("file-loader": "^0.9.0",
      "less": "^2.7.1",
 然后运行npm run dev，还是报错如下：

    > react-webpack-es6@1.0.0 dev 
    > webpack-dev-server --devtool eval --progress --colors --hot --content-base build

     70% 1/1 build modulesevents.js:85
     throw er; // Unhandled 'error' event
            ^
    Error: listen EADDRINUSE
    at exports._errnoException (util.js:746:11)
    at Server._listen2 (net.js:1129:14)
    at listen (net.js:1155:10)
    at net.js:1253:9
    at GetAddrInfoReqWrap.asyncCallback [as callback] (dns.js:81:16)
    at GetAddrInfoReqWrap.onlookup [as oncomplete] (dns.js:99:10)

    npm ERR! Darwin 14.5.0
    npm ERR! argv "node" "/usr/local/bin/npm" "run" "dev"
    npm ERR! node v0.12.0
    npm ERR! npm  v3.4.0
    npm ERR! code ELIFECYCLE
    npm ERR! react-webpack-es6@1.0.0 dev: `webpack-dev-server --devtool eval --progress --colors --hot --content-base build`
    npm ERR! Exit status 1)
尝试了重新install和build 都不行，重新删除工程再跑了一遍上述过程还是不对。然后就猜想是不是已经有一个连接存在了，所以再run dev所以就报了Error: listen EADDRINUSE这个错。然后google了一下，这个EADDRINUSE的意思是Address already in use。原因是我原来有一个终端原来跑着npm run dev 然后使用ctrl+z 终止的而不是使用ctrl+c(两种区别稍后分析)。于是我关了一个终端，然后运行npm run dev就终于运行正确了。

# 小结
经过这个小试验，发现问题要注意问题的症状和提示，然后分析一下，再寻找答案，然后尝试。而不是不先思考直接尝试，这样很容易抓瞎浪费时间啊。
