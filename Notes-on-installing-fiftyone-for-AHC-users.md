`fiftyone` requires Python <= 3.12

`uv` is a fast Python packaging tool

## Linux (Ubuntu 24.04.2 LTS under WSL2 on Windows 11)

```bash
uv venv fiftyone --python 3.12 --seed
source fiftyone/bin/activate
uv pip install fiftyone
uv pip install torch torchvision
uv pip install tensorflow tensorflow-datasets
uv pip install transformers huggingface_hub
uv pip install pdf2image
fiftyone plugins download https://github.com/voxel51/fiftyone-plugins --plugin-names @voxel51/utils @voxel51/io @voxel51/brain @voxel51/zoo @voxel51/annotation @voxel51/evaluation @voxel51/indexes @voxel51/delegated @voxel51/plugins
fiftyone plugins download https://github.com/brimoor/pdf-loader
fiftyone plugins download https://github.com/voxel51/fiftyone-huggingface-plugins
fiftyone plugins download https://github.com/jacobmarks/keyword-search-plugin
apt install poppler-utils
```

### Running

```
fiftyone app launch
```
