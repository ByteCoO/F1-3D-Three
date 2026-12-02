# Alpine GP · 瑞士山区纸艺 F1 立体剧场

基于 Three.js 的 F1 赛车 3D 网站，采用纸艺（Paper Craft）视觉风格，包含程序化生成的赛道、河流、树木、花草、建筑、看台、赛车等场景。

## 预览

![Alpine GP 截图](alpine-gp-1796132137078.png)

![Alpine GP 截图](alpine-gp-1796132200879.png)

## 页面导航

| 页面 | 描述 |
|------|------|
| `index.html` | Alpine GP · 瑞士山区纸艺 F1 立体剧场（主页） |
| `app/f.html` | 飞机模拟城市（Three.js 程序化城市 + 飞机飞行） |
| `app/w.html` | 威尼斯 3D 城市（Three.js 运河与建筑场景） |
| `app/v1.html` | 旧版本预览 |
| `Vs/index_V1.html` | F1 旧版本 |

## 特点

- **纸艺视觉风格**：立体剧本折纸风格，带纹理边框与弹出动画
- **程序化场景生成**：赛道、河流、树木、花草、岩石、建筑均基于 Three.js 内置几何体程序化生成
- **F1 赛车竞速**：3 辆赛车（英雄车 + 对手车），支持漂移、DRS、弯道切线走线、避让
- **程序化动画**：树木/花朵延迟生长、鸟群振翅、鱼跃、牧民骑马巡逻、羊群、裁判挥旗、看台欢呼波浪
- **纸艺粒子效果**：重刹胎烟、火花、烟囱烟团、喷雾
- **昼夜循环与光效**：黄昏光效、泛光、雾、胶片颗粒、倾斜位移后期处理
- **实时控制面板**：20+ 项实时调节（速度、天气、车辆数、树木数、花朵数、风格等）

## 运行

直接打开 `index.html` 即可，无需构建工具或服务器：

```bash
# 本地预览
open index.html
```

或使用任意静态服务器：

```bash
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 技术栈

- [Three.js](https://threejs.org/) (r128)
- 原生 JavaScript (ES 模块，无构建步骤)
- 纸艺着色器与后期处理（Bloom、倾斜位移、胶片颗粒）

## 文件结构

```
3D-Website/
├── index.html          # 主页面（F1 纸艺立体剧场）
├── app/
│   ├── f.html          # 飞机模拟城市
│   ├── w.html          # 威尼斯 3D 城市
│   └── v1.html         # 旧版本预览
├── Vs/
│   └── index_V1.html   # F1 旧版本
├── alpine-gp-1796132137078.png   # 截图 1
├── alpine-gp-1796132200879.png   # 截图 2
└── README.md
```
联系Email：fanspan6@gmail.com

## 授权

MIT License
