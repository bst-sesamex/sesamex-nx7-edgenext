English | [简体中文](./README.md)

# benchmarks — On-board FPS

> EdgeNeXt image classification FPS measured on NX-7100-D032-L.

## Measured FPS

| model | FPS |
|---|---:|
| `edgenext_xx_small.in1k` | **1138.56** |
| `edgenext_x_small.in1k` | **992.53** |
| `edgenext_small.usi_in1k` | **903.83** |

Test conditions and per-model reproduce commands: [a2000l/cls_en.md](./a2000l/cls_en.md).

## Reproduce

```bash
# host side deploy
bash tools/deploy_to_board.sh <board-ip> <password> a2000l

# all 3 variants on the board
bash tools/benchmark_all.sh a2000l 1000
```

> batch 1, board hardware pipeline pure inference. Environment: [runtime_envs.md](../runtime_envs.md).
