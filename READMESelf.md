# 现代前端构建与运行原理 Modern-frontend-build & Runtime
A deep dive into modern frontend module systems and build tools — from CommonJS and ESM to Webpack, Vite, Rollup, and Rolldown.（深入理解现代前端模块系统与构建工具：从 CommonJS、ESM 到 Webpack、Vite、Rollup 和 Rolldown。）

> 从源码到浏览器执行，深入理解现前端模块系统、构建工具运行机制


## 前端模块历史演进
```text
    <script>
        ↓
       IIFE
        ↓
    CommonJS
        ↓
     AMD/CMD
        ↓
     ESModule
        ↓
     Native ESM + Modern Build Tool

```

## 为什么需要理解现代前端构建体系？
随着前端应用规模扩大，一个简单的 JavaScript 文件执行流程变得越来越复杂：
开发者编写：
```js
    import Button from './Button'
```

浏览器最终执行：
bundle.js
最终经历：

```text
    Source Code
        ↓
    Module System
        ↓
      Parser
        ↓
    Dependency Graph
        ↓
    Build Tool
        ↓
      Chunk
        ↓
      Bundle
        ↓
     Runtime
        ↓
    Browser Execution

```
- 为什么需要 ESM？
- 为什么 Webpack 需要 Runtime
- 为什么 Vite Dev 不需要 Bundle？
- 为什么生产环境人需要 Build？
- Chunk 和 Bundle 有什么区别？


本项目主要探索现代前端工程体系的底层原理：
- JavaScript 模块系统(CommonJS / ESM)
- Node.js 模块加载机制
- AST 与 代码解析
- Module Graph / Chunk Graph
- Webpack Runtime 原理
- Vite Dev / Build  模型
- Rollup / Rolldown 构建体系
- 浏览器模块加载 与 之小姑你机制



----------

# 整体知识地图

现代前端执行路径：

```text

    Source Code
        ↓
    Module System （CommonJS/ ESM）
        ↓
    Parser （AST）
        ↓
    Dependency Analysis （Module Graph）
        ↓
    Build System （Webpack/Vite/Rollup）
        ↓
      Chunk 
        ↓
      Bundle
        ↓
      Runtime
        ↓
    Browser Execution

```

---------


# 二、JavaScript 模块系统

## 2.1 CommonJS
  commonjs
  - CommonJS 出现背景
  - require 原理
  - module.exports 与 exports
  - 同步加载模型
  - Node.js Module Loader
  - require.cache
  - CommonJS 与 Tree Shaking
  
  核心问题：
  
  > Node.js 为什么选择 CommonJS？


## 2.2 ESM （ECMAScript Module）

  ESM
  - import/ export
  - 静态依赖分析
  - Module Record
  - Live Binding
  - ESM Loader
  - Dynamic Import
  - Tree Shaking 原理

  核心问题：
  > 为什么 ESM 更适合现代前端构建




--------


# 三、 Node.js 模块运行机制

## CommonJS Runtime
 - require 加载流程
 - Module 对象
 - exports 创建过程
 - 模块缓存机制

 ## Node ESM Loader

 - import 加载流程
 - Module Graph
 ESM 与 CommonJS 混合使用

 核心问题：
 > Node.js 如何让 JavaScript 支持模块化？



 # 四 JavaScript 编译与代码分析

 ## AST
 - Lexer
 - Parser
 - AST Tree
 - Babel AST
 - ESTree

 核心问题：
 > 构建工具如何理解你的 JavaScript？


 ---------

 ## Dependency Graph
 - Module Graph
 - Dependency Analysis
 — Import / Export 分析

 实例：

 ```js
    |
    + --- App.js
    |
    + --- utils.js
    |
    + --- vue

 ```

 核心问题 

 > 为什么 Webpack / Vite 需要建立模块依赖图



 ---

 # 五、Webpack 构建体系

 ## 5.1 Webpack 基础

 - Webpack 是什么
 - Compiler
 - Compilation
 - Loader
 - Plugin
 - Entry
 - Output

核心问题
> Webpack 如何 把源码变成浏览器可执行的代码


## 5.2 Webpack 构建流程

```text
    Source Code
        ↓
      Loader
        ↓
      Parser
        ↓
       AST
        ↓
    Module Graph
        ↓
    Chunk Graph
        ↓
      chunk
        ↓
      Bundle
```

## 5.3 Chunk/Bundle/Asset

- Module
- Chunk
- Bundle
- Asset
- vendors chunk
- runtime chunk

核心问题：
> Chunk 和 Bundle 到底有什么区别

-----------

# 六、 Webpack  Runtime 原理

重点章节：
## Runtime 是什么？
webpack 为什么需要 Runtime？

## Module Runtime

- module registry
- module factory
- module cache
- _webpack_require_

```text
    require(moduledId)
          ↓
     module factory
          ↓
    module.exports
          ↓
        cache
```

## chunk Runtime

- Code Splitting
- Dynamic Import
- Chunk Loading
- Chunk Mapping 


```text
    import ('./User')
         ↓
      chunkId
         ↓
      filename
         ↓
     load script
         ↓
    execute Module

```

核心问题：

> Webpack 如何在浏览器中实现自己模块系统？


# 七、 Vite 构建体系

## 7.1 Vite Dev
> 利用浏览器 Native ESM ，减少开发阶段 Bundle

```text
    Browser
       ↓
    ESM Import
       ↓
  Vite DEV Server
       ↓
Module Transform
       ↓
Browser Execute

```

- Native ESM
- Dependency Pre-bundling
- esbuild
- HMR


## 7.2 Vite build
- Rollup
- Rolldown
- Production Bundle
- Tree Shaking
- Code Splitting


```Text
    Source
      ↓
     AST
      ↓
 Module Graph
      ↓
    ChunK
      ↓
    Bundle
      ↓
Production Assets
```


# 八 、Webpack VS Vite
对比
| |Webpack|Vite|
|-|-|-|
|开发模式|Bundle|Native ESM|
|模块加载|Runtime|Browser Loader|
|启动速度|较慢|较快|
|Dev Server|Bundle输出|按需转换|
|生产构建|Webpack|Rollup/Rolldown|
|Runtime|需要|依赖浏览器|

核心问题：
> Vite 为什么不需要传统的 Webpack Runtime？

-------

# 九、 浏览器 JavaScript 执行模型

browser-runtime
 - script Loading
 - Module Script
 - ESM Loader
 - Event Loop
 - Cache
 - Network Loading
 - HTTP Cache

 核心问题：
 > 浏览器如何加载和执行 JavaScript

 ----- 

# 十、现代前端构建趋势
future
- Rollup
- Rolldown
- RSpack
- SWC
- esbuild
- Rust Toolchain

核心问题：
> 下一代前端构建工具为什么越来越依赖 Rust

# 总结： 现代前端工程体系

```text
        JavaScript
            ↓
        Module System (CommonJS / ESM)
            ↓
         Compiler (AST)
            ↓
        Dependency Graph (Module Graph) 
            ↓
        Build Tool (Webpack/Vite)
            ↓
          Bundle
            ↓
         Runtime
            ↓
         Browser
```


理解：
> 一行 import 代码，从源码开始，到最终在浏览器执行，中间到底发生了什么

