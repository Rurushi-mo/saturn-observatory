# 第三方来源与许可

## NASA VTAD 模型

冥王星、卡戎、新视野号分别来源：
- https://science.nasa.gov/resource/pluto-3d-model/
- https://science.nasa.gov/resource/charon-3d-model/
- https://science.nasa.gov/resource/new-horizons-3d-model/

署名 NASA Visualization Technology Applications and Development (VTAD)。纹理压缩、模型统一尺度；不表示 NASA 认可本项目。NASA 素材使用条件：https://www.nasa.gov/nasa-brand-center/images-and-media/ 。下载链接、原文件与加工文件 SHA-256 见 assets/sources.json。

## 天文数据与观测参考

- JPL Horizons：https://ssd.jpl.nasa.gov/horizons/，2015-07-14 11:49 UTC，明确设置 TIME_TYPE=UT。ICRF equatorial，Pluto system barycenter，KM-S。
- NASA/NSSDCA 参数：https://nssdc.gsfc.nasa.gov/planetary/factsheet/plutofact.html 。双星圆轨道参数使用公开表值，未按 Horizons 微小差异进行精密轨道重建。
- 大气：https://science.nasa.gov/photojournal/plutos-haze-in-bands-of-blue/ 。NASA/JHUAPL/SwRI。
- 山地：https://science.nasa.gov/resource/plutos-majestic-mountains-frozen-plains-and-foggy-hazes/ 。NASA/JHUAPL/SwRI。程序重建，不是影像或数字高程模型复制。
- 新视野号天线尺寸：https://www.nasa.gov/image-article/new-horizons-approaches-pluto/ 。模型以 2.1 m 天线直径校准。

## 软件

Three.js 0.180.0 — Copyright © 2010–2025 three.js authors，MIT。
esbuild 0.25.10 — Copyright © 2020 Evan Wallace，MIT，仅用于构建。
导航与着色器兼容代码改编自本用户 Saturn Observatory 项目，Copyright © 2026 Saturn Observatory contributors，MIT。

原创代码的 MIT 许可不替代素材与软件各自条件。完整软件许可保留在 licenses/。
