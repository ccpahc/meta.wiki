`fiftyone` requires Python <= 3.12

`uv` is a fast Python packaging tool. You can read [how to install it on the official website](https://docs.astral.sh/uv/getting-started/installation/).

You don't have to use `uv`; if you are happy creating virtual environments using e.g. `conda`/`mamba` etc. or pure Python, you can use the equivalent commands.

## Docker (advanced)

If you already have Docker (or Podman) running well on your system, you will probably get a working `fiftyone` environment quicker if you [use the official Docker image linked and described here](https://hub.docker.com/r/voxel51/fiftyone).

## Linux (Ubuntu 24.04.2 LTS under WSL2 on Windows 11)

### Installing

```bash
uv venv fiftyone --python 3.12 --seed # creates a new virtual environment with python 3.12 and pip
source fiftyone/bin/activate
uv pip install fiftyone # equivalent to pip install
uv pip install torch torchvision
uv pip install tensorflow tensorflow-datasets
uv pip install umap-learn
uv pip install pdf2image
uv pip install pyvips
uv pip install "transformers<=4.49.0" huggingface_hub
fiftyone plugins download https://github.com/voxel51/fiftyone-plugins --plugin-names @voxel51/utils @voxel51/io @voxel51/brain @voxel51/zoo @voxel51/annotation @voxel51/evaluation @voxel51/indexes @voxel51/delegated @voxel51/plugins

fiftyone plugins download https://github.com/brimoor/pdf-loader
fiftyone plugins download https://github.com/voxel51/fiftyone-huggingface-plugins --plugin-names @voxel51/transfomers
fiftyone plugins download https://github.com/jacobmarks/keyword-search-plugin
fiftyone plugins download https://github.com/ehofesmann/edit_label_attributes
apt install poppler-utils # this may be different for you depending on your distro; what is needed is a package providing `pdftoppm` and `pdftocairo`
```

### Running

In one terminal window, run:

```
export FIFTYONE_ALLOW_LEGACY_ORCHESTRATORS=true
fiftyone delegated launch
```


In a second terminal window, run:

```
export FIFTYONE_ALLOW_LEGACY_ORCHESTRATORS=true
fiftyone app launch
```

### Dependency on `mongodb`

`fiftyone` depends on a working installation of mongoDB. It will first try to use a built-in distribution of mongoDB that comes with the Python package. But this can go wrong, so it may be necessary to:

- [Install mongoDB v6.0 or later](https://www.mongodb.com/docs/manual/administration/install-community/?operating-system=linux&linux-distribution=red-hat&linux-package=default&search-linux=with-search-linux)
- Ensure it's running (e.g. `mongod`)
- [Tell `fiftyone` about it](FIFTYONE_DATABASE_URI)
