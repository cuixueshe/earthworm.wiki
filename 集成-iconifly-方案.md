## 前言

在这里 issue 中讨论了下方案：[关于项目中的 SVG 标签影响代码可读性问题](https://github.com/cuixueshe/earthworm/issues/566)

- [Iconify for Tailwind CSS](https://iconify.design/docs/usage/css/tailwind/) - 教你怎么在 tailwind 里面用 iconify
- [Innei/Shiro](https://github.com/Innei/Shiro) - 内神的项目已经很全面了，也是 tailwind + iconify，参考 icon 方案

## Icon 预览网站

- [Icon Sets - Iconify](https://icon-sets.iconify.design/?keyword=twemoji) - iconify 官方的图标检索平台
- [Icônes](https://icones.js.org/) - 托尼写的图标检索平台，体验下来，比官方的好用多了

## [egoist/tailwindcss-icons](https://github.com/egoist/tailwindcss-icons) 方案（选择）

### 优缺点

- **优点**：智能提示很舒服，写法上更偏向 unocss 的使用
- **缺点**：带来的问题就是开销更大，因为它是直接把全部的 `icon` 生成在 `components` 里, 然后再交给 `Tailwind CSS` 从里面进行挑选再输出到我们的 `css` 文件中的，不过问题不大

### 安装依赖

```bash
pnpm add -D @egoist/tailwindcss-icons

# 这里拿 Phosphor Icons 用于示例，正好项目中也有需要用到的
pnpm add -D @iconify-json/ph
```

### 配置 tailwind.config.js 文件

```js
const {
  iconsPlugin,
  getIconCollections,
} = require("@egoist/tailwindcss-icons");

export default {
  plugins: [
    iconsPlugin({
      // 配置需要的 icon 包就行（需要安装）
      collections: getIconCollections(["mdi", "lucide"]),
    }),
  ],
}
```

### 使用示例

```html
<!-- pattern: i-{collection_name}-{icon_name} -->
<span class="i-mdi-home"></span>
```

在 IDE 中真实使用体验

![1712993190364.png](https://cdn.jsdelivr.net/gh/fengstats/blogcdn@main/2024/1712993190364.png)

## [iconify/tailwind](https://github.com/iconify/iconify/tree/main/plugins/tailwind) 方案（舍弃）

### 优缺点

- **优点**：基于 `JIT` 动态加载生成，开发时开销更小
- **缺点**：写法有点恶心 + 没有提示

```bash
pnpm add -D @iconify/tailwind
```

### 配置 tailwind.config.js 文件

```js
const { addDynamicIconSelectors } = require("@iconify/tailwind");

export default {
  plugins: [addDynamicIconSelectors()],
}
```

### 使用示例

```html
<span class="icon-[mdi-light--home]"></span>
```
