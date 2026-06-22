# 贵州解忧信息科技有限公司 - 官方网站

## 部署到 GitHub Pages

### 第一步：在 GitHub 创建仓库

1. 登录你的 GitHub 账号
2. 点击右上角 "+" → "New repository"
3. 仓库名建议设为：`guizhoujieyou` 或 `jieyou-tech`
4. 选择 Public（公开）
5. **不要**勾选 "Add a README file"
6. 点击 "Create repository"

### 第二步：推送代码

在终端中执行以下命令（将 `YOUR_USERNAME` 替换为你的 GitHub 用户名，`REPO_NAME` 替换为仓库名）：

```bash
git remote add origin https://github.com/YOUR_USERNAME/REPO_NAME.git
git push -u origin main
```

### 第三步：启用 GitHub Pages

1. 进入仓库 → Settings → Pages
2. Source 选择 "Deploy from a branch"
3. Branch 选择 `main`，文件夹选择 `/ (root)`
4. 点击 Save
5. 等待 1-2 分钟，页面会显示你的网站地址：`https://YOUR_USERNAME.github.io/REPO_NAME/`

### 后续更新

修改 `index.html` 后：
```bash
git add index.html
git commit -m "更新网站内容"
git push
```

GitHub Pages 会在推送后自动重新部署。
