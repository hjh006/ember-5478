**#5478 · [从此处核对 V2 的清单、权属、逐镜预览与复验数据](evidence-v2/README.md)**　[直接看时间线](https://github.com/hjh006/ember-5478/releases/download/v2.0.0/Ember-5478-V2-Timeline.jpg)。请以 V2 发行附件为准，旧版文件保留供回溯。

# Ember V2 · 最新修订交付（#5478）

**请以 [V2 正式 Release](https://github.com/hjh006/ember-5478/releases/tag/v2.0.0) 为主。** 该版包含全部 15 个 ZIP 分卷、完整可编辑 Blender 工程、336 帧序列与有声/静音成片。[新版交付说明](V2-DELIVERY.md)；[V1 固定历史版本](https://github.com/hjh006/ember-5478/tree/9a0992cd22d05c85e3644e73b7b738eff60d086e)。

---

# 手冲咖啡壶 · Ember

先看 `07_output/Sound.mp4` 或无音轨的 `07_output/Silent.mp4`。两版复用同一条 H.264 视频流，时长 14.000 秒，1280 × 720，24 fps。音效是原创非音乐设计，不表示实物声音。

三段使用独立可编辑场景，按全片时间码顺序拼接。

| Scene | 全片帧号 | 秒数 | 重渲核对点 | 画面 |
| --- | --- | --- | --- | --- |
| S01 | 1–96 | 4 | 1、48、96 | 壶腹暖色轮廓 |
| S02 | 97–216 | 5 | 97、156、216 | 壶嘴和壶盖的金属细节 |
| S03 | 217–336 | 5 | 217、276、336 | 把手连接与壶盖至整壶定场 |

## 编辑、重渲与校验

1. Blender 4.3.2 打开 `01_project/Ember.blend`，在场景下拉菜单中选择 S01、S02 或 S03。三个场景各有完整产品、独立相机、材质与扫光动画。每段保留绝对帧号。进入渲染预览，编辑相机曲线或材质中标注 Sweep 的光卡数值曲线。光影采用程序化反射空间模拟，非实物测量。无物理模拟缓存，无外链图片。
2. 在根目录试渲中段一帧，可运行 `blender -b 01_project/Ember.blend -S S02 -o //../proof/S02_#### -f 156`。如需整段重渲，在独立副本里分别用 `-S S01 -a`、`-S S02 -a` 和 `-S S03 -a`，将覆盖副本各自目录下的文件。输出为 16 位每通道的 RGB PNG。色彩 AgX，Medium High Contrast。
3. `05_edit/Assembly.blend` 通过相对路径引用三个序列和 WAV。保持路径结构。声音可直接使用，也可在单独目录运行 `python3 sonic.py 5478` 从脚本重新生成，需要 NumPy。编码使用 FFmpeg，在清空输出的副本根目录运行 `sh 05_edit/encode.sh`。请勿覆盖原始文件。
4. `08_preview/S01` 至 `S03` 含每段静音低码率小样、首中尾联系图和同帧对照。完整片另有 `08_preview/Preview.mp4`。Checks.json 记录整片解码、音轨和 336 帧序列比较，Shots.json 记录分段验证，Reopen.json 对照新进程重渲与原帧的 RGB48 像素哈希。同一云端机器的复验不代表另一台设备或另一个 Blender 版本已测试。
5. 从根目录运行 `sha256sum -c SHA256SUMS` 检查包完整性。DELIVERY.md 将文件与委托编号及现有用途对应。没有代签合同、代签权利转让或另授训练许可。
