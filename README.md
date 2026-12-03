# 广东香龙香料网站前端 · 早期项目

![广东香龙香料早期站点，食用香精页面与站点导航](docs/showcase/banner.jpg)

这个仓库保存广东香龙香料网站较早一版的前端。首页用纵向滑动串起集团简介和内容入口。从导航进入研发体系、品质管理、园区或产品栏目，可以直接查看该主题的图文。

[查看前端案例](https://huahua-technophile.github.io/GuangdongXiangLong/project-intro/) · [打开该版站点](https://huahua-technophile.github.io/GuangdongXiangLong/) · [查看另一版前端源码](https://github.com/HuaHua-Technophile/GuangDongXiangLong2)

## 页面预览

<p>
  <a href="https://huahua-technophile.github.io/GuangdongXiangLong/Food_Flavoring/"><img src="docs/showcase/food-flavoring.jpg" alt="食用香精栏目首屏与导航" width="360"></a>
  <a href="https://huahua-technophile.github.io/GuangdongXiangLong/RD_System/"><img src="docs/showcase/rd-system.jpg" alt="研发体系栏目首屏与导航" width="360"></a>
</p>

两张截图均来自该项目发布在 GitHub Pages 的实际页面。点击截图可进入对应栏目。

## 从哪里读源码

- [路由](src/router/router.ts)列出首页和八个栏目。集团简介是首页，企业文化、研发体系、品质管理、绿色产园、产权专利、食用香精、烟用香精和营销网络各自有独立路径。
- [首页](src/view/Home1.vue)使用纵向视差容器，内部还有单独切换背景的内容屏。
- [纵向视差组件](src/components/VerticalParallaxSwiper.vue)封装 Swiper，处理分屏、进度条和键盘输入。研发栏目也复用这套容器，并用[实拍轮播组件](src/components/LiveShotSwiper.vue)展示图集。
- [静态资源](public/images/)和[样式](src/style/)存放站点原有图片与全局样式。独立案例页放在 `public/project-intro/`。

## 按一次真实的浏览顺序看

1. 从[首页](https://huahua-technophile.github.io/GuangdongXiangLong/)打开导航，看看企业介绍、生产体系和产品入口怎样共用同一套栏目结构。
2. 打开[食品香精](https://huahua-technophile.github.io/GuangdongXiangLong/Food_Flavoring/)，沿页面向下浏览，留意每屏图片和文字如何切换。
3. 换到[研发体系](https://huahua-technophile.github.io/GuangdongXiangLong/RD_System/)复看。两栏复用页面切换机制，研发栏目额外使用现场图片轮播。

维护时可以先在本地选一个栏目，只改一处文字或一张图。重新打开栏目，核对本地资源加载和滚动切换，再点击导航回主页。提交后还要在 GitHub Pages 的仓库子路径下验证直接打开该栏目。

| 想改什么 | 先查哪一层 |
| --- | --- |
| 栏目名称、地址或能否直接打开 | [路由](src/router/router.ts)与 [Pages 发布流程](.github/workflows/deploy-pages.yml) |
| 图片、文字与滚动次序 | 从路由找到对应栏目，再检查[原图目录](public/images/)及栏目对轮播组件的传参 |
| 多个栏目共同的排版 | 先检查[公共样式](src/style/)和[滚动组件](src/components/VerticalParallaxSwiper.vue)，同时回归食品香精和研发体系 |

## 本地开发

准备支持 Vite 7 的 Node.js（20.19+ 的 20.x 版本，或 22.12+）和 pnpm 9。克隆仓库，在根目录运行：

```sh
git clone https://github.com/HuaHua-Technophile/GuangdongXiangLong.git
cd GuangdongXiangLong
pnpm install --no-frozen-lockfile
pnpm dev
```

打开 Vite 在终端给出的地址。项目的 `pnpm build` 会先运行 `vue-tsc`，再进行 Vite 构建。现有 [Pages 工作流](.github/workflows/deploy-pages.yml)直接执行 Vite 构建，为仓库子路径处理资源地址，并给八个栏目生成直接访问所需的入口。

这两个前端仓库分别创建于 2024 年 5 月和 7 月，各自部署。此处记录较早创建、使用纵向分屏的项目。
