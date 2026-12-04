# WINTEAM 短链接入口

这是 GitHub 用户主页仓库，只负责一件事：打开短链接后，立即跳转到完整作品集。

- 短链接：https://ryanhx20000-hub.github.io/
- 作品集：https://ryanhx20000-hub.github.io/wintem-site/
- 游戏、音乐、工具箱全部在作品集仓库中，本仓库不复制资源。

## 工作原理

`index.html` 使用 `meta refresh` + `location.replace()` 跳转到 `./wintem-site/?p=portal`。这样短链接直接打开作品领域页，不会停在封面；后续更新只需要维护 `wintem-site` 仓库。

## 本地预览

在本目录启动任意静态服务器，例如：

```powershell
python -m http.server 8080
```

然后访问 `http://127.0.0.1:8080/`。注意：直接双击 `index.html` 也能跳转，但本地相对路径需要与 `wintem-site` 同级才能命中。

## 部署

仓库名必须是 `ryanhx20000-hub.github.io`，`main` 分支根目录开启 GitHub Pages。推送后访问短链接即可。
