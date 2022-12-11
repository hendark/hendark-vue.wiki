**1. 为什么要学习Vue2源码？**
* 目前我们项目基本都是使用Vue框架的2.0+版本，了解Vue2源码将提升我们对Vue的开发水平。
* 个人能力的提升要求我们不仅仅要会使用框架，更应该去思考是如何实现的，其中涉及的设计模式或者比较巧妙的方法，我们可以去学习，看看是否能应用到我们的开发场景。
* 学习源码能了解整个框架的处理流程，对于规避bug和定位处理bug能力大大提升。
***
**2. 如何开始学习Vue2源码？**
> 2.1 了解源码结构

npm i 安装依赖<br/>
benchmarks --性能测试相关<br/>
dist --打包的路径<br/>
examples --官方调试例子<br/>
flow --类型检测<br/>
packages --包<br/>
scripts --打包脚本<br/>
src<br/>
  compiler --模板编译<br/>
  core --核心模块<br/>
  platforms --平台相关<br/>
  server --服务端渲染相关<br/>
  sfc --解析单文件（script,style,template）<br/>
  shared --共享的方法属性`<br/>
> 2.2 了解Vue调试环境

打包入口： scripts/config.js(web-full-dev,web-runtime-cjs-dev,web-runtime-esm...)<br/>
// Runtime+compiler development build (Browser)<br/>
  'web-full-dev': {<br/>
    entry: resolve('web/entry-runtime-with-compiler.js'),<br/>
    dest: resolve('dist/vue.js'),<br/>
    format: 'umd',<br/>
    env: 'development',<br/>
    alias: { he: './entity-decoder' },<br/>
    banner<br/>
  }<br/>
我们可以主要关注Runtime+compiler。具体打包input入口文件src\platforms\web\entry-runtime-with-compiler.js，打包输出文件dist/vue.js。<br/>
执行npu run dev开始打包代码调试