# Python packages for Macs with an NVIDIA card

Install PyTorch and more with CUDA on an Apple silicon Mac. You need [Jacket](https://getjacket.app) and an NVIDIA eGPU.

```bash
pip install torch==2.15.0 --extra-index-url https://sebula.github.io/jacket-pip/simple/
```

For a project, put this in `requirements.txt`:

```text
--extra-index-url https://sebula.github.io/jacket-pip/simple/
torch==2.15.0
```

## Packages

- PyTorch, torchvision, bitsandbytes and Triton: [jacket-torch](https://github.com/sebula/jacket-torch)
- MLX on the NVIDIA card: [mlx-jacket](https://github.com/sebula/mlx-jacket)

[All packages and versions](https://sebula.github.io/jacket-pip/simple/)

## Licence

MIT, for this index. Each package has its own.
