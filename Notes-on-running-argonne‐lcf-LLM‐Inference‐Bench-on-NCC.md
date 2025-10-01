These notes relate to the A100 scripts for the vLLM backend here: https://github.com/argonne-lcf/LLM-Inference-Bench/tree/main/vLLM/A100

## Issues

- Job submission scripts need converting from PBS
- Job submission scripts have some irrelevant user paths
- vLLM is not specified as a requirement, and most recent version does not work due to breaking API changes in vLLM. Try vllm==0.6.6 (but need to check side effects of this dep change)
- vLLM version pinned is not compatible with some of the inference codes (hard to say the issue but downgrading to 
- A HuggingFace account is needed to download some model weights, and in turn some of these are gated meaning that you need to request access in the HF web UI
- There is an open PR against argonne-lcf/LLM-Inference-Bench main (https://github.com/argonne-lcf/LLM-Inference-Bench/pull/3)