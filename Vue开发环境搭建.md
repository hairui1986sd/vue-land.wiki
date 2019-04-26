# 1. 介绍
Nodejs：Node是一个基于Chrome JavaScript运行时建立的平台， 用于方便地搭建响应速度快、易于扩展的网络应用，实质是对Chrome V8引擎进行了封装。

npm：nodejs下的包管理器（是国外的，在国内使用会很慢），可以使用国内的淘宝npm镜像。

webpack：把无法直接在浏览器中使用的语言（如es6,sass）编译成浏览器支持的形式，资源的合并、压缩混淆。

vue-cli：vue脚手架，用于构建vue项目。vue-cli作为一款mvvm框架语言(vue)的脚手架，集成了webpack环境及主要依赖，对于项目的搭建、打包、维护管理等都非常方便快捷。在开始项目之前，建议先熟悉vue.js基本语法。

vue：Vue.js是一套构建用户界面的渐进式框架。Vue 只关注视图层，采用自底向上增量开发的设计。Vue 的目标是通过尽可能简单的 API 实现响应的数据绑定和组合的视图组件。
# 2. 安装Nodejs
访问官网（https://nodejs.org/en/） 下载，推荐LTS版本，安装过程一路“next”，安装完成后，npm包管理器，是集成在node中的，安装好node，npm自然也就有了。打开命令行工具，验证是否安装成功：

![查看版本，验证是否安装成功](https://github.com/hairui1986sd/hello-world/blob/master/images/Image%202.png)

设置全局模块存放位置和缓存文件夹。在nodejs安装路径下，新建npm_installed和npm_cache两个文件夹。

设置缓存文件夹：`npm config set cache "D:\Developer\nodejs\node_cache"`  ** 一定注意：此处路径不对，路径中不能有空格！！！**

设置全局模块存放路径：npm config set prefix "D:\Developer\nodejs\node_installed"

后续使用命令：npm install xxx -g 安装的包都会在D:\Developer\nodejs\node_installed目录中。

设置环境变量（重要）：将D:\Developer\nodejs\node_installed加入到path环境变量中，可以使得在任意目录下都可以使用cnpm、vue等命令，而不需要输入全路径，因为cnpm、vue等命令安装在这个目录下。
# 3. 安装cnpm或者设置淘宝镜像

由于npm的有些资源被墙，为了更快更稳定,所以我们需要切换到淘宝的npm镜像——cnpm。

方法一：安装cnpm

`npm install -g cnpm --registry=https://registry.npm.taobao.org `

输入cnpm -v 验证是否安装成功。cnpm的方法就是，需要用到npm的地方直接使用cnpm替换就可以了。

方法二：设置npm镜像

临时使用：
`npm --registry https://registry.npm.taobao.org install xxxx`

持久使用（推荐）： 

`npm config set registry https://registry.npm.taobao.org`

`// 配置后可通过下面方式来验证是否成功`

`npm config get registry`

# 4. 安装vue-cli脚手架

vue-cli 提供一个官方命令行工具，可用于快速搭建大型单页应用。该工具提供开箱即用的构建工具配置，带来现代化的前端开发流程。只需几分钟即可创建并启动一个带热重载、保存时静态检查以及可用于生产环境的构建配置的项目。

`执行安装命令： npm install -g vue-cli`

`验证是否安装好： vue -V`

# 5. 创建一个基于WebPack模板的Vue项目

首先选定一个目录，类似于eclipse的工作空间存放代码，如：D:\Developer\Workspaces\git\vue。在命令行中执行：

`cd D:\Developer\Workspaces\git\vue`

`vue init webpack hello-vue`

运行初始化命令的时候回让用户输入几个基本的选项，如项目名称，描述，作者等信息，如果不想填直接回车默认就好。
![vue 初始化](https://github.com/hairui1986sd/hello-world/blob/master/images/Image-4.png)
![vue项目初始化完成](https://github.com/hairui1986sd/hello-world/blob/master/images/Image-5.png)

**需要注意的是项目的名称不能大写，不然会报错。**

Project name (hello-vue) # 项目名称（我的项目）

Project description (A Vue.js project) # 项目描述一个Vue.js 项目

Author 作者（你的名字）

Install vue-router? (Y/n) # 是否安装Vue路由，也就是以后是spa（单页面应用需要的模块）

Use ESLint to lint your code? (Y/n) # 使用 ESLint 到你的代码？ （Y [ yes ] / N [ no ]）

Pick an ESLint preset (Use arrow keys) # 选择一个预置ESLint（使用箭头键）

Setup unit tests with Karma + Mocha? (Y/n) # 设置单元测Karma + Mocha？ （Y/ N）

Setup e2e tests with Nightwatch? (Y/n) # 设置端到端测试，Nightwatch？ （Y/ N）

当然这些都看你自己个人的情况。

安装项目依赖的包（刚初始化的项目是没有依赖的，如果运行会报错误）：

`#进入项目目录`

`cd hello-vue`

`#安装项目依赖的包 `

`npm install `

装完成之后，项目目录下多了node_modules文件夹。
项目目录结构如下：
![目录结构](https://github.com/hairui1986sd/hello-world/blob/master/images/Image-6.png)

build：最终发布代码的存放位置；
config：配置目录，包括端口号等，初学者可以使用默认的即可；
node_modules：这是执行npm install后产生的，里面包含了Node.js和npm依赖的文件以及后续安装的第三方组件或者第三方功能。
src：开发的主要目录，存放源代码，基本要做的事情都在这个目录里，该目录还包含了以下几个目录及文件：
assets：放置一些图片，如：LOGO等；
components：存放组件；
App.vue：主文件，项目入口文件，也可以直接将组件写在这里，而不使用components目录（不建议这样做）；
main.js：项目的核心文件；
router：其中包含index.js，则是项目的路由；
static：一般用于存放静态资源，如图片，字体等；
.babelrc文件：用来设置转码的规则和插件的，一般不需要设置；
# 6. 运行项目
在项目目录下执行：

`npm run dev`

一旦执行这个命令之后，等一小会，会出现如下图所示说明运行成功，在浏览器访问图中的链接：http://localhost:8080/#/ ，这个链接就是我们本地开发的项目主页了，如果没有，说明出错了。
![运行成功](https://github.com/hairui1986sd/hello-world/blob/master/images/Image-7.png)
![浏览器访问](https://github.com/hairui1986sd/hello-world/blob/master/images/Image-9.png)

**(PS：开发完成后执行npm run build会编译我们的源代码生成最终的发布代码，在dist目录下)**

# 7. 浏览器安装Vue Devtools

在使用 Vue 时，官方推荐在你的浏览器上安装 Vue Devtools。它允许你在一个更友好的界面中审查和调试 Vue 应用。 
具体步骤就是： 
1.先翻墙; 
2.然后点Google Chrome的更多-更多工具-扩展程序，然后搜索Vue Devtools;(或者直接点击链接) 
3.按照提示安装就行； 
安装之后Chrome会出现图标，然后只要是Vue的网页，这个图标都会亮，然后你点开控制台（F12）之后就会显示
点开Vue可以看到


由于墙的原因，我们采用手动方式安装：
`git clone https://github.com/vuejs/vue-devtools.git`
`cd vue-devtools`
`npm install (Or yarn install if you are using yarn as the package manager)`
`npm run build`
`Open Chrome extension page`
`Check "developer mode"`
`Click "load unpacked extension", and choose shells/chrome.`


# FAQ

1. 使用命令：npm init webpack hello-vue创建vue项目时报如下错误：

![](https://github.com/hairui1986sd/hello-world/blob/master/images/Image13.png)

原因：因为npm_cache所在的目录有空格造成（D:\Program Files\nodejs\npm_cache\），应该算是npx的一个bug。

解决方法：修改node cache的路径。

查看node的cache所在路径：` npm config list`

结果：cache = "D:\\Program Files\\nodejs\\npm_cache"

修改node的cache路径：` npm config set cache "D:\Developer\nodejs\node_cache"`


常用命令：

npm显示已安装的包：npm list -g --depth 0

npm卸载全局包： npm uninstall xxx -g 