# 多工程单页面应用
## 背景
对于一个大型单页面项目，子业务线众多，为了剥离子业务，使子业务成为独立项目，独立开发，独立发版，而又保留单页面的优势。使用了下面介绍的项目组织方式。

单页面还要搞 多项目，在主程序提供的功能，子模块开发限制等面，定一个基调：
   1.  首屏加载时间的问题 优先级低
   2.  由于问题1， 所以 能集成到主程序的功能，不要放到 子模块中，使子模块加载时间缩短， 更像一个应用
   3.  

## 主项目src下目录结构
<pre>
src
├── assets          // 资源目录 图片，样式，iconfont
├── components      // 全局通用组件
├── config          // 项目配置，拦截器，开关
├── plugins         // 插件相关，如：store, i18n等
├── filter          // 全局过滤器
├── directives      // 拓展指令集合
├── routes          // 路由配置
├── service         // 服务层
├── utils           // 工具类
├── views           // 视图层 主要是首页
└── main.js         // 入口文件，实例化Vue，注入route，store，directives，filter, component
</pre>
## 子项目src下目录结构
是一个简单事例，其实项目的组织方式赋予子业务灵活度很高，结构不限于下面的结构
<pre>
src
├── assets          // 资源目录 图片，样式，iconfont
├── components      // 业务组件
├── routes          // 路由配置
├── ......
└── main.js         // 入口文件（调用全局 注册函数）
</pre>

## 1. components文件夹
主要存放 全局通用的组件，组件是.vue文件。 index.js 是出口
<pre>
components
├── com_a
├── com_b   
    ├── b.vue
    ├── b1.vue
    ├── ...
    └── index.vue
└── index.js
</pre>

### index.js暴露所有组件

<pre>
import com_a from './com_a'
import com_b from './com_b'


export {

}

</pre>
## 2.  plugins文件夹


## 3. filter文件夹
## 4. directives文件夹
## 5. routes文件夹
## 6. service文件夹
## 7. utils文件夹
## 8. views文件夹
## 9. main.js文件