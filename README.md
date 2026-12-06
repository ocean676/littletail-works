# little tail · Works Showcase

个人作品集合站。纯静态，适合直接部署到 **GitHub Pages**，一个地址进所有作品、不跳转。

## 目录结构

```
showcase/
├── index.html          # 作品门户首页（卡片式目录）
├── harness-3d/         # 作品 01：可调双扣胸背带 3D（自包含）
│   ├── index.html          #   three.js 交互模型
│   ├── embed-demo.html     #   model-viewer 内嵌示例
│   ├── models/harness-01.glb
│   └── vendor/             #   three.js 运行时，已本地化
└── README.md
```

每个作品一个子文件夹，**内部只用相对路径**，所以整目录搬到任何位置都不会断链。

## 怎么添加新作品

1. 把成品文件夹整个放进 `showcase/` 下，例如 `showcase/my-new-work/`。
2. 打开 `index.html`，在对应区块复制一张 `<article class="card">…</article>`。
3. 改标题、简介，把链接改成 `href="my-new-work/index.html"`（单文件报告就直接指向那个 `.html`）。
4. 删掉那张虚线的「＋ 待添加」占位卡片。

> 检查断链：作品页里的图片、脚本、模型引用应写成相对路径（`./` 或 `assets/…`），不要写 `file://` 或某台机器的绝对路径。

## 部署到 GitHub Pages（免费，三步）

假设仓库名叫 `showcase`：

```bash
cd showcase
git init
git add .
git commit -m "init works showcase"
git branch -M main
git remote add origin https://github.com/<你的用户名>/showcase.git
git push -u origin main
```

然后到 GitHub 仓库页面：**Settings → Pages → Build and deployment**
- Source 选 `Deploy from a branch`
- Branch 选 `main` / `/ (root)` → Save

几分钟后站点上线：`https://<你的用户名>.github.io/showcase/`

### 想绑自己的域名（如 works.littletail.com）
1. 在 Pages 设置里填 Custom domain，GitHub 会生成一条 DNS 记录要求。
2. 在你的 DNS 加 `CNAME` 指向 `<你的用户名>.github.io`。
3. 勾选 *Enforce HTTPS*。

## 已知注意点

- `harness-3d/embed-demo.html` 里的 `model-viewer` 目前走 `unpkg.com` CDN。国内访问偏慢，建议把 `model-viewer.min.js`（约 300KB）下载进 `showcase/`，改成相对引用。
- `harness-3d/index.html` 用的是 ES module + importmap，GitHub Pages 正常支持；本地预览要用静态服务器（`python -m http.server`），直接双击 `file://` 会因模块安全策略失败。
- `.glb` 在 Pages 上一般能正常加载；若用 CDN 有 MIME 校验，把 `.glb` 配成 `model/gltf-binary`。
