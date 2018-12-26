# 背景 老项目依赖的包要统一更新
安装：
npm install -g npm-check-updates

使用：

检查package.json中dependencies的最新版本：
ncu

更新dependencies到新版本：
ncu -u

更新全部dependencies到最新版本(包括当前指定版本范围满足最新版本号的,比如^4.2.0 -> ^4.3.0)：
ncu -a