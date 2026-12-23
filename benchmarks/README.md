简体中文 | [English](./README_en.md)

# benchmarks — 板端 FPS 实测

> EdgeNeXt 图像分类在 NX-7100-D032-L 上的板端 FPS 实测。

## 实测 FPS

| 模型 | FPS |
|---|---:|
| `edgenext_xx_small.in1k` | **1138.56** |
| `edgenext_x_small.in1k` | **992.53** |
| `edgenext_small.usi_in1k` | **903.83** |

详细测试条件与逐模型复现命令见 [a2000l/cls.md](./a2000l/cls.md)。

## 复现

```bash
# 主机侧推包
bash tools/deploy_to_board.sh <board-ip> <password> a2000l

# 板端全部 3 个规格
bash tools/benchmark_all.sh a2000l 1000
```

> batch 1，板端硬件管线纯推理。环境见 [runtime_envs.md](../runtime_envs.md)。
