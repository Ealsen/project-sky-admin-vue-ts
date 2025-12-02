# project-sky-admin-vue-ts
- 苍穹外卖后台管理前端

- 这是一个典型的基于Vue 2.x + TypeScript的企业级后台管理系统项目结构，采用了现代化的前端技术栈。

## 项目文件结构

```
project-sky-admin-vue-ts/
├── src/
│   ├── styles/
│   │   └── icon/
│   │       └── iconfont.css
│   ├── utils/
│   │   └── common.ts
│   ├── router.ts
│   └── views/
│       ├── statistics/
│       │   └── index.vue
│       ├── orderDetails/
│       │   └── index.vue
│       ├── setmeal/
│       │   └── index.vue
│       ├── dish/
│       │   ├── index.vue
│       │   └── addDishtype.vue
├── package.json
└── vue.config.js
```


## 技术栈分析

### 核心框架
- **Vue.js 2.6.10**: 主要的前端框架
- **TypeScript 3.6.2**: JavaScript的超集，提供类型安全
- **Vue Router 3.1.2**: Vue的路由管理

### UI组件库
- **Element UI 2.12.0**: 基于Vue的桌面端组件库

### 状态管理
- **Vuex 3.1.1**: Vue应用的状态管理模式+库
- 相关装饰器支持:
    - `vue-class-component`
    - `vue-property-decorator`
    - `vuex-class`
    - `vuex-module-decorators`

### 构建工具
- **Vue CLI 3.11.0**: 标准化的工具链
- **Webpack 4.39.3**: 模块打包工具
- **Babel**: JavaScript编译器

### 样式处理
- **Sass/SCSS**: CSS预处理器
- **CSS Modules**: 可选的CSS模块化方案

### HTTP客户端
- **Axios 0.19.0**: 基于Promise的HTTP客户端

### 其他重要依赖
- **ECharts 5.3.2**: 数据可视化图表库
- **Moment.js 2.24.0**: 日期处理库
- **NProgress 0.2.0**: 顶部进度条组件
- **js-cookie 2.2.1**: Cookie操作库

### 开发环境配置
从`vue.config.js`可以看出:
- 配置了开发服务器代理
- 使用了`style-resources-loader`处理样式资源
- 支持热重载和source map调试

### 项目相关教程
- [黑马程序员Java项目实战《苍穹外卖》，最适合新手的SpringBoot+SSM的企业级Java项目实战](https://www.bilibili.com/video/BV1TP411v7v6/?p=181)
