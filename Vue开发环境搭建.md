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

设置缓存文件夹：npm config set cache "D:\Program Files\nodejs\npm_cache"

设置全局模块存放路径：npm config set prefix "D:\Program Files\nodejs\npm_installed"

后续使用命令：npm install xxx -g 安装的包都会在D:\Program Files\nodejs\npm_installed目录中。

设置环境变量（重要）：将D:\Program Files\nodejs\npm_installed加入到path环境变量中，可以使得在任意目录下都可以使用cnpm、vue等命令，而不需要输入全路径，因为cnpm、vue等命令安装在这个目录下。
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
# 6. 运行项目
在项目目录下执行：

`npm run dev`

一旦执行这个命令之后，等一小会，会出现如下图所示说明运行成功，在浏览器访问图中的链接：http://localhost:8080/#/ ，这个链接就是我们本地开发的项目主页了，如果没有，说明出错了。
![运行成功](https://github.com/hairui1986sd/hello-world/blob/master/images/Image-7.png)
![浏览器访问](https://github.com/hairui1986sd/hello-world/blob/master/images/Image-9.png)

**(PS：开发完成后执行npm run build会编译我们的源代码生成最终的发布代码，在dist目录下)**










常用命令：

npm显示已安装的包：npm list -g --depth 0