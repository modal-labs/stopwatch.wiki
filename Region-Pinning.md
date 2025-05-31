Stopwatch pins all benchmarks to specific regions in order to improve the reliability of its results.
When writing a config, this may be defined with the `region` key, as it is in the config below:

```yaml
id: llama3
base_config:
  model: meta-llama/Llama-3.1-8B-Instruct
  region: us-chicago-1
  llm_server_type: vllm
  data: prompt_tokens=1024,output_tokens=128
  gpu: H100
```

This will pin both the client (making requests) and the server (running vLLM) to `us-chicago-1`.
If you wish to pin the client and server to separate regions, you may do so as follows:

```yaml
id: llama3
base_config:
  model: meta-llama/Llama-3.1-8B-Instruct
  client_region: us-ashburn-1
  server_region: us-chicago-1
  llm_server_type: vllm
  data: prompt_tokens=1024,output_tokens=128
  gpu: H100
```

## Recommended defaults

When writing your own configs, we recommend pinning your benchmarks to the following regions to take advantage of Modal's increased availability and to run your benchmarks more quickly:

| GPU Type |     Region     |
| :------: | :------------: |
|   A10    | `us-ashburn-1` |
|   B200   | `us-ashburn-1` |
|   H100   | `us-chicago-1` |
|   H200   |   `us-east2`   |
|   L40S   | `us-ashburn-1` |

## Custom regions

Modal supports many regions other than the ones listed above, which are listed [here](https://modal.com/docs/guide/region-selection).
If you try to veer outside of these recommended defaults, you may see an error message such as the following one:

```
ValueError: Unsupported configuration: vllm v0.9.0 H100 us-east-1
```

This error is telling you that there is no class defined that will run vLLM on an H100 GPU in `us-east-1`.
You will need to create this class by adding the following code to `vllm_runner.py` (you can also do this in `sglang_runner.py` and `tensorrt_llm_runner.py` to benchmark those frameworks, or in `run_benchmark.py` to change the client region):

```python
@vllm_cls(gpu="H100!", region="us-east-1")
class vLLM_H100_USEAST1(vLLMBase):
    model: str = modal.parameter()
    caller_id: str = modal.parameter(default="")
    server_config: str = modal.parameter(default="{}")
```

The lines defining `model`, `caller_id`, and `server_config` are necessary.
The name of the class may be whatever you want, and you may change various things about the server (e.g. CPU cores, memory) by passing additional parameters to `vllm_cls`, which are documented here.
Finally, you will need to add this class to the lookup table at the bottom of the file, as follows:

```python
vllm_classes = {
    ...
    "H100": {
        "us-chicago-1": vLLM_H100,
        "us-east-1": vLLM_H100_USEAST1,
    },
    ...
}
```
