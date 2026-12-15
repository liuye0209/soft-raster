[English](./README.md) | 简体中文

# soft-raster（软光栅六关）

[![Language: C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=flat-square&logo=cplusplus&logoColor=white)](#快速开始)
[![Dependencies: Zero](https://img.shields.io/badge/Dependencies-Zero_(No_OpenGL)-16A34A?style=flat-square)](#架构与图形管线工程约定)
[![Stages: L0–L5](https://img.shields.io/badge/Stages-L0_to_L5_Gated-0F172A?style=flat-square)](#六关演进与数值验收门禁)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](./LICENSE)

从零实现的纯标准 **C++17 软光栅渲染器**（零第三方库、零 OpenGL）与分关数值验收工作流：从 Bresenham 线段（L0）逐步推进至双趟正交阴影贴图（L5），将 `african_head.obj` 渲染为 TGA 成图，每关内置确定性数值门禁与退出码校验。

## 渲染效果展示

以下成图由 `src/lesson5_shadow.cpp` 本地实跑输出（`c++ -std=c++17 -O2`，macOS Apple Silicon 耗时 125 ms），第 5 关全部四道数值门禁通过（`G1: 28.56%`、`G2: 4.23e-16`、`G3: 9.10%`、`G4: 56.08%`）：

| 第 5 关最终渲染成图（`lesson5_shadow.png`） | 光源正交阴影深度图（`lesson5_shadowmap.png`） |
| :---: | :---: |
| ![第 5 关双趟阴影贴图渲染成图](./docs/renders/lesson5_shadow.png) | ![第 5 关光源正交阴影深度图](./docs/renders/lesson5_shadowmap.png) |

## 核心痛点与特性

从零写软光栅器最致命的失败模式不是写不出代码，而是**六个 Bug 叠在一张错误成图上**——明暗反转（面剔除符号）、贴图倒置（UV 镜像）、透视浮肿（`m[3][3]` 清零）、碎面（逐面切线）、假高光（clamp 后的 `n·l`）与全脸阴影 acne（凭感觉调 bias）同时出现，仅靠肉眼几乎无从下手。

- **严格分关门禁（`L0` → `L5`）**：每关都是独立可编译的 `.cpp` 程序，打印确定性量化指标，全部门禁通过才返回退出码 `0`；任何一步未验收不进入下一关。
- **纯标准 C++17、零外部依赖**：仅依赖标准库头文件，数学库、OBJ 加载器、TGA 编解码与三角形光栅化器均在 `src/` 下从零实现。
- **配套诊断工具与避坑手册**：附带 `debug_winding.cpp`、`debug_selfproj.cpp`、`debug_shadowwinding.cpp`、`debug_turntable.cpp` 专项排错程序，以及 `SKILL.md` 中的常见错误与判决性诊断流程。
- **内置完整测试资产**：`assets/` 直接包含 `african_head.obj` 及漫反射、切线空间法线与高光贴图。

### 六关演进与数值验收门禁

| 关卡 | 主题 | 确定性数值验收门禁 |
| :---: | :--- | :--- |
| **L0** | Bresenham 线段 | 头像线框完整成图 |
| **L1** | 三角形光栅化 + 面法线光照 | 凸亮凹暗；嘴部黑块为无 z-buffer 教学伪影 |
| **L2** | 重心坐标 + z-buffer + UV 纹理 | 画布覆盖率 `56.08%`，`uv ∈ [0.001, 0.999]` |
| **L3** | 切线空间法线贴图 | 逐片元 TBN 正交性最差相关 `4.4e-16`；毛孔与疤痕细节清晰可见 |
| **L4** | Phong 高光 | `spec > 0.5` 占比 `0.0193%`（鼻尖 / 锁骨 / 唇部） |
| **L5** | 双趟正交阴影贴图 | 阴影深度图填充率 `28.56%`；向光面阴影占比 `9.10%`（`bias = 0.03`） |

## 架构与图形管线工程约定

### 仓库结构

```text
soft-raster/
├── SKILL.md            # 六关工作流、深度坐标约定、常见错误与判决性诊断
├── README.md           # 英文项目说明与跨平台构建指南
├── README.zh-CN.md     # 本文件（中文说明）
├── assets/             # african_head.obj + diffuse / nm_tangent / spec 贴图
├── src/
│   ├── geometry.h      # 向量/矩阵运算、lookat / perspective / orthographic 变换
│   ├── model.h         # Wavefront OBJ 模型加载与归一化
│   ├── tga.h           # TGA 图像读写实现
│   ├── raster.h        # 公共三角形光栅化、重心裁剪与 keep-max z-buffer
│   ├── lesson0_wireframe.cpp ... lesson5_shadow.cpp
│   ├── tga2bmp.cpp     # TGA 转 BMP 转换工具
│   └── debug_*.cpp     # 绕序、自投影与转台专项诊断程序
├── fetch-assets.ps1    # Windows 资产下载脚本（含代理回退、尺寸校验与重试）
└── tga2png.ps1         # Windows 批量 BMP 转 PNG 辅助脚本
```

### 关键设计约定（详见 `SKILL.md`）

1. **统一深度约定（`depth = 1 − z_ndc ∈ [0, 2]`，大 = 近）**：采用 GL 右手相机与 **keep-max** z-buffer，确保主渲染趟与光源深度趟共享一致的深度比较语义。
2. **屏幕 Y 翻转下的面剔除符号**：屏幕坐标系 Y 轴翻转后，正面三角形满足 `area2 < 0`（`if (area2 >= 0) return;`），杜绝内外翻转导致的明暗倒置。
3. **逐顶点切线累积 + 逐片元 Gram-Schmidt 正交化**：逐面切线必然导致硬边碎面；`lesson3`–`lesson5` 在顶点处累积平均切线，并在片元阶段先归一化平滑法线再正交化 TBN 基（最差 `|dot| < 1e-9`）。
4. **基于三峰直方图的阴影 Bias 定值（`0.03`）**：通过统计向光片元的 `shadow_z - depth_light` 分布直方图确定 `bias = 0.03`，精准吞掉 `±0.006` 量化尖峰同时保留真实遮挡体，不靠盲调。

## 快速开始

### macOS / Linux（`clang++` 或 `g++`）

```bash
git clone https://github.com/liuye0209/soft-raster.git
cd soft-raster
mkdir -p out

# 编译并运行第 5 关（打印四道门禁并输出阴影深度图与最终成图）
c++ -std=c++17 -O2 -Isrc src/lesson5_shadow.cpp -o out/lesson5
./out/lesson5 assets out

# 可选：将 TGA 转为 BMP 以便快速查看
c++ -std=c++17 -O2 -Isrc src/tga2bmp.cpp -o out/tga2bmp
./out/tga2bmp out/lesson5_shadow.tga out/lesson5_shadow.bmp
```

### Windows（MinGW `g++` + PowerShell）

```powershell
mkdir out -Force
g++ -std=c++17 -O2 -Isrc src/lesson5_shadow.cpp -o out/lesson5.exe
.\out\lesson5.exe assets out
g++ -std=c++17 -O2 -Isrc src/tga2bmp.cpp -o out/tga2bmp.exe
.\out\tga2bmp.exe out/lesson5_shadow.tga out/lesson5_shadow.bmp
powershell -NoProfile -ExecutionPolicy Bypass -File tga2png.ps1
```

其余关卡（`lesson0_wireframe.cpp` 至 `lesson4_phong.cpp`）均采用相同的编译参数（`-std=c++17 -O2 -Isrc`）与运行参数（`assets out`）。

## 路线图

- 增加 GitHub Actions CI 工作流，在 Linux/macOS/Windows 上自动编译并运行 L0–L5 全部数值门禁测试。
- 在 `docs/renders/` 下继续补充 L0–L4 阶段演进对比拼图（当前已包含 L5 最终成图与阴影深度图）。

## 致谢与许可

- 课程脉络与基础模型资产来自 [ssloy/tinyrenderer](https://github.com/ssloy/tinyrenderer)，本库在其之上完成了独立的 C++17 实现、诊断程序与数值验收体系。
- 代码与文档基于 [MIT License](./LICENSE) 发布（署名 `liuye0209`）。
