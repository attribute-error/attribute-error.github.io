# Assets Library

这个目录是站点的统一素材库，后面所有页面需要的图片、封面、图标、PDF 和下载文件都可以放在这里。

## 目录结构

- `assets/shared/`
  - 放所有页面都可能复用的公共素材
- `assets/shared/avatars/`
  - 头像、个人照片、虚拟形象
- `assets/shared/icons/`
  - 图标、logo、小型标识素材
- `assets/shared/backgrounds/`
  - 背景图、纹理、装饰图
- `assets/home/`
  - 首页专属素材
- `assets/blog/`
  - 博客归档页或博客模块用到的素材
- `assets/posts/`
  - 每篇文章单独使用的封面图、配图、公式截图等
- `assets/downloads/`
  - 简历、PDF、作品集附件、可下载资料

## 推荐命名

- 统一使用小写字母
- 单词之间用 `-` 连接
- 不要使用空格和中文文件名

示例:

- `assets/shared/avatars/my-photo.jpg`
- `assets/home/hero-portrait.webp`
- `assets/blog/blog-cover-01.png`
- `assets/posts/attention-routing-notes/cover.webp`
- `assets/downloads/cv-2026.pdf`

## 以后怎么放

- 个人头像: 放到 `assets/shared/avatars/`
- 首页插图: 放到 `assets/home/`
- 博客列表封面: 放到 `assets/blog/`
- 某篇文章的图: 在 `assets/posts/文章-slug/` 下单独建一个文件夹
- 简历和附件: 放到 `assets/downloads/`
