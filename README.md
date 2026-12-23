# 深圳 DIY · SZDIY

这里是 [szdiy.org](https://szdiy.org/) 的源码仓库。SZDIY 是一个由成员共同维护的自由软硬件社区，2009 年成立于深圳。

第一次来，可以先看[每周聚会](https://szdiy.org/meetup)和[如何参与](https://szdiy.org/participate)。想知道大家做过些什么，可以翻翻[项目](https://szdiy.org/projects)和[历史照片](https://szdiy.org/history)。

This repository contains the source for [SZDIY](https://szdiy.org/), a member-run free software and open hardware community in Shenzhen. Our [Thursday meetups](https://szdiy.org/meetup) are free and open to everyone.

## 补充或更正内容

欢迎提交 Pull Request，也可以[开一个 Issue](https://github.com/szdiy/szdiy.github.io/issues/new)，附上页面地址、需要修改的地方和可供核对的资料。只改几处文字，可以直接在 GitHub 上编辑对应的 Markdown 文件。

| 要修改的内容 | 源文件 |
| --- | --- |
| 首页、聚会时间和地址 | [index.md](index.md) |
| 社区介绍与大事记 | [pages/intro.md](pages/intro.md) |
| 聚会日历、往期分享和奖项 | [pages/meetup.md](pages/meetup.md) |
| 如何参与、会员制度、会员名单 | [participate.md](pages/participate.md) · [membership.md](pages/membership.md) · [members.md](pages/members.md) |
| 工具、3D 打印机、开发板和零件 | [tools.md](pages/tools.md) · [printer.md](pages/printer.md) · [boards.md](pages/boards-and-parts/boards.md) |
| 项目与社区基础设施 | [pages/projects.md](pages/projects.md) |
| 历史照片与图注 | [pages/history.md](pages/history.md) · [assets/images/](assets/images/) |
| 社区文化文章 | [文章目录](pages/culture.md) · [文章正文](articles/) |
| 赞助 | [pages/sponsors.md](pages/sponsors.md) |

### 常见的几种补录

- **聚会**　按日期从新到旧排列，填写实际分享日期、题目和分享者。没有奖项时，保留最后一个空单元格。
- **项目**　链接到源码或制作记录，用一两句话说明做了什么、怎么做的。同一项目的不同版本可以放在一起。
- **历史照片**　按时间从早到晚排列。写清拍摄日期、地点和当时在做的事。拿不准的细节可以在 Issue 里说明。上传前确认照片可公开，正文使用压缩图，原图或相册可另附链接。

双语页面沿用中文在前、英文在后的排版。英文段落用 `<span lang="en">…</span>` 标记。社区文化文章保留原文、署名和出处。

## 本地预览

网站使用 [Jekyll](https://jekyllrb.com/) 和 [Architect](https://github.com/pages-themes/architect) 主题，页面样式由小汐等社区成员维护。以下命令在 Linux、Ruby 3.2.3 和 Bundler 2.4.20 下验证过。

准备好 Git、Ruby 和 Bundler。部分依赖需要 Ruby 开发头文件、Make 和 C/C++ 编译器。尚未安装 Bundler 时，运行 `gem install bundler -v 2.4.20`。

```sh
git clone https://github.com/szdiy/szdiy.github.io.git
cd szdiy.github.io
bundle install
bundle exec jekyll serve
```

打开 <http://localhost:4000/>。修改页面后刷新浏览器即可。改动 [`_config.yml`](_config.yml) 后，需要重启预览服务。如果端口已被占用，可以运行 `bundle exec jekyll serve --port 4013` 并访问对应端口。

## 维护与发布

- 页面顶部的 `title` 用于浏览器标签页，`permalink` 决定公开地址。修改标题时尽量保留旧链接。
- 导航和社区链接在 [`_config.yml`](_config.yml) 中。页面布局、公共组件和样式分别在 [`_layouts/`](_layouts/)、[`_includes/`](_includes/) 和 [`_sass/`](_sass/)。
- 本地构建直接声明所用的 Jekyll、主题和插件。升级依赖时，对照 [GitHub Pages 的构建版本](https://pages.github.com/versions/)，一起检查 [Gemfile](Gemfile) 和 [Gemfile.lock](Gemfile.lock) 的变化。

提交前，在仓库根目录运行以下检查，并在手机和桌面宽度下查看改动的页面，核对链接、图片和中英文排版。

```sh
bundle exec jekyll build
git diff --check
git status --short
```

只提交相关源文件和素材，忽略本地生成的 `_site/` 和 `.sass-cache/`。合并到 `master` 后，GitHub Pages 会自动构建并发布。可在 [Actions](https://github.com/szdiy/szdiy.github.io/actions) 查看部署进度，完成后到 [szdiy.org](https://szdiy.org/) 核对线上页面。
