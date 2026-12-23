# spacemit-ep-test-assets

Versioned ONNX model and golden NPY test assets for [`spacemit-ep`](https://github.com/spacemit-com/spacemit-ep) (E2E model tests) and [`spacemit-ep-benchmark`](https://github.com/spacemit-com/spacemit-ep-benchmark).

All binary archives are published via **GitHub Releases** (never committed directly to Git history) and verified by SHA-256 at download time.

## Archive Layout Convention

Every release archive unpacks directly into a standard Modelzoo hierarchy:

```text
<task>/<model_family>/<precision>/
├── <model>.onnx
├── test_case_0/
│   ├── input_0.npy
│   └── output_0.npy
└── test_case_1/
    ├── input_0.npy
    └── output_0.npy
```

- Supported tasks: `classification/`, `detection/`, `pose/`, `segmentation/`, etc.
- Precision directories: `fp32/`, `fp16/`, `int8/`.
- Archives exclude legacy `.pb` files and prebuilt `epc_model_*` bundles so artifacts remain target-agnostic and compact.

## Releases

| Release Tag | Archive | Contents | Size | SHA-256 |
| --- | --- | --- | --- | --- |
| `ep-e2e-v1` | `ep-e2e-models-v1.tar.gz` | 7 curated ONNX E2E models (`squeezenet1.1` fp32, `mobilenet_v1` int8, `mobilenet_v2` fp16, `mobilenet_v3_small` fp16, `vit_tiny` fp32, `yolov8n` int8/fp16) + 2 NPY test cases each | 59 MiB | `5ab870653c923a0ea8f605167c04359faf58ba5417273475f91cb5ac26c85e76` |

## Usage with `spacemit-ep`

```bash
# Auto source (Nexus mirror first, fallback to GitHub Releases) with local cache
python3 test/e2e_models/fetch_models.py --asset ep_e2e_v1

# Force GitHub Releases directly
SPACEMIT_EP_DEPS_SOURCE=UPSTREAM python3 test/e2e_models/fetch_models.py --asset ep_e2e_v1
```

## Licensing

Repository metadata and scripts are licensed under MIT (see `LICENSE`). Pretrained model weights distributed in Release archives remain subject to their respective upstream model licenses.
