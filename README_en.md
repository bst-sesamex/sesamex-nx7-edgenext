English | [简体中文](./README.md)

# sesamex-nx7-edgenext

EdgeNeXt image classification on BST **NX-7100-D032-L** — 3 BSTNNX FP16 compiled packages, verified on the board (C++ and Python demos).

- **Task**: single-label image classification, ImageNet-1k 1000 classes, top-5 probabilities; EdgeNeXt blends depth-wise convs with self-attention at very small model sizes for edge devices.
- **Upstream**: timm (EdgeNeXt weights Apache-2.0, original work MIT)
- **Toolchain**: `bst_ai_tools:2.2.0-a2000l` (bst_run 2.2.0, compile-only `-sr -ss`)
- **Board runtime**: libbsnnrt v1.5.7 (BSNN 0.13 API), OpenCV 4.6, Ubuntu 24.04 aarch64

> EdgeNeXt (AAAI 2023): split-depth-wise convs + modified MBConv hybrid across stages; the 3 variants here (xx_small / x_small / small.usi) are all 256×256.

## 1. Model and parameters

| Item | Value |
|---|---|
| Input | 256×256 RGB (short-side resize to round(256·256/224)=292 + center crop 256) |
| Normalization | /255 then mean=(0.485, 0.456, 0.406), std=(0.229, 0.224, 0.225) |
| Output | `[1,1000]` logits; softmax / top-5 on CPU |
| Classes | 1000 (ImageNet-1k) |
| Precision | FP16 |
| batch | 1 |

## 2. Supported models and board FPS

> Test conditions: NX-7100-D032-L, pure inference, batch 1; `bsnn-sampbench -l 1000 -p 4`.

| Model | Params | FPS |
|---|---:|---:|
| `edgenext_xx_small.in1k` | 1.33M | 1138.56 |
| `edgenext_x_small.in1k` | 2.34M | 992.53 |
| `edgenext_small.usi_in1k` | 5.59M | 903.83 |

> Board-side hardware-pipeline pure inference; see [runtime_envs.md](./runtime_envs.md) for the test environment.
> Package SHA256 listed in [manifest.yaml](./manifest.yaml); re-check with `python3 tools/verify_models.py`.

## 3. Directory layout

```
├── README.md / README_cn.md / README_en.md   this file (Chinese / Chinese / English)
├── use.md                       directory overview
├── runtime_envs.md              board / toolchain version log
├── LICENSE                      Apache-2.0 (code and weights)
├── manifest.yaml                BSTNNX version + per-package SHA256 + FPS + validation index
├── conversion/                  timm weights → onnx export, batch compile script, upstream assets
├── model/a2000l/                3 compiled packages (5 files each)
├── runtime/cpp/                 C++ board demo (CMake)
├── runtime/python/              Python board demo (ctypes on libbsnnrt)
├── evaluator/                   MAE + cosine similarity validation, 100 random images
├── benchmarks/                  board FPS measurements and reproduction
├── test_data/                   test images
└── tools/                       verify / download-assets / deploy / benchmark scripts
```

Each package has exactly 5 files: `metadata.bin` / `weight_0.bin` / `weight_1.bin` / `low_level_dag_0.bin` / `rvv_lib.bin`.

## 4. Model conversion

> timm weights (safetensors) → ONNX; runs on an x86 host.

```bash
pip3 install timm torch onnx safetensors

cd conversion
python3 export_onnx_edgenext.py --weights-dir assets/pt --out-dir assets/onnx
# output: conversion/assets/onnx/edgenext_{xx_small.in1k,x_small.in1k,small.usi_in1k}.onnx (opset 17, NCHW)
```

> The export loads safetensors with `timm.create_model(..., pretrained=False)` + `load_state_dict`;
> input name `input`, output name `output` (logits; softmax is not in the graph).

Upstream safetensors/`.onnx` files **are stored in the repo** ([conversion/assets/pt](./conversion/assets/pt) and
[conversion/assets/onnx](./conversion/assets/onnx)); SHA256 list in
[conversion/assets/MANIFEST.txt](./conversion/assets/MANIFEST.txt), check with
`bash tools/download_assets.sh` or `python3 tools/verify_assets.py`.

## 5. Model compilation

> ONNX → BSTNNX FP16 via the docker toolchain on an x86 host.

```bash
cd conversion
bash compile.sh                 # all 3 variants → conversion/output/A2000L/
bash compile.sh edgenext_xx_small.in1k        # a single variant
# then copy output/A2000L/<variant> into model/a2000l/ and verify:
python3 tools/verify_models.py
```

Compile flags (all via `bst_run` command line; no yaml compile config on A2000):
`bst_run -m=<onnx> -it=f16 -t=A2000L -sr -ss --no-color` (256×256 RGB, f16; the 2.2.0-a2000l image is compile-only, board=False in the chip registry — functional checks use the §6 demos).

## 6. Board test

> Board environment: NX-7100-D032-L, Ubuntu 24.04 aarch64.

### 6.1 C++ demo

> Prerequisites on a fresh board: libbsnnrt (v1.5.7, `/usr/lib/libbsnnrt.so` + `/usr/include/bsnn/bsnn.h`) and OpenCV 4.x (auto-detected by cmake); both ship with the NX-7100-D032-L image.

```bash
# deploy (host side, board IP/password as arguments)
bash tools/deploy_to_board.sh <board-ip> <root-password> a2000l

# build on the board (cmake + g++, OpenCV 4.x, libbsnnrt 0.13 API)
cd runtime/cpp && bash build.sh

# run (top-5 on test_data/sample.jpg)
bash run_demo.sh            # equivalent to the line below
./build/edgenext_demo -i ../../test_data/sample.jpg -m ../../model/a2000l/edgenext_xx_small.in1k
```

### 6.2 Python demo

> ctypes on libbsnnrt directly; self-contained, no pybsnn wheel needed.

```bash
cd runtime/python
python3 pybsnn_demo.py -i ../../test_data/sample.jpg -m ../../model/a2000l/edgenext_xx_small.in1k --norm imagenet
python3 pybsnn_demo.py -i ../../test_data/sample.jpg -m ../../model/a2000l/edgenext_xx_small.in1k --norm imagenet --loop 100   # with FPS
```

### 6.3 Pure-inference FPS

> Board-side bsnn-sampbench tool.

```bash
/userdata/bsnn/app/bsnn-sampbench -m model/a2000l/edgenext_xx_small.in1k/metadata.bin -l 1000 -p 4
# or all 3 variants in one go:
bash tools/benchmark_all.sh a2000l 1000
```

## 7. Visual examples

Input `test_data/sample.jpg`, model `edgenext_xx_small.in1k`, measured on NX-7100-D032-L (top-1 tench 0.9849, C++/Python identical; top-5 overlay in the top-right corner):

| | File |
|---|---|
| C++ demo output (top-5 overlay) | [test_data/edgenext_xx_small_cpp_a2000l.jpg](./test_data/edgenext_xx_small_cpp_a2000l.jpg) |
| Python demo output (top-5 overlay) | [test_data/edgenext_xx_small_py_a2000l.jpg](./test_data/edgenext_xx_small_py_a2000l.jpg) |

The terminal prints top-5 as well; reference output: [test_data/edgenext_xx_small_py_a2000l.txt](./test_data/edgenext_xx_small_py_a2000l.txt)

Reproduce (on the board):

```bash
# C++ (top-1 tench)
./build/edgenext_demo -i ../../test_data/sample.jpg -m ../../model/a2000l/edgenext_xx_small.in1k -o out.jpg
# output should match test_data/edgenext_xx_small_cpp_a2000l.jpg

# Python (same top-5 as C++)
cd ../python && python3 pybsnn_demo.py -i ../../test_data/sample.jpg -m ../../model/a2000l/edgenext_xx_small.in1k --norm imagenet -o out.jpg
# output should match test_data/edgenext_xx_small_py_a2000l.jpg
```

## 8. Validation standard

100 random images from the dataset (ImageNet-1k validation sampling); MAE and cosine similarity.

- Board packages (pybsnn backend) vs upstream ONNX (onnxruntime FP32 reference), per-tensor;
- Metric definitions:

`MAE = (1/N) Σ |xᵢ − yᵢ|`

`cosine = x·y / (‖x‖₂ · ‖y‖₂)`

- Per-tensor cosine similarity ≥ 0.99 → PASS; a model takes its worst tensor; zero-norm tensors are undefined and not counted;
- Reproduce with [evaluator/README.md](./evaluator/README.md) (`evaluator/eval_collect_board.py` on the board + `evaluator/eval_validate.py` on PC for the reference and `--compare` scoring).

Measured results (ImageNet random 100 images, per-tensor, single output `[1,1000]`):

| Model | Tensors passed | Min cosine similarity | Max MAE | Result |
|---|---|---|---|---|
| `edgenext_xx_small.in1k` | 1/1 | 0.999874 | 0.006655 | PASS |
| `edgenext_x_small.in1k` | 1/1 | 0.999819 | 0.005742 | PASS |
| `edgenext_small.usi_in1k` | 1/1 | 0.999944 | 0.004149 | PASS |

## 9. License

- **Code/config/docs** (runtime, conversion, evaluator, tools): Apache-2.0, see [LICENSE](./LICENSE).
- **Model weights** (model/ packages and upstream safetensors/onnx): EdgeNeXt weights published via timm are **Apache-2.0**; compiled packages inherit that license.
