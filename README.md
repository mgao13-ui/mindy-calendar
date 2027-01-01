# 日历日记 mindy-calendar-diary

iPhone 日历样子 + 整页批注画布。手机 / iPad / 电脑打开同一个 GitHub Pages 网页。

- 日 / 周 / 月 / 年四视图，各自独立画布，元素百分比坐标跨屏不跑位
- 日视图 24 小时压缩一页，空小时折叠；左 timeline 右 reflect，整页可拖放
- 批注 / 便利贴 / 贴纸 / 竖字 / 文字 / 链接 / 文档，手写字体，可拖、缩放、旋转、改色
- 链接自动识别：图片与 Google 相册链接显示图，YouTube 显示封面
- Google 日历同步：设置里粘贴秘密 iCal 地址
- 数据同步：设置里填 GitHub token，批注存本仓库 calendar/data/calendar-data.json（和读书 app 一样）
- AI 面板：朋友视角 prompt 自动带当天日程+批注，填 Gemini key 直接问

启用 Pages：仓库 Settings → Pages → Deploy from branch → main / (root)。

## 版本号

像读书 app 的 Vxxx：`index.html` 里 `APP_VER` 是唯一版本号，顶栏徽章和设置 → 版本都显示它。**每次推送更新前把 APP_VER 加 1**，她看 V 号就知道有没有升到最新；设置里还会对比 GitHub 上的最新 V 号，没升会提示点「刷新版本」。
- V15 固定框：日程上下左右四框选一框写、标题高光/圈等 mark、右边文档框（格式/高光/链接/双链反向链接/文件/手写片段/文末字数），空框平时隐形
- V16 右边文档/普通文档链接预览（YouTube封面/Apple Music黑胶/Google相册图/Maps小卡，正文只存原链接）；编辑模式日程四周隐形框直接点开写（不用先选日程、无占位字）；点标题只改标题/mark
- V17 批注/固定框/右边文档字号 = 日程标题字号的百分比（默认 100%，滑杆 50%–300%），每台设备按自己的日程字号算，跨设备同比例；旧 px 字号按旧默认 19 换算
