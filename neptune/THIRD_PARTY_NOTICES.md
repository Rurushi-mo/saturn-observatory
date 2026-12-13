# 第三方素材、参数与许可

## 独立 NASA VTAD 模型

- Neptune：https://science.nasa.gov/resource/neptune-3d-model/
- Triton：https://science.nasa.gov/resource/triton-3d-model/
- Voyager：https://science.nasa.gov/resource/voyager-3d-model/

署名 NASA Visualization Technology Applications and Development (VTAD)。纹理经过压缩，模型居中和尺度经校准；海王星自然色选项为本项目近似色彩映射。使用条件：https://www.nasa.gov/nasa-brand-center/images-and-media/ 。原始与加工文件 SHA-256、下载 URL、日期见 `assets/sources.json`。NASA 素材使用不表示机构认可或背书。

## 数据与参考

- JPL Horizons：https://ssd.jpl.nasa.gov/horizons/ 。历元 1989-08-25 03:56:36 UTC，TIME_TYPE=UT，ICRF，海王星中心，千米与秒。卫星使用状态向量构建两体轨道，忽略摄动；表面与探测器姿态不作历史精确重建。
- 行星参数：https://nssdc.gsfc.nasa.gov/planetary/factsheet/neptunefact.html
- 卫星三轴和半径：https://nssdc.gsfc.nasa.gov/planetary/factsheet/neptuniansatfact.html
- 环半径与宽度：https://nssdc.gsfc.nasa.gov/planetary/factsheet/nepringfact.html 。Lassell 按约 53,200–57,200 km 的宽环带处理，Adams 按约 62,933 km 半径、15 km 宽处理。不同文献中的近似值存在小幅差异。环弧角位置和可见性为示意。
- 海卫一喷流：https://www.jpl.nasa.gov/images/pia14449-tritons-volcanic-plumes/ 。NASA/JPL。约 8 km 高暗色粒子云、约 150 km 顺风延伸的观测形态用于程序重建。
- 飞掠时刻：https://nssdc.gsfc.nasa.gov/planetary/voyager-periapse.html
- 颜色研究：https://www.ox.ac.uk/news/2024-01-05-new-images-reveal-what-neptune-and-uranus-really-look-0 。仅参考研究结论，默认色彩不构成观测光谱标定，未复制研究图像。
- 旅行者航天器：https://science.nasa.gov/mission/voyager/spacecraft/ 。高增益天线直径约 3.7 m。

## 代码

Three.js 0.180.0（含官方 FXAA shader）— MIT；esbuild 0.25.10 — MIT。完整许可证在 `licenses/`。通用导航、渲染和界面改编自本用户的 Saturn Observatory / Pluto Observatory，保留其 MIT 署名。

原创代码 MIT 不替代素材和第三方库各自的使用条件。
