## vLLM H200

- Needs `module load cuda/12.4` (Fixes: `ImportError: /REDACTED/micromamba/envs/argonne_vLLM_H200/lib/python3.10/site-packages/torch/lib/../../nvidia/cusparse/lib/libcusparse.so.12: undefined symbol: __nvJitLinkComplete_12_4, version libnvJitLink.so.12`)
- Issues with breaking vLLM changes (`ImportError: cannot import name 'PromptInputs' from 'vllm.inputs'`)
    - Trying to fix this and downgrading vLLM causes another issue (https://github.com/vllm-project/vllm-ascend/issues/2046#issuecomment-3123639101)
    - This is only used for type hinting so it can probably be removed without negative effects
- vLLM APIs very unstable and no pinned version to be found in project (check to be sure); `vllm=="v0.6.1.post2"` works which is the release version available at the time the benchmark code was checked in.

## vLLM A100

These notes relate to the A100 scripts for the vLLM backend here: https://github.com/argonne-lcf/LLM-Inference-Bench/tree/main/vLLM/A100

### Issues

- Job submission scripts need converting from PBS
- Job submission scripts have some irrelevant user paths
- vLLM is not specified as a requirement, and most recent version does not work due to breaking API changes in vLLM. Try vllm==0.6.6 (but need to check side effects of this dep change)
- A HuggingFace account is needed to download some model weights, and in turn some of these are gated meaning that you need to request access in the HF web UI
- There is an open PR against argonne-lcf/LLM-Inference-Bench main (https://github.com/argonne-lcf/LLM-Inference-Bench/pull/3)
- I like to use `uv` (in `pip` compatibility mode: `uv pip install []`) and `micromamba` but there appears to be an open issue around making sure `mamba` sees packages installed using `uv` (https://github.com/mamba-org/mamba/issues/4013) - maybe stick to vanilla conda and pip

### Snippets

#### Job submission script known to work

```bash
#!/bin/bash                                                                                         
#SBATCH -N 1
#SBATCH -c 1
#SBATCH --mem=16G

#SBATCH -p "res-gpu-small"
#SBATCH --gres=gpu:ampere:1

#SBATCH --qos="debug"
#SBATCH -t 00-00:30:00
source /etc/profile

eval "$(micromamba shell hook --shell bash)"
micromamba activate argonne_vLLM_A100

export TMPDIR="/tmp"
export RAY_TMPDIR='/tmp'
export HF_TOKEN=

model_name="meta-llama/Meta-Llama-3-8B"

for tensor_parallel in 1; do
    for precision in "float16"; do
        for batch_size in 16; do
            for input_output_length in 128; do
                python3 benchmark_throughput.py --model=$model_name --tensor-parallel-size=$tensor_parallel --input-len=$input_output_length --output-len=$input_output_length --batch-size=$batch_size --dtype=$precision
            done
        done
    done
done
```