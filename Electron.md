* 使用 sqlite3
1. npm install sqlite3
1. 安装后的 sqlite3 如果在 node.js 环境中是可以使用的，但是加载到 Elect的on 中时，就会出现 lib 找不到的问题，这时候，需要使用 electron-rebuild 重新编译
1. npm i electron-rebuild --save-dev
1. 运行 ./node_modules/.bin/electron-rebuild 或者 .\node_modules\.bin\electron-rebuild.cmd
1. 如果还不行，（未验证）把 node_modules/sqlite3/lib/binding/ 下的 electron-v0.36-darwin-x64 改成 node-v47-darwin-x64