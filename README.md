# HRTF Upsampling · SPARO M19

## [🎧 点击在线试听 · Listening Demo](https://jhcuii.github.io/HRTF-Upsampling/)

戴上立体声耳机，点击上方链接即可试听，无需下载。建议从低音量开始，关闭系统空间音效。

如需离线使用，可下载 [index.html](index.html)，用 Chrome 或 Edge 打开。

每段 15 秒。声源从正前方出发，依次经过左侧、后方和右侧。空格控制播放和暂停，数字键 1–6 同步切换音轨。可选择测试听者 P0181、P0190、P0200。

| 快捷键 | 试听条件 |
| --- | --- |
| 1 | 原始干声 |
| 2 | 实测幅度与测量所得 ITD 的最小相位重建 |
| 3 | Baseline |
| 4 | Baseline + DirFull |
| 5 | Baseline + PBC |
| 6 | Baseline + DirFull + PBC |

## 实验说明

每位听者使用 19 个观测方向和 20 步测试时优化。四个预测条件共用同一个 ITD 模型。页面使用 48 kHz、256 点双耳脉冲响应，在水平面上以 5° 为间隔对 72 个方向做线性插值。

Baseline 使用原版 SPARO-B 的最小相位数据，其余三组使用 FreeFieldComp 数据。Baseline 和 DirFull 使用单耳更新，含 PBC 的两组使用双耳联合更新。可用此页比较听感，跨训练策略的差异无法单独归因于某项损失。

## 来源

- 听者数据来自 Engel 等人的 [The SONICOM HRTF Dataset](https://doi.org/10.17743/jaes.2022.0066)。本页使用重建或模型预测的双耳响应。
- 模型依据 [HRTF Upsampling and Personalization via Neural Operators](https://arxiv.org/abs/2610.20400)。
- 同步切换的交互方式参考 [HRIR-Former](https://shaohenry.github.io/HRIR-Former/#demo)。

- 英语语音采用 [HRIR-Former 的 Speech 干声](https://shaohenry.github.io/HRIR-Former/assets/audio/speech_dry.m4a) 前 15 秒，已做电平调整和淡入淡出。语音出自 Reddy 等人的 [MS-SNSD](https://doi.org/10.21437/Interspeech.2019-3087)，详见[数据来源及授权说明](https://github.com/microsoft/MS-SNSD#dataset-licenses)。器乐和粉红噪声由程序合成。
