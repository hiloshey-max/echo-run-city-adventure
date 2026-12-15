# 追影 1024 · 城市冒险

「追影 1024」是面向 Rokid AI 眼镜的城市跑步游戏。眼镜负责跑步时的关卡和差距提示，手机负责定位、路线和复盘。当前可在浏览器挑战历史影子、点亮四座城门和预览眼镜显示。

## GitHub Pages

GitHub Pages 从 main 分支根目录发布静态文件。

页面由单个 index.html 构成，配图嵌入 HTML。演示视频与报名海报放在 assets/。

## 当前状态

- 页面包含模拟对战、GPX 文件回放、成绩预测、关卡、经验和装备。
- 演示视频采用合成跑步轨迹。
- GPS 实跑需要浏览器定位授权和安全上下文。
- 网页内的眼镜界面是预览。Rokid 真机适配尚未验证。
- GPS 页面按前台使用设计。没有后台定位保证。

## 媒体

- [海报](assets/poster.jpg)
- [演示视频](assets/city-demo.mp4)
- 海报中的设备为 Rokid Glasses 有屏款，产品图来自 [Rokid 官方商城](https://store.rokid.com/products/rokid-glasses)。

## 隐私

页面不会向服务端发送跑步轨迹。GPX 回放在浏览器本地读取，进度信息保存在浏览器本地存储。
