# 我的个人介绍

产品经理赵志的个人介绍网站（单文件静态站点，无框架、无外部依赖）。

- 在线访问：<https://9ackzz.github.io/personal-intro/>（GitHub Pages）
- 纯静态页面：`index.html` 内联了样式、脚本、简历 PDF 与 12 张项目截图，单文件即可运行；仅首屏头像与微信分享缩略图引用外部文件 `assets/avatar-share.jpg`（600×600，与页面头像同一裁剪）

## 页面结构

| 锚点 | 模块 | 内容 |
| --- | --- | --- |
| `#home` | 首页 | 姓名、定位、核心数据与名片卡 |
| `#strengths` | 个人优势 | 四张能力卡片 |
| `#experience` | 工作经历 | 健康云 / 致维 / 芥末堆 |
| `#projects` | 项目经历 | 处方流转 / 健康商城 / 供应链金融 / 母婴商城 |
| `#education` | 教育与证书 | 学历、PMP、荣誉奖项 |
| `#contact` | 联系我 | 期望岗位、期望城市（可接受城市）、电话 / 微信、邮箱、简历下载 |

## 交互与适配

- 顶部固定导航 + 锚点平滑跳转，滚动时胶囊高亮当前模块；手机端收成「菜单」文字按钮
- 项目经历：PC 端左侧标签切换，手机端四张卡片顺序平铺
- 项目实景弹层：Project 01 / 02 卡片底部「项目实景」按钮打开全屏案例弹层 —— PC 左侧手机预览（滚轮/触控上下浏览整页，不显示滚动条、无占位空白；点击放大）+ 右侧页面目录与说明，手机端顶部胶囊切换、左右滑动切页，底部固定「上一页 / 关闭弹窗 / 下一页」三个按钮（「关闭弹窗」仅关闭弹层、不改变当前浏览位置）；截图内手机号等敏感信息已打码。处方流转第 6 项、健康商城第 8 项「后台模块与能力」为纯文字总览视图（PC 深色卡片 / 手机浅色卡片，无需截图），分别按 XMind 梳理运营后台与多角色端的模块能力及对应前端入口
- 首屏姓名、数字计数、滚动渐入、卡片聚光等动效；系统开启「减少动态效果」时自动关闭
- 桌面端与手机端分别适配（断点 980px / 720px / 560px）

## 微信 / 社交分享卡片

- `<title>` 与 `<meta name="description">` 即分享卡片的主标题与描述（当前：`赵志 · 产品经理｜8 年交易与履约 · 作品集` / `交易、履约、订单中台——8 年产品作品集`）
- `og:title` / `og:description` / `og:image` / `twitter:*` / `link rel="image_src"` 同步配置；`og:image` 指向 `assets/avatar-share.jpg` 的绝对地址（当前为 GitHub Pages 地址，绑定 `9ackzz.cn` 后统一替换为 `https://9ackzz.cn/...`）
- 微信未接入 JS-SDK 时抓取页面标题、description 与首张 ≥300×300 的图片，因此首屏头像 `<img>` 直接引用 `assets/avatar-share.jpg`（600×600），保证缩略图命中头像
- 部署到 EdgeOne 时需把 `assets/avatar-share.jpg`、`assets/zhaozhi-resume.pdf` 一并放进 `edgeone-dist/assets/`

## 本地预览

直接用浏览器打开 `index.html` 即可；或起一个静态服务：

```bash
python -m http.server 8080
```

## 修改提示

- 所有内容都在 `index.html` 中，改文字时注意保留锚点 `id` 和相关 `data-*` 属性
- `assets/` 里是头像、原简历 PDF、PMP 证书（编号已打码）的备份；`assets/projects/` 是 12 张项目截图的压缩备份（JPEG，手机号已打码），页面本身已内联，不依赖这些文件
- 项目实景的截图数据在 `index.html` 的 `window.__WORK_SHOTS__` 中，新增/替换截图时同步更新该对象即可；`backend: true` 的条目（处方流转第 6 项、健康商城第 8 项「后台模块与能力」）不显示图片，改为展示 `#workModal` 下对应 `data-proj`（`rx` / `mall`）的 `.wk-backend` 文字卡片总览
