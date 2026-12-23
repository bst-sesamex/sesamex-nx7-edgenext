
English | [简体中文](./cls.md)

# Benchmark — EdgeNeXt image classification

| item | value |
|---|---|
| task | image classification, 3 variants (see FPS table) |
| chip | NX-7100-D032-L EVB S 32G |
| precision | FP16 (BSTNNX `f16`) |
| input | 256×256 RGB (per-variant see root README §2), batch 1 |
| metric | FPS, pure inference, submit+wait, no pre/post-processing |
| tool | `bsnn-sampbench`, board hardware pipeline |
| iterations | 1000, 4 parallel |
| runtime | libbsnnrt v1.5.7 |

## Measured FPS

| model | FPS |
|---|---:|
| `edgenext_xx_small.in1k` | 1138.56 |
| `edgenext_x_small.in1k` | 992.53 |
| `edgenext_small.usi_in1k` | 903.83 |

## Reproduce

```bash
# host side deploy
bash tools/deploy_to_board.sh <board-ip> <password> a2000l

# single model on the board
/userdata/bsnn/app/bsnn-sampbench -m model/a2000l/<variant>/metadata.bin -l 1000 -p 4

# all 3 variants on the board
bash tools/benchmark_all.sh a2000l 1000
```

Functional check, top-5 output:

```bash
cd runtime/cpp && bash build.sh
./build/edgenext_demo -i ../../test_data/sample.jpg -m ../../model/a2000l/edgenext_xx_small.in1k
```

Environment: [runtime_envs.md](../../runtime_envs.md); per-package SHA256: [manifest.yaml](../../manifest.yaml).
