# Aure commercial — order #4670 official v1.0.0

**Full fixed release, including every Blender project and all 336 rendered frames:** https://github.com/hjh006/aure-4670/releases/tag/v1.0.0

The files at this repository root mirror the acceptance manifest, rights files and verification evidence in the released package. The full source and complete render sequence are in the downloadable assets, not the automatic Source code ZIP. The release tag and released asset SHA256 digests are unchanged. Restore by downloading the Suite.zip and all 14 frame volumes, extracting them to the same directory and executing `sha256sum -c SHA256SUMS`. The original README in Suite.zip contains the complete reproducibility commands; selected documentation is reproduced below. All paths in this document refer to the restored package.

# Aure　精华 · 吸取、滴落与涟漪

一条原创静音产品广告。14.000 秒，24 fps，1280 × 720，336 帧。成片从第 1 帧开始，第 336 帧的呈现时刻为 13.958333 秒。按 14 × 25 元计算为 350 元，平台成交报价 US$48.53。最终验收及结算以客户实际回复与订单记录为准。

## 播放与编辑

1. 解压全部文件到同一空目录，保留相对路径。在根目录用 sha256sum -c SHA256SUMS 逐文件检查。先看 07_output/Master.mp4，低码率预览及逐镜对照图在 08_preview。
2. 用 Blender 4.3.2 打开 01_project/Aure.blend。右上角选择 S01、S02 或 S03。每镜从时间范围首帧开始播放，可在相机视图和时间轴调整镜头。三个区间分别为 1–96、97–216、217–336。原生缓存和备份说明见 03_cache/README.md。
3. 材质采用可编辑的程序化棚拍光照。材质节点根据法线与观察向量计算软箱、边缘反射和条光。Softbox sweep 控制条光轨迹，Pigment 控制主体底色，金属反射另有颜色分支。以连到输出的节点为准，未连线的初始参数节点不直接着色。无外置灯片或 HDRI。场景单位为动画设计单位。
4. 每镜输出至相对路径 //../04_render/S0x/F_，16 位 RGB PNG，Cycles CPU，每像素 10 个采样，AgX / AgX - Medium High Contrast。镜头和缓存保持独立，全部帧为原生渲染。05_edit/Assembly.blend 是使用相对路径的三段原生图像序列剪辑。主版无附加调色或插帧，以同顺序 PNG 直接编码。可在副本中用 sh 05_edit/encode.sh 重做 H.264 主版与四个代理，需要 FFmpeg 含 libx264。
5. 复验从完整副本的根目录执行下列命令。Blender 输出另存，不改交付帧。请选择尚不存在的检查目录。

```sh
blender -b 01_project/Aure.blend --python-exit-code 1 -P 09_evidence/Inspect.py -- review/cache
blender -b 01_project/Aure.blend --python-exit-code 1 -P 09_evidence/MotionCheck.py -- review/motion
blender -b 01_project/Aure.blend --python-exit-code 1 -P 09_evidence/InspectionViews.py -- review/views
blender -b 01_project/Aure.blend -S S01 -o //../review/S01/F_ -f 1,48,96
blender -b 01_project/Aure.blend -S S02 -o //../review/S02/F_ -f 97,156,216
blender -b 01_project/Aure.blend -S S03 -o //../review/S03/F_ -f 217,276,336
ffprobe -v error -count_frames -show_entries stream=codec_name,codec_type,width,height,r_frame_rate,avg_frame_rate,nb_read_frames,duration,pix_fmt,start_time:format=duration -of json 07_output/Master.mp4
```

## 动作与证据

实物参考、尺寸与设计说明见 reference-to-model.md。09_evidence/Views 中有正视、侧视、顶视与分解图，对照图使用同一工程的部件。

S01 透明管内液柱由几何动画表现，微泡由向上净加速度近似浮升。S02、S03 分别在第 161、257 帧检测到接触，同帧起波，212、308 帧恢复平静。滴落由真实刚体与平面碰撞解算，断颈、融合及波形用同步几何动画表达。未做全流体求解。

记录液柱求值高度、珠心投影、释放至接触间隙、径向网格位移及波峰。触液后第 9、18、27、36 帧检查正峰扩散和最大振幅衰减。投影表只检视锥，遮挡和光感另看帧图。 两次液心在画各 51/51 帧。四个时点的正峰半径 0.197 → 0.364 → 0.524 → 0.684，每次 16 个方位点都投影在画幅内。 数据见 09_evidence 下的 SerumFrames.csv / SerumChecks.json。逐镜数值参见 03_cache。日志摘录保留实际输出，省略机器路径与滚动进度。build.log 是首次烘焙时的场景统计。随后调整了折射、反射与液面接触处材质，未改变缓存。透明介质的 Core transmission 等节点可调光学参数。融合采用相交曲面与形态变化，接触时仍可见短暂的折射分界。 最终工程的物体计数与设置以各镜 simulate_bake_report.json 为准。ImageIntegrity.csv 记录从渲染器输出中移除本机文件路径元数据前后的文件摘要。已检查表内原片及视图 PNG 的 CRC，确认像素数据块逐字节不变。Render.csv 记录逐帧渲染与写出墙钟，包含同机负载差异，不作人工时或其他设备速率保证。

同一云端环境的新进程、独立路径下移入主工程，检查原生缓存、矩阵和网格，重渲首中尾及中点相邻帧共 12 张，解码 RGB48LE 摘要见 09_evidence/Rerender.csv。未实测另一台物理设备。主版为有损 H.264，336 帧 SSIM 平均 0.996898，最低 0.994453。计时与对照方法见 08_preview/Checks.json。协议、权属边界与客户核验见 RIGHTS.md 和 acceptance_matrix.csv。
