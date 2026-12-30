# Aure · 护肤精华　#4670　原交付核验

[时间轴总览](https://github.com/hjh006/aure-4670/releases/download/v1.0.0/Aure-4670-Timeline.jpg)　[静音母版](https://github.com/hjh006/aure-4670/releases/download/v1.0.0/Aure-4670-Master.mp4)　[镜头表](https://github.com/hjh006/aure-4670/blob/f87d66ae91db6b3fedcf6a7a3c38855fbc749561/shotlist.csv)　[文件清单](https://github.com/hjh006/aure-4670/blob/f87d66ae91db6b3fedcf6a7a3c38855fbc749561/manifest.json)　[原摘要表](https://github.com/hjh006/aure-4670/blob/f87d66ae91db6b3fedcf6a7a3c38855fbc749561/SHA256SUMS)

从 [v1.0.0 的 19 个附件](https://github.com/hjh006/aure-4670/releases/tag/v1.0.0) 取 [Suite.zip](https://github.com/hjh006/aure-4670/releases/download/v1.0.0/Aure-4670-Suite.zip) 和 [Volumes.csv](https://github.com/hjh006/aure-4670/blob/f87d66ae91db6b3fedcf6a7a3c38855fbc749561/Volumes.csv) 中的 14 份 Frames ZIP。解压到同一空目录，保留子目录。另有直接预览、成片和摘要。GitHub 自动生成的 Source code ZIP 只含仓库索引。原发布标签对应 [提交 5735b68ae1](https://github.com/hjh006/aure-4670/commit/5735b68ae1f6d14460ff0a6e7ac4613d47ef11c4)，公开索引见 [固定树](https://github.com/hjh006/aure-4670/tree/f87d66ae91db6b3fedcf6a7a3c38855fbc749561)。附件以 [19 条 SHA-256](release-sha256.txt) 为准。

## 1　画面与动作

从 0 秒开始计时，帧号从 1 开始，帧区间含两端。播放器取样时可用 (帧号 − 1) ÷ 24。

| 时间 | 镜头与帧 | 核对位置 |
|---|---|---|
| 00:00–00:04 | S01 · 1–96 | 滴管吸液，中央气珠上行。第 14 帧释放，第 65 帧到上挡。液柱高度单独动画。 |
| 00:04–00:09 | S02 · 97–216 | 第 132 帧释放液珠，第 161 帧接触。对照 170、179、188、197 帧，波峰半径约 0.197、0.364、0.524、0.684 场景单位。 |
| 00:09–00:14 | S03 · 217–336 | 第 232 帧释放，第 257 帧再次触液，随后涟漪衰减，画面回到整瓶和滴管。 |

## 2　工程、镜头与模拟

每镜均有独立相机、程序材质和内嵌刚体烘焙。新进程重新采样的相机矩阵分别有 96、120、120 个不同值。三个场景的缓存起止与镜头一致。每镜原生缓存副本、矩阵和烘焙记录在 03_cache/S01 至 S03。

气珠的净浮升用正向重力近似，液滴用刚体代理求解，接触判据为与支撑面的间距 ≤0.0001 场景单位。液位、形变、融合和接触同步的波纹为造型动画，未进行流体场求解。详见 09_evidence/SerumChecks.json、SerumFrames.csv 和 SerumDimensions.csv。

## 3　通用核验入口

[复验步骤](REPRODUCE.md) · [实测字段与摘要](actual.json) · [按文件对应的来源和使用范围](authorization-index.json)

## 4　可编辑性与迁移边界

在 Linux x86_64 的干净目录用 Blender 4.3.2 出厂启动参数、禁止自动运行脚本，重新打开 `01_project/Aure.blend`。未发现链接库或未打包的外部文件图像，输出目录为相对路径。核对到 Cycles CPU、AgX、每帧采样上限 10、1280 × 720、24 fps 和 RGB 16 位 PNG。本次在独立目录执行原包 Inspect.py 与 MotionCheck.py，均正常退出。烘焙与矩阵 6 份，动作结果 3 份，全部与原交付逐字节相同。

原 09_evidence/Rerender.csv 含 1、48、49、96、97、156、157、216、217、276、277、336 帧的迁移重渲记录。12 对 RGB48LE 摘要相同，最大通道差均为 0。 本轮只核对这些既有记录，没有重新渲染，亦未验证另一台物理机或其他 Blender 版本。原工程 SHA-256 为 `3fd36e4f186ef2b6aea17de3c1f4962d353fb58c95977eb1ade8ed6ca5604469`。

## 5　目录与完整性

从原件解压目录读取 01_project 原生工程，02_assets 有资源说明，03_cache 依照第 2 节使用。04_render/S01、S02、S03 按绝对帧号排列。05_edit/Assembly.blend 通过相对路径引用全部 336 帧，重新打开已逐条检查。05_edit/encode.sh 提供编码步骤。06_audio/README.md 说明没有音频。07_output/Master.mp4 为静音母版。08_preview 含整片小样、各镜 Contact.jpg、Preview.mp4 及 match 同帧图。

清单中 425 条文件名、大小和 SHA-256 均匹配。加上 manifest.json 共 426 条摘要均通过，再计入 SHA256SUMS 本身，原件合计 427 个文件。后加的网页说明不计入原件。三百三十六张 PNG 编号连续、位深和块 CRC 均通过。逐帧解码母版及原图到 96 × 54 RGB24 比较，对应帧绝对误差均值 2.09787/255，最大单帧均值 2.36233/255。这是缩小后的一致性抽查，不能证明有损编码逐像素相同。

## 6　来源、署名及约定用途

[原权属记录](https://github.com/hjh006/aure-4670/blob/f87d66ae91db6b3fedcf6a7a3c38855fbc749561/RIGHTS.md) · [原清单](https://github.com/hjh006/aure-4670/blob/f87d66ae91db6b3fedcf6a7a3c38855fbc749561/BOM.csv) · [逐文件对照](authorization-index.json)

本次制作采用 AI 辅助编程、自建几何、程序材质、动画与刚体解算，经原生剪辑及编码得到成片。原 [RightsFiles.csv](https://github.com/hjh006/aure-4670/blob/f87d66ae91db6b3fedcf6a7a3c38855fbc749561/RightsFiles.csv) 的 424 条对应关系已核实。该表与 manifest.json 的摘要在 SHA256SUMS 内，摘要表自身的哈希见 actual.json。原 BOM 单列制作工具，Pillow 内置字形仅用于预览标注，未分发字体文件。没有另附外部商标、模型、实拍或音乐资产。 仅限现有有效约定及实际可授予权利范围内的本次商业广告验收、编辑、制作与展示。 本页作为对应原文件的技术索引，未另附新签署的合同，未增加独占、转让、再许可或模型训练权。第三方工具信息和预览标注以原说明为准。

## 7　时长

本片共 336 帧，24 fps 下 14.000 秒，最后一帧于 13.958333 秒开始。三镜时长依次为 4、5、5 秒。结算仍以原订单约定为准。

## 8　确认范围

上述为原文件及可复验记录。画面观感、实际设备的可移植性和最终接受由委托方核对，本文不代表平台重新评分或买方已确认。
