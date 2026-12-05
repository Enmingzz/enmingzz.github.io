# Enmingzz 的个人主页

英文静态学术主页。双击 `index.html` 即可在本地预览。[访问公开主页](https://enmingzz.shinybrioche4.chatgpt.site/)

## 修改内容

- 在 `index.html` 修改姓名、简介、研究兴趣、动态和作品链接。浏览器标签页使用 `<title>` 中的姓名。
- 把个人照片放入 `assets/`，更新 `class="portrait"` 图片的路径、实际宽高及替代文字。
- 添加论文时，在 `publications` 区域复制一条 `<article>`，更新条目 ID、作者、发表信息和链接。需要简历时，将 PDF 放入 `assets/`，并在 `profile-links` 列表添加链接。
- `style.css` 控制字体、间距及手机布局。

## 发布和更新

GitHub 私有仓库 `Enmingzz/enmingzz.github.io` 保存源码，公开网页由 ChatGPT Sites 托管。

更新时，将修改提交到 GitHub 的 `main` 分支，再向现有的 Sites 项目 `appgprj_6b145e4ea6888191a04dab4b50b19307` 发布一个新版本。该站点的静态发布目录为 `dist/`，包含 `index.html`、`style.css` 和 `assets/`。两步完成后，原网址即可看到更新。

## 资料与配图

- 昵称和头像来自该账号的公开资料。[GitHub 个人页](https://github.com/Enmingzz)
- Memryoshka 的作者、共同贡献和发布日期见预印本。配图采用 Ahmadreza Jeddi、Enming Zhang 等人论文中的图 1(a)。[论文](https://arxiv.org/abs/2611.35456) · [原图](https://arxiv.org/html/2611.35456v1/Figure1a_teaser_v29.png) · [CC BY 4.0 许可](https://creativecommons.org/licenses/by/4.0/)
- SCOPD 的作者顺序、共同贡献及预印本日期见论文，方法图来自公开项目页。[论文](https://arxiv.org/abs/2609.34044) · [方法图](https://github.com/Enmingzz/scopd/blob/main/assets/figures/scopd-pipeline.png)
- 机器人项目的配图是不同重规划间隔下的成对模拟轨迹。[原始对照图](https://github.com/Enmingzz/vla/blob/main/results/p50/diagnostics/paired_rollout_frames.png)
- 4D Gaussian 项目的配图是仓库中 notebook 输出的 16 个特征通道。[原始 notebook](https://github.com/Enmingzz/4DGaussians/blob/master/weight_visualization.ipynb)
- Lato 字体附有 [SIL Open Font License](assets/Lato-OFL.txt)。
