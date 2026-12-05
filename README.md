# Enmingzz 的个人主页

英文静态学术主页。双击 `index.html` 即可预览，正文、字体和配图都保存在仓库内。

## 修改内容

- 在 `index.html` 修改姓名、简介、研究兴趣、动态和作品链接。浏览器标签页使用 `<title>` 中的姓名。
- 把个人照片放入 `assets/`，更新 `class="portrait"` 图片的路径、实际宽高及替代文字。
- 添加论文时，在 `publications` 区域复制一条 `<article>`，更新条目 ID、作者、发表信息和链接。需要简历时，将 PDF 放入 `assets/`，并在 `profile-links` 列表添加链接。
- `style.css` 控制字体、间距及手机布局。

## 发布到 GitHub Pages

源码保存在私有仓库 `Enmingzz/enmingzz.github.io`。个人账号通过私有仓库发布 GitHub Pages 需要支持该功能的套餐。在 **Settings → Pages → Build and deployment** 选择 **Deploy from a branch**，发布源选 **main** 和 **/(root)**。后续对 `main` 的提交会自动更新网页。[GitHub Pages 官方指南](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 资料与配图

- 昵称和头像来自该账号的公开资料。[GitHub 个人页](https://github.com/Enmingzz)
- SCOPD 的作者顺序、共同贡献及预印本日期见论文，方法图来自公开项目页。[论文](https://arxiv.org/abs/2609.34044) · [方法图](https://github.com/Enmingzz/scopd/blob/main/assets/figures/scopd-pipeline.png)
- 机器人项目的配图是不同重规划间隔下的成对模拟轨迹。[原始对照图](https://github.com/Enmingzz/vla/blob/main/results/p50/diagnostics/paired_rollout_frames.png)
- 4D Gaussian 项目的配图是仓库中 notebook 输出的 16 个特征通道。[原始 notebook](https://github.com/Enmingzz/4DGaussians/blob/master/weight_visualization.ipynb)
- Lato 字体附有 [SIL Open Font License](assets/Lato-OFL.txt)。
