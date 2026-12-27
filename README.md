# pip index for Macs with an NVIDIA card

One index for all our Mac builds (CUDA runs here, through [Jacket](https://getjacket.app)). Add it to your
project and install packages the usual way:

```text
--extra-index-url https://sebula.github.io/jacket-pip/simple/
torch==2.15.0
```

The index only lists files; they are downloaded from the Releases of the repositories in `repos.txt` (now:
[torch](https://github.com/sebula/jacket-torch) and [mlx-jacket](https://github.com/sebula/jacket-mlx)), each with its sha256. It is rebuilt every hour and on every
push, by `make_index.py`.

Licence: MIT.
