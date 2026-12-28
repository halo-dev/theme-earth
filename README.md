# Earth

Halo 2.0 的默认主题。

![Earth](./screenshot.jpg)

## 使用方式

1. 手动从以下地址下载主题包并在 Console 的主题管理界面安装，安装方式可参考：<https://docs.halo.run/user-guide/themes>
   - https://www.halo.run/store/apps/app-KgWqR
   - https://github.com/halo-dev/theme-earth/releases

2. 如果安装了[应用市场](https://www.halo.run/store/apps/app-VYJbF)插件，可以直接在应用市场中搜索`Earth`并安装。

## 插件支持

Earth 主题支持以下 Halo 插件：

- 友情链接（/links）：<https://www.halo.run/store/apps/app-hfbQg>
- 图库（/photos）：<https://www.halo.run/store/apps/app-BmQJW>
- 瞬间（/moments）：<https://www.halo.run/store/apps/app-SnwWD>
- 多语言（/en）：<https://www.halo.run/store/apps/app-dyauyz31>

安装并启用多语言插件后，Earth 会在顶部导航栏右侧自动提供语言切换器，并让内容、分页与导航链接保持当前语言的路径。主题同时适配了从右到左（RTL）语言，页面方向、间距和对齐会自动镜像。

如果希望使用多语言插件自带的切换器，可将展示位置设为嵌入，并填写以下选择器：

```css
#header-language-switcher
```

启用内置切换器后，Earth 自带的语言切换器会自动隐藏，避免出现重复入口。

为了获得更好的体验，你还可以安装以下插件（如果需要）：

- Shiki 代码高亮：<https://www.halo.run/store/apps/app-kzloktzn>
- lightgallery.js 灯箱：<https://www.halo.run/store/apps/app-OoggD>

## 开发

```shell
git clone git@github.com:halo-dev/theme-earth.git ~/halo2-dev/themes/theme-earth
```

```shell
cd ~/halo2-dev/themes/theme-earth
```

```shell
pnpm install
```

```shell
pnpm dev
```

主题开发文档可查阅：<https://docs.halo.run/developer-guide/theme/prepare>

## 构建

```shell
pnpm build
```

然后将 `dist` 目录的 `ZIP` 格式压缩包在 Halo 后台上传安装即可。
