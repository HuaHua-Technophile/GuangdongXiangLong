<a name="广东香龙香料网站前端--早期项目"></a>

# 香龙香料早期前端

[![广东香龙香料早期站点横幅，右侧是食用香精栏目与顶部导航](docs/showcase/banner.jpg)](https://huahua-technophile.github.io/GuangdongXiangLong/project-intro/)

**广东香龙香料早期网站使用纵向分屏。** 首页从集团简介开始。进入具体栏目后，沿页面向下就能读完该主题的图文。

[🌐 早期站点](https://huahua-technophile.github.io/GuangdongXiangLong/) · [🖼️ 栏目截图](#页面预览)

[🛠️ 本地开发](#本地开发) · [项目案例](https://huahua-technophile.github.io/GuangdongXiangLong/project-intro/) · [新版源码](https://github.com/HuaHua-Technophile/GuangDongXiangLong2)

## 页面预览

### 食用香精

[![实际发布的食用香精页面，上方是栏目导航，右侧是产品介绍文字](docs/showcase/food-flavoring.jpg)](https://huahua-technophile.github.io/GuangdongXiangLong/Food_Flavoring/)

到产品栏目看分屏中图片与文字如何一起出现。

### 研发体系

[![实际发布的研发体系页面，展示栏目首屏与导航](docs/showcase/rd-system.jpg)](https://huahua-technophile.github.io/GuangdongXiangLong/RD_System/)

研发栏目沿用同一种分屏方式，并有现场图片轮播。两张截图都来自已发布页面，可以点图进入对应栏目。

## 按一次真实的浏览顺序看

1. 从[首页](https://huahua-technophile.github.io/GuangdongXiangLong/)打开导航，确认集团简介、研发体系和产品入口都能到达。
2. 进入[食用香精](https://huahua-technophile.github.io/GuangdongXiangLong/Food_Flavoring/)，向下经过两屏，再点导航回到首页。留意分屏时图文和进度提示是否一致。
3. 打开[研发体系](https://huahua-technophile.github.io/GuangdongXiangLong/RD_System/)。找到现场图集，切换一次图片，再用浏览器重新打开这个栏目的地址。

🧪 **改版时先用一个栏目作样本。** 在本地仅改一处栏目文字或图片，完成上面三个动作。若只在发布后打不开栏目，先检查仓库子路径和 Pages 是否生成了该入口。

## 从哪里读源码

| 想改的地方 | 从这里开始 |
| --- | --- |
| 导航、页面路径和栏目顺序 | [路由定义](src/router/router.ts) |
| 首页的纵向分屏和背景切换 | [首页组件](src/view/Home1.vue) |
| 每屏布局、进度提示和键盘按键 | [纵向视差组件](src/components/VerticalParallaxSwiper.vue) |
| 研发现场图集 | [实拍轮播组件](src/components/LiveShotSwiper.vue) |
| 公共样式和原图 | [样式](src/style/) · [站点图片](public/images/) |

路由包含集团简介首页，以及企业文化、研发体系、品质管理、绿色产园、产权专利、食用香精、烟用香精和营销网络八个栏目。站点原图与独立案例页分别位于 `public/images/` 和 `public/project-intro/`。

## 本地开发

准备 Git、pnpm 9 和支持 Vite 7 的 Node.js。可用 Node.js 20.19 或更高的 20.x 版本，也可用 22.12 或更高版本。

~~~sh
git clone https://github.com/HuaHua-Technophile/GuangdongXiangLong.git
cd GuangdongXiangLong
pnpm install --no-frozen-lockfile
pnpm dev
~~~

打开 Vite 输出的地址。提交之前运行 `pnpm build`，会先进行 Vue 类型检查，再生成静态文件。现有 [Pages 工作流](.github/workflows/deploy-pages.yml) 直接执行 Vite 构建，并为仓库子路径与八个栏目生成直达入口。

> 两个广东香龙香料前端分别创建于 2024 年 5 月和 7 月，各自部署。本仓库记录较早的纵向分屏版本。
