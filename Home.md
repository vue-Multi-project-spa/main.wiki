# 背景
对于一个大型单页面项目，子业务线众多，为了剥离子业务，使子业务成为独立项目，独立开发，独立发版，而又保留单页面的优势。使用了下面介绍的项目组织方式。
# src下目录结构
<pre>
src
├── assets          // 资源目录 图片，样式，iconfont
├── components      // 全局通用组件
├── config          // 项目配置，拦截器，开关
├── plugins         // 插件相关，生成路由、请求、store 等实例，并挂载 Vue 实例
├── directives      // 拓展指令集合
├── routes          // 路由配置
├── service         // 服务层
├── utils           // 工具类
├── views           // 工具类
└── main.js         // 视图层
</pre>
