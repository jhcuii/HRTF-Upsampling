# HRTF Upsampling · SPARO M19

## [🎧 点击在线试听 · Listening Demo](https://jhcuii.github.io/HRTF-Upsampling/)

戴上立体声耳机，点击上方链接即可试听，无需下载。建议从低音量开始，关闭系统空间音效。

18 条音轨已预先渲染为 48 kHz 双声道 FLAC。网页优先加载当前音轨，其余条件在后台加载。

每段 15 秒。声源从正前方出发，依次经过左侧、后方和右侧。空格控制播放和暂停，数字键 1–6 同步切换音轨。测试听者为 P0181。

| 快捷键 | 试听条件 |
| --- | --- |
| 1 | 原始干声 |
| 2 | 实测幅度与测量所得 ITD 的最小相位重建 |
| 3 | Baseline |
| 4 | Baseline + DirFull |
| 5 | Baseline + PBC |
| 6 | Baseline + DirFull + PBC |

## [声源定位预实验](https://jhcuii.github.io/HRTF-Upsampling/localization.html)

仅使用 P0181。戴好立体声耳机，先练习 4 题，再完成 4 组各 40 题。每题播放 1.5 秒静止粉红噪声。俯视图正前方朝上，侧视图正前方朝右。点击圆盘或使用滑块作答。

正式题包括实测参考重建与四个模型，每种条件使用 8 个水平和 8 个垂直未测方向。每轮随机打乱 80 个条件，完成两轮。五组共用同一段激励和全局增益。练习方向与正式题分离。

进度仅保存在当前浏览器，页面不会向研究者提交数据。结束后请导出 CSV。方位角从正前方起算，向左为正。球面误差为所在大圆的最短角距。前后混淆取 1，正确取 0，正侧方或正上、下方的回答留空。单个非个性化听者的结果适用于试验流程验证。

## 实验说明

每位听者使用 19 个观测方向和 20 步测试时优化。四个预测条件共用同一个 ITD 模型。页面使用 48 kHz、256 点双耳脉冲响应，在水平面上以 5° 为间隔对 72 个方向做线性插值。

Baseline 使用原版 SPARO-B 的最小相位数据，其余三组使用 FreeFieldComp 数据。Baseline 和 DirFull 使用单耳更新，含 PBC 的两组使用双耳联合更新。可用此页比较听感，跨训练策略的差异无法单独归因于某项损失。

## 来源

- 听者数据来自 Engel 等人的 [The SONICOM HRTF Dataset](https://doi.org/10.17743/jaes.2022.0066)。本页使用重建或模型预测的双耳响应。
- 模型依据 [HRTF Upsampling and Personalization via Neural Operators](https://arxiv.org/abs/2610.20400)。
- 同步切换的交互方式参考 [HRIR-Former](https://shaohenry.github.io/HRIR-Former/#demo)。

- 英语语音采用 [HRIR-Former 的 Speech 干声](https://shaohenry.github.io/HRIR-Former/assets/audio/speech_dry.m4a) 前 15 秒，已做电平调整和淡入淡出。语音出自 Reddy 等人的 [MS-SNSD](https://doi.org/10.21437/Interspeech.2019-3087)，详见[数据来源及授权说明](https://github.com/microsoft/MS-SNSD#dataset-licenses)。器乐和粉红噪声由程序合成。
