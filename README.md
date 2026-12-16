# 测试怎么做？

## 1. 先确定项目边界和代码版本

```bash
git status --short
```

检查当前版本，有没有未提交的版本。

```bash
git log -3 --oneline
```

查看历史提交记录。

同时查看目录结构，确认技术栈。

### （1）通过 package.json 判断

```text
发现 package.json
    ↓
判断为 Node.js 生态项目
    ↓
发现 package-lock.json
    ↓
通常使用 npm 管理依赖
    ↓
继续检查 package.json
    ↓
判断具体框架和依赖
```

### （2）通过文件格式判断

`.uvue` 是 uni-app x 的页面/组件文件格式，不是普通 Vue 项目常见的 `.vue`。

### （3）通过后端目录判断

后端文件夹：

- `prisma`：数据库封装
- `src`：
  - `commomm`：全局通用组件
  - `modules`：接口业务模块
  - `prisma`：数据库操作封装

## 2. 建立页面地图

### （1）前端页面 pages.json

- `pages`：注册页面配置
- `globalStyle`：全局导航栏背景配置
- `tabBar`：底部导航栏
- `uniIdRouter`：配置页面用户身份认证

### （2）app.uvue

专门负责应用级的事情，生命周期。

### （3）项目目录说明

- `api`：负责前端与后端服务器进行数据交互
- `components`：公共组件，存放可重复使用的页面组件
- `constants`：常量环境配置
- `node_modules`：存放第三方库和依赖
- `pages`：存放用户实际看到的页面
- `static`：存放图片、图标等静态资源
- `stores`：管理共享数据 Pinia
- `types`：定义数据的属性和类型，类似数组
- `uni-app`：uni-app 模块插件
- `unpackage`：编译打包产物
- `utils`：存放可以被多处调用的工具函数

### （4）后端地图（主要看 src）

1. `.app.module.ts`：可以看到模块注册，以此来判断功能。
2. 查看业务模块的 `.module.ts` 文件，再看 `controller.ts` 文件（一个文件夹负责一个项目的全流程）。

## 3. 检查前后端接口契合

## 4. 检查异常和边界情况

## 5. 检查数据以及数据的隔离

## 6. 做不写数据的运行验证
