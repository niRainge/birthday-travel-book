# 生日旅行手册

这是一个不依赖框架或外部服务的手机优先静态网页。照片都放在 `assets/`，互动逻辑写在 `index.html` 里。

## 本地预览

在此目录运行：

```bash
python3 -m http.server 8765
```

然后打开 `http://localhost:8765`。手机预览时，电脑和手机需处于同一 Wi-Fi，并把 `localhost` 换成电脑的局域网 IP。

## 发布状态与隐私

当前项目已上传到公开仓库，照片也随之公开。启用 GitHub Pages 后，网站预期地址为 `https://nirainge.github.io/birthday-travel-book/`。如果不希望照片公开，请先把仓库改为私有或移除照片，再启用网站。

项目包含 15 张已上传照片。最初提到的 Evan 家泳池合照没有进入本地素材目录，因此页面用“借来的泳池体验 → 未来自己的带泳池大平层”愿望卡代替。
