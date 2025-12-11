- Good starting point:
  - https://gitlab.com/vgg/wise/wise/-/blob/wise2/docs/Install.md
- Make sure ffmpeg module is not loaded
- Use `micromamba` to install environment from spec in repo root (this should also pull in `pip` dependencies from `requirements.txt`
  - The below assumes the environment is called `wise`
- There is a commented-out line in the `requirements.txt` for `msclap`, which will need installing (this makes the below error go away)

```python
  Traceback (most recent call last):
    File "/home3/rjbc76/scratch/wise-2.1.0/extract-features.py", line 17, in <module>
      from src.feature.feature_extractor_factory import FeatureExtractorFactory
    File "/home3/rjbc76/scratch/wise-2.1.0/src/feature/feature_extractor_factory.py", line 2, in <module>
      from .microsoft_clap import MicrosoftClap
    File "/home3/rjbc76/scratch/wise-2.1.0/src/feature/microsoft_clap.py", line 1, in <module>
      from msclap import CLAP
  ModuleNotFoundError: No module named 'msclap'
```

## Sample SLURM submission scripts (for NCC)

These align to the User Guide here: https://gitlab.com/vgg/wise/wise/-/blob/wise2/docs/UserGuide.md

Assumes the data is at `~/data/my_dataset` and the project will be at `~/wise-projects/my_dataset_project`

### `q_extract_features.sh`

```bash
#!/bin/bash

#SBATCH -N 1
#SBATCH -c 1

#SBATCH --mem=16G
#SBATCH -p "res-gpu-small"
#SBATCH --gres=gpu:ampere:1

#SBATCH -t 00-01:30:00
source /etc/profile

echo "[q_extract_features.sh] Activating micromamba env..."
eval "$(micromamba shell hook --shell bash)"

micromamba activate wise

python3 extract-features.py ~/data/my_dataset/ --project-dir ~/wise-projects/my_dataset_project/
```

### `q_create_index.sh`

```bash
#!/bin/bash
#SBATCH -N 1
#SBATCH -c 1

#SBATCH --mem=4G
#SBATCH -p "cpu"                                                                                                                
#SBATCH -t 00-01:30:00
source /etc/profile
echo "[q_create_index.sh] Activating micromamba env..."
eval "$(micromamba shell hook --shell bash)"

micromamba activate wise

python3 create-index.py --project-dir ~/wise-projects/computer-chronicles/
```

### `q_serve.sh`

- You also need to do a tunnel or other work to actually reach the compute node that is serving the application
- It is not clear what the minimum hardware requirements are for the server

```bash
#!/bin/bash

#SBATCH -N 1
#SBATCH -c 4

#SBATCH --mem=16G
#SBATCH -p "cpu"

#SBATCH -t 00-01:30:00
source /etc/profile

echo "[q_serve.sh] Activating micromamba env..."
eval "$(micromamba shell hook --shell bash)"

micromamba activate wise

python3 serve.py --project-dir ~/wise-projects/my_dataset_project/
```