# NVIDIA 原生 Vulkan MSAA 8× 实验结果

## 主测配置

使用冻结输入 `NV-AA8-20261216-v1`。设备为 NVIDIA GeForce RTX 5070，驱动 581.57，Vulkan 1.4.312。整张离屏 framebuffer 固定 **1280×720**。颜色附件为 **8× RGBA8_UNORM**，深度模板附件为 **8× D24_UNORM_S8_UINT**，输出为 1× RGBA8_UNORM。Vulkan 查询确认了两个附件在实际 usage 下支持 8×，标准点位标志为真，设备报告子像素精度为 8 位。每帧按原始 fills 顺序逐笔清模板、累加有向三角形、执行一次 Cover，最后只 resolve 一次。各输入的 ROI 仅决定裁剪及回读范围，几何顶点仍使用完整画布坐标。

| 批次 | GPU 原始 RGBA | 从同一 RGBA 生成的 PNG | 交接包校验 |
| --- | ---: | ---: | --- |
| smoke | 38 | 38 | 通过 |
| pilot | 646 | 646 | 通过 |
| all | 13,498 | 13,498 | 通过 |

全量含字体 **7,072 帧**和三角形 **6,426 帧**。smoke 和 pilot 对应帧的原始 RGBA SHA-256 均与全量同 ID 匹配。三轮数据各自保存，正式汇总使用全量。全量合成后 RGBA 共 6,758,260,512 字节。

| 用例 | 全量帧数 |
| --- | ---: |
| 字体单笔白字 | 1,768 |
| 字体同色同位重复 | 1,768 |
| 字体同位先红后蓝 | 1,768 |
| 字体错位先红后蓝 | 1,768 |
| T1 普通三角形 | 459 |
| T2 细长三角形 | 1,836 |
| T3 完整矩形 | 459 |
| T3 一次填充 | 1,836 |
| T3 两次填充 | 1,836 |

## 原始输出与合成前样本

- `native_all/raw/<id>.rgba` 是 resolve 后 1× 目标的 GPU 直接回读，像素为紧密排列的 RGBA8 UNORM。每像素 4 字节。PNG 从这份数据无损生成。
- `pre_resolve_all/samples/<id>.rgba8x.zlib` 保存独立诊断执行中 **8× 附件内每个颜色样本**。渲染后保留该附件，按标准位置索引逐样本读取，经 `packUnorm4x8` 将存储的 UNORM 样本还原为字节。每像素解压后 32 字节，顺序为 `[y][x][s0…s7][R,G,B,A]`。这些是颜色附件已量化的值，采集阶段位于片元着色器的浮点输出之后。独立诊断启用了 8× 附件的保存与采样读回，逐帧对照合成后基线哈希。
- `analysis/initial-phase-index.csv` 索引全部 794 个第 0 相位输出，包括 416 帧字体和 378 帧三角形。索引列出 ROI 尺寸、合成后 RGBA、PNG 和逐样本文件的相对路径。

全量 13,498 份逐样本文件均已解压并校验 SHA-256。诊断中的 13,498 帧合成后回读也全部与原生主测逐字节一致。对 smoke 的 38 帧独立求 8 样本均值，和硬件 resolve 的最大差为 **0.5 个 8-bit 码值**。全量合成前样本展开后为 54,066,084,096 字节，逐帧无损压缩后为 270,394,194 字节。

可用下式从记录中读取指定像素和样本的四个通道。坐标从该帧 ROI 左上角起算。

```python
import zlib
from pathlib import Path

data = zlib.decompress(Path(sample_file).read_bytes())
offset = ((y * roi_width + x) * 8 + sample_index) * 4
rgba = tuple(data[offset:offset + 4])
```

## 可直接复核的诊断结果

| 诊断项 | 原生 8× MSAA 结果 |
| --- | --- |
| 字体同色同位重复 vs 单笔白字 | 1,768／1,768 帧逐像素一致 |
| 字体同位先红后蓝 | 1,768 帧中红色残留像素为 0 |
| 字体错位先红后蓝 | 1,768 帧均观测到红色露出，共 61,989 像素 |
| T3 接缝 | 全量 1,463,285 个接缝像素观测，接缝 MAE 为 0，偏暗像素为 0。RECT 的 AC 和 BD 区域分别计数。 |
| T3 验证点 | 画布坐标 (398,280)，RECT、AC_01_ONE_FILL、AC_01_TWO_FILLS 三种输出均为 (255,255,255,255)。 |

接缝统计按交接规范在距指定对角线 ≤ 1.5 px、投影在线段内、距每条外边 > 2 px 的矩形内部测量。该处解析参考为白色，任一通道小于 255 判为偏暗。T3 帧的灰度通道一致性已由原始校验程序验证。逐帧和分组 CSV 保存于 `analysis`。

正式的边缘 MAE、边缘 P95、动态 RMS 以及与原机 CModel 的匹配率、最大通道差和差异图，需要原机的冻结 Golden、公共评价掩码和对照输出。本包提供按 ID 汇总所需的原始回读与元数据。回读 ROI 是采集窗口，评价使用原机的公共掩码。

## NVIDIA CSAA 8× 独立诊断

同一台 RTX 5070 上，128 个可用的窗口多重采样 WGL 像素格式中，**没有** 4 个完整样本加 8 个覆盖位置的 `4/8` 档。OpenGL FBO 对 `4/8` 的实测请求分配为 `8/8`。依据是实际查询颜色和模板附件、绘制、resolve 与像素读回。记录位于 `csaa8_diagnostic/unsupported.json` 和 `csaa8_diagnostic/wgl-gl-native-csaa8.txt`。

Vulkan 驱动另报告支持 NVIDIA 混合附件的 8 光栅／8 模板／4 颜色组合。用默认 MERGE 和 Alpha 覆盖调制独立试跑 smoke，首帧完成回读，第二帧在提交阶段返回 `VK_ERROR_DEVICE_LOST`。部分 RGBA、PNG、配置、源码和错误日志一起保留。该路径的采样与颜色合成规则有独立定义，主测汇总仅使用标准 Vulkan 8× MSAA。 [Khronos 混合采样规范](https://docs.vulkan.org/refpages/latest/refpages/source/VK_NV_framebuffer_mixed_samples.html)。

## 汇总文件

结果目录为 `D:\nvdia\csaa\test\msaa8-results-20261216`。每个 native 批次含 `run.json`、`frames.jsonl`、`raw`、`images`、`evidence` 和 `src`。逐样本诊断包含自己的设备记录、源码和帧清单。原始冻结输入包在 `input`，分组及逐帧诊断结果在 `analysis`。

原生渲染和样本导出源码使用 Python 绑定直接调用系统 Vulkan。随包有 GLSL、SPIR-V、依赖版本和启动记录。基础调用例子见 `native_all/src/README.md`。逐样本诊断的调用增加 `--baseline <native_all目录>` 参数，其 `--run` 指向新目录。
