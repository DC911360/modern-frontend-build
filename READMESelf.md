# 从 import 到浏览器执行：彻底搞懂 ESM、CommonJS、Webpack、Vite 与 Runtime

## 前言： 前端工程的本质问题
现在前端开发，每天都在写：
```js
import { createApp } from 'vue'
import utils from './utils'
export default App 
```
浏览器不认识这些代码

浏览器真正执行的是：
```html
<script src="/assets/index.xxx.js"></script>
<!-- 或者 -->
<script type="module" src="/main.js"></script>
```

那么中间都发了什么？
```text
    开发者源码？
        |
        |
     模块系统（CommonJS /ESM）
        ｜
        ｜
     构建工具 （webpack /vite/Rollup）
        |
        |
     产物（js/css/chunk/runtime）
        ｜
        ｜
     浏览器加载
        ｜
        ｜
     JS Engine 执行

```
理解这条链路， 基本就能理解现代工程体系。

-------

# 一、 模块系统的演进：为什么需要 ESM？
## 1.1 最早的 JavaScript 没有模块

```html
    <script src="a.js"></script>
    <script src="b.js"></script>
    <script src="c.js"></script>
```

所有变量都挂在全局：
```js
var name = 'hello'
```
容易冲突
```js
// a.js
var user ={}

//b.js 
var user ={}
```
后面出现各种模型方案

# 二、 CommonJS： Node.js 世界的模块系统

## 2.1 CommonJS 解决什么问题？
Node.js 出现以后，需要：
- 文件隔离
- 模块加载
- 依赖管理

于是出现：
```js
const fs = require('fs')
```
导出
```js
    module.exports ={
        name:'demo'
    }
```

## 2.2 CommonJS 本质
CommonJS 是：
> 运行时加载模块

例如：
```js
const a = require('./a')
```

执行过程
```text
require()
   |
   |
 找到文件
   |
   |
读取代码
   |
   |
执行模块
   |
   |
返回 module.exports
```
也就是说
```js
require('/a')

//类似
const code = readFile('./a.js')
execute(code)
return exports
```

## 2.3为什么CommonJS 不适合浏览器？
因为： 浏览器需要提前知道：
 - 依赖关系
 - 加载顺序
 - 文件数量
但是CommonJS：
```js
if(condition){
    require('./a')
}
```
依赖动态产生。
浏览器无法提前分析： 我要加载哪些文件？，所以出现了 ESM。

# 三、ESM 现代 JavaScript  官方模块系统
ESM:
ESMAScript Module
语法：
```js
import { foo } from './a.js'

export const foo=1
```

## 3.1 ESM 最大区别：静态分析
```js
    import { a }  from './a.js'
```
浏览器在执行之前就知道
```text
    main.js
       |
       |
      需要
       |
       |
      a.js
```
形成了依赖图：
```text
  main.js

      /      \

   a.js      b.js

      \
       
      c.js
```
这就是为什么 ESM 支持：
- Tree Shaking
- Code Splitting
- 预加载
- 静态优化


# 四、Tree Shaking 为什么依赖 ESM？
```js
//utils.js
export function a(){}   // 静态结构
export function b(){}  // 静态结构


//使用
import { a } from './utils'

//构建工具分析
// utils 进行标记
a 使用
b 未使用

//删除 剩下
function a(){}
```

这就是 Tree Shaking 

而 CommonJS：
```js
module.exports={
    a,b
}

//运行时才确定
```

# 五、Webpack：为什么需要RunTime？

Webpack 出现之前：
浏览器“
```text
一个文件
  |
 执行
```
现代项目：
```text
1000+ modules
    ↓
  bundle
    ↓
  chunk
    ↓
runtime 管理
```

Webpack 做了什么？
核心：
> 把各种模块转成浏览器可以执行的形式

# 六、 Webpack Bundle 架构
一个典型 webpack 输出
```text
dist
  ├── runtime.js
  ├── vendors.js
  └── app.js
```

## 6.1 runtime.js 做了什么？
runtime 是 webpack 自己的小型模块系统
源代码
```js
import a from './'

//Webpack 转换

modules={
    "./a.js":function(module,exports){}
}
```

Runtime:
负责：
1 负责模块缓存
```text
//第一次
执行模块
保存 exports
//第二次
直接返回缓存
```
2 模块执行
```text
require 
   ↓
找到 module function
   ↓
  执行
   ↓
返回exports 
```

3 Chunk 加载
```js
import('./about')
//转换：
__webpac_require__.e('about')

```

Runtime 负责：
```text
    常见 script 标签
          ↓
     加载 chunk.js
          ↓
     执行 chunk
          ↓
     resolve Promise
```

所以： Webpack Runtime 本质：浏览器里的一个 Mini Module Loader。


# 七、 Vite 为什么不需要传统 Runtime？
vite 来开发模式：不是 Bundle
浏览器直接执行：
```js
<script type="module">

//例如
import React from 'react'

//浏览器
main.js
    ↓
React.js
    ↓
react-dom.js
```
天然支持模块
所以：vite dev:
```text
    ESM
     +
    浏览器 Module Loader
```
没有： webpack runtime

# 八、 Vite build 未什么有需要 Rollup?
生产环境： 如果有 1000 + 歌请求
```text
a.js
b.js
c.js
...
```
性能不好。所以 build
```text
    ESM 源码
      ↓
    Rollup
      ↓
    Bundle
      ↓
    优化产物
```

Rollup 负责：
 - Tree Shaking
 - 合并模块
 - Code Splitting


# 九、Webpack vs Vite 本质区别
Webpack 
 思想： 所有东西都是模块=> webpack 管理模块 => 生成 Runtime => 浏览器执行
 架构：Webpack Runtime => modules => chunks

Vite
 开发：浏览器=> ESM Loader => 源码
 生产：Rollup=> 优化 Bundle


# 十、Rolldown：下一代构建方向
传统： Webpack JavaScript 慢
Rollup: JavaScript  Tree Shaking 强
Rolldown: Rust + Rollup API 兼容 + 高速解析
目标：Vite=> Rolldown => 统一开发与生产构建能力

# 十一、从 import 到 浏览器执行完整路径
```js
import App from './App.vue'
```
完整过程：
```text
1 源码 App.vue
     ↓
2 Vite plugin 解析vue 文件
     ↓
3 转换 render function
     ↓
4 ES Module
     ↓
5 浏览器请求
     ↓
6 JS Enginegine
     ↓
7 执行 import graph
     ↓
8 创建组件
     ↓
9 渲染 DOM
```



最核心的一句话
> EMS 是语言层面的模块语法，Webpack/Vite/Rollup 是工程处理工具，Runtime 是Bundle 后为了浏览器继续理解模块关系的运行时系统


- CommonJS 和 webpack 模块系统为什么这么像
- ESM 为什么支持 Tree Shaking
- Webpack runtime 到底干什么
- Vite 为什么开发不用 bundle
- Vite build 为什么又回到 Rollup
- Chunk 加载是谁管理
- 浏览器到底执行什么代码



