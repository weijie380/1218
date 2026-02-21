# 五子棋游戏

经典五子棋对弈，支持双人对战与人机对战。

## 本地运行

用浏览器直接打开 `index.html`，或使用本地服务器：

```bash
npx serve .
```

## GitHub 部署（一键复制）

在 PowerShell 中进入本目录后，按顺序执行。**把下面两处改成你的信息**：
- `你的用户名` → 你的 GitHub 用户名
- `gobang-game` → 你的仓库名（若不同）

```powershell
cd "d:\408\五子棋\gobang-game"

git init
git add .
git commit -m "初始提交：五子棋游戏"
git branch -M main
git remote add origin https://github.com/weijie380/1218.git
git push -u origin main
```

推送成功后，到仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 **main**、文件夹选 **/ (root)**，保存。

访问地址：**https://你的用户名.github.io/gobang-game/**

---

## 之后更新代码

```powershell
git add .
git commit -m "更新游戏"
git push
```

## 在线游玩

部署到 GitHub Pages 后，访问上述地址即可。
