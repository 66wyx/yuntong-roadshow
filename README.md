# 云瞳 · 低空安防系统互动路演

GitHub Pages 分享入口：<https://66wyx.github.io/yuntong-roadshow/>

九章中文 / 英文互动概念演示。任何拿到链接的人都可浏览，无需登录。
产品与校园模型保留原始颜色；推荐使用电脑浏览器观看完整 3D 交互。

## 操作

- 点击项目卡进入路演，使用方向键、空格或页面按钮手动翻页。
- 04 页可进入校园三维示意，查看模拟目标和 RID 信息。
- 06 页按 Enter 进入产品互动，E 展开，C 全部收起；鼠标拖动 / 滚轮旋转缩放。
- Q 进入 / 退出问答，Esc 返回；F 请求浏览器全屏。
- 图片可打开大图，资料面板保留完整引用和概念说明。
- 06 页“产品揭晓”增加柔光棚拍双机、云台与手持终端图库。图注可进入原图与工程下载页。

## 渲染图与 Blender 工程

浏览与下载：<https://66wyx.github.io/yuntong-roadshow/renders.html>。

GitHub 原始资源：<https://github.com/66wyx/yuntong-roadshow/releases/tag/studio-renders-2026-12-09>。

本次公开两套最终场景：云台与手持终端（终端斜靠底座右前棱角），以及五寸、七寸高速机柔光棚拍（五寸机头朝左、插口朝下，七寸采用高螺距双叶桨）。网页使用轻量 WebP 展示，Release 提供原始 3840 × 2160 PNG、题字版双机图和两份可编辑 `.blend`。Blender 工程使用 5.2.1，贴图已内嵌。

资源按项目负责人本次授权上传。Release 附 `asset-manifest.json` 与 `SHA256SUMS.txt`，可核对文件大小和 SHA-256。

## 这是什么版本

这是产品负责人授权公开的**概念演示**，不是正式事实发布。
融资、团队配置、性能目标和试点计划中的展示示例不代表已批准预算、
实测性能、实际订单或对外承诺。校园坐标、轨迹、感知范围与 RID 数据
均为明确标注的未标定示意；演示不连接真实云台控制或接收设备。

原项目的事实状态仍是 60 个 placeholder 与 23 个 provisional；
AI 素材正式审批、实机校准和正式 release 门槛均未被本次部署取消。
媒体和模型沿用原有署名及授权说明，未新增开源许可证。

## 仓库边界

这里只存放已审核的公开网页包、路径适配脚本、自动检查和部署配置。
网页代码包不包含原工程仓库历史、STEP、Blender / 校园原始工程、私有访谈、密钥、
后端、node_modules 或 source map。公开的 GLB 和其他浏览器资源可以被
访问者保存；noindex 与 robots.txt 不是访问控制。

经项目负责人授权的两份 Blender 棚拍工程通过上述 Release 独立下载，不进入 Pages 网页发布包。

```text
site/                    # 实际发布到 Pages 的静态网站
scripts/                 # 导入与仓库子路径适配
test/                    # 不依赖第三方包的发布检查
.github/workflows/       # main 推送后检查并发布
```

## 验证与更新

本仓库的验证使用 Node 24.19.0，无需安装第三方依赖：

```sh
npm test
```

更改内容应在原 CAD Studio / Presenter 主仓库完成并通过相应验证，
然后将重新审核的公开构建包导入本仓库：

```sh
npm run prepare:site -- --source=/path/to/audited-public-dist --base=/yuntong-roadshow/
npm test
```

导入脚本生成 `site/` 和 `package-integrity.json`，保留媒体 / 模型原始
SHA-256，仅适配 HTML / JS / JSON / CSS 中必要的站点根 URL。
`site/` 是已构建的交付物，保留编译器内嵌着色器的原始空白与换行；
不通过格式化改变已审核资源。源码与文档仍使用 LF，运行时以完整性测试校验。
适配后的站点根路径为
`/yuntong-roadshow/`；不要直接覆盖成使用 `/projects/...` 的根域构建，
否则 GitHub Pages 项目站点下的图片和模型会 404。

推送 `main` 后，Actions 先验证公开包，再部署 `site/`；仅上传成功、
或工作流正在运行，都不代表网页已发布。请确认部署成功和匿名访问正常。

初始产品源版本：`d075586b0440ce3f21430ff6202e9a1259a7bde4`。
初始公开概念包版本：`a56cf412c2fec606f229a17538e6c779e3323c03`。
发布日期：2026-10-27（Asia/Shanghai）。
