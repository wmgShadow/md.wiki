# hankun-admin目录结构
根目录

    |  –  build  webpack配置
    |  –  config 运行环境配置
    |  –  src  项目目录
        |  – api 接口
        |  – common 全局静态资源
           |  – js
           |  – less
           |  – image 框
           |  – public 公共组件
        |  – components 页面组件
        |  –  entry  入口文件
        |  –  page  页面配置
        |  –  router  路由配置
        |  –  store  VUEX状态管理
        |  –  utils  工具包
        |  –  const  域名常亮配置
        |  –  robots.txt 搜索引擎蜘蛛限制配置文件
        |  –  favicon.ico  系统icon图标

#  基本规范  
#####   文件夹 | 局部变量 | 类名 采用Camel-Case（驼峰式）命名；
#####   全局变量全部采用大写中间_分割；
#####   私有变量命名以_开头；
#####   定义组件在组件内部注释相关参数及回调方法；
#####   尽量避免使用标签以及ID选择器 class选择器采用语义化中间以_或-分割；