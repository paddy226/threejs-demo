# threejs-demo

使用 [three.js](https://threejs.org/) 打造的線上測試展示頁，展示 WebGL 3D 渲染、互動相機與基本動畫。

## 直接線上執行

已啟用 GitHub Pages，可在瀏覽器直接開啟：

**https://paddy226.github.io/threejs-demo/**

> 在 GitHub 上點開 `index.html` 只會顯示原始碼，請使用上方 Pages 網址來看到實際效果。

## 功能

- 藍色立方體（旋轉）
- 金屬金色球體（上下浮動並旋轉）
- 綠色 Torus Knot（緩慢旋轉）
- 深色背景、網格地面、陰影與燈光效果
- 滑鼠控制：左鍵拖曳旋轉、滾輪縮放、右鍵平移

## 技術

- 純 HTML + CSS + JavaScript（ES Modules）
- [three.js](https://github.com/mrdoob/three.js) `0.160.0`（透過 unpkg CDN 載入）
- [OrbitControls](https://github.com/mrdoob/three.js/tree/dev/examples/jsm/controls) 相機控制
- 不需要建置工具或 npm 安裝

## 本地開啟

直接用瀏覽器開啟 `index.html` 即可（需要網路連線載入 CDN 的 three.js）。

若要離線使用，可將 `three.module.js` 與 `examples/jsm/` 下的控制器檔案下載到專案目錄，並將 `index.html` 的 importmap 改為相對路徑。

## 部署流程

1. 推送變更至 `main` 分支
2. GitHub Pages 自動重新建置（約 1 分鐘）
3. 在 https://paddy226.github.io/threejs-demo/ 檢視效果
