`fiftyone` requires Python <= 3.12

`uv` is a fast Python packaging tool. You can read [how to install it on the official website](https://docs.astral.sh/uv/getting-started/installation/).

You don't have to use `uv`; if you are happy creating virtual environments using e.g. `conda`/`mamba` etc. or pure Python, you can use the equivalent commands.

## Docker (advanced)

If you already have Docker (or Podman) running well on your system, you will probably get a working `fiftyone` environment quicker if you [use the official Docker image linked and described here](https://hub.docker.com/r/voxel51/fiftyone).

## Linux or macOS

### Installing

```bash
uv venv fiftyone --python 3.12 --seed # creates a new virtual environment with python 3.12 and pip
source fiftyone/bin/activate
uv pip install fiftyone # equivalent to pip install
uv pip install torch torchvision
uv pip install tensorflow tensorflow-datasets
uv pip install ultralytics
uv pip install umap-learn
uv pip install pdf2image
uv pip install "accelerate>=0.26.0"
uv pip install "transformers<=4.49.0" huggingface_hub
fiftyone plugins download https://github.com/voxel51/fiftyone-plugins --plugin-names @voxel51/utils @voxel51/io @voxel51/brain @voxel51/zoo @voxel51/indexes @voxel51/delegated @voxel51/plugins
fiftyone plugins download https://github.com/eamonnbell-dur/pdf-loader # patched to allow for loading folders of PDFs
fiftyone plugins download https://github.com/jacobmarks/keyword-search-plugin
fiftyone plugins download https://github.com/ehofesmann/edit_label_attributes
fiftyone plugins download https://github.com/eamonnbell-dur/fiftyone-huggingface-plugins # patched to allow arbitrary models from Hugging Face
```

#### For Linux (Debian, Ubuntu)

```
apt install poppler-utils # this may be different for you depending on your distro; what is needed is a package providing `pdftoppm` and `pdftocairo`
```

#### For macOS

```
brew install poppler # this may be different for you depending on your distro; what is needed is a package providing `pdftoppm` and `pdftocairo`
```

### Dependency on `mongodb`

`fiftyone` depends on a working installation of mongoDB. It will first try to use a built-in distribution of mongoDB that comes with the Python package. But this can go wrong, so it may be necessary to:

- [Install mongoDB v6.0 or later](https://www.mongodb.com/docs/manual/administration/install-community/?operating-system=linux&linux-distribution=red-hat&linux-package=default&search-linux=with-search-linux)
- Ensure it's running (e.g. `mongod`)
- [Tell `fiftyone` about it](https://docs.voxel51.com/user_guide/config.html#configuring-a-mongodb-connection)
  - A common value for the `FIFTYONE_DATABASE_URI` is `mongodb://127.0.0.1:27017`.

#### Optional extra steps (moondream2 VLM)

```bash
uv pip install "pyvips[binary]"
fiftyone plugins download https://github.com/harpreetsahota204/moondream2-plugin
```

It may also be necessary to do:

```bash
apt install imagemagick libvips # dependency for moondream2-plugin
```
or the macOS equivalent.

### Running

In one terminal window, run:

```
export FIFTYONE_ALLOW_LEGACY_ORCHESTRATORS=true
fiftyone delegated launch
```


In a second terminal window, activate the virtual environment that you installed earlier. Now run:

```
export FIFTYONE_ALLOW_LEGACY_ORCHESTRATORS=true
fiftyone app launch
```
 
Please note that if you are using an external mongoDB instance (i.e. you set a value for `FIFTYONE_DATABASE_URI`), you will also have to export that too.

