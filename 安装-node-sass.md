Welcome to the react-all-demo wiki!

node-sass 淘宝镜像 npm install node-sass --save-dev --registry=https://registry.npm.taobao.org

--registry=https://registry.npm.taobao.org 淘宝npm包镜像  
--disturl=https://npm.taobao.org/dist 淘宝node源码镜像，一些二进制包编译时用   
--sass-binary-site=http://npm.taobao.org/mirrors/node-sass 这个才是node-sass镜像

第一种方式：
在 npmrc 文件里 加一行 SASS_BINARY_SITE=https://npm.taobao.org/mirrors/node-sass/                
如果没有 npmrc 文件，就在命令行里执行如下命令（不管有没有，都可以执行如下命令）：                                                   
npm config set SASS_BINARY_SITE https://npm.taobao.org/mirrors/node-sass/                             
这样就会自动生成一个 有这行代码的 npmrc 文件，或者在已有的 npmrc 文件里添加这行代码

第二种方式：
设置SASS_BINARY_PATH环境变量 set SASS_BINARY_PATH=E:/win32-x64-46_binding.node 文件名根据自己下载的文件自行修改
然后再次安装，可以看到我们安装成功了

