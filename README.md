# Starry Christmas Tree · 星光圣诞树

单文件 WebGL2 粒子圣诞树，带环绕光带、星尘与雪夜背景。拖动旋转，滚轮或双指缩放，右上角面板可调树叶颜色、粒子数量与辉光、光线颜色与速度。

## 照片挂饰（可交互）

- 左下角「添加照片」：一次可多选，最多 12 张；照片在本机压缩（长边 1100px、JPEG）后，作为挂饰挂在圣诞树的枝条间，位置与大小按树的锥体几何计算，转视角时会跟着树一起转
- 照片从枝头垂下一根细吊线，转到树后方会淡出，不会被画在树前面
- 点击任意一张照片会放大到屏幕中央，再点一下画面收起
- 「清空照片」移除全部照片
- 照片只存在本机浏览器里（localStorage），不会上传到任何服务器；刷新后仍在，换设备或清理浏览器缓存后需重新添加
- 手机上会自动收起右侧调节面板，点右上角「调节效果」可再展开

## Live demo

Deployed with GitHub Pages from the repository root, entry point `index.html`.

- `index.html` — the page served at the site root
- `christmas-tree-v17.61.html` — original build, kept under its version filename
- `.nojekyll` — disables Jekyll so raw HTML is served as-is

## Local preview

Open `index.html` directly in a WebGL2-capable browser (Chrome / Edge / Firefox / Safari 15+).
No build step, no external dependencies — everything is inlined.
