Each benchmark configuration in Stopwatch needs to have a class that defines the server it will run on.
If you try to change parameters outside of the defaults that we run with, such as by using a custom [region](https://modal.com/docs/guide/region-selection) or [GPU type](https://modal.com/docs/guide/gpu), you may see an error such as the following one:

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
The name of the class may be whatever you want, and you may change various things about the server (e.g. CPU cores, memory) by passing additional parameters to `vllm_cls`, which are documented below.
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

The unsupported configuration error should then go away.

## Image

You may change the `image` parameter to define a custom image.
This is useful if you would like to benchmark a specific version of vLLM, SGLang, or TensorRT-LLM.
For example, you may set the version of vLLM to `v0.8.5.post1` as follows:

```python
@vllm_cls(image=vllm_image_factory("v0.8.5.post1"), gpu="H100!", region="us-chicago-1")
class vLLM_CUSTOM(vLLMBase):
    model: str = modal.parameter()
    caller_id: str = modal.parameter(default="")
    server_config: str = modal.parameter(default="{}")
```

You may set the version of SGLang by selecting one of their [Docker tags](https://hub.docker.com/r/lmsysorg/sglang/tags) (make sure to pick the one with the most recent CUDA version) and adding the following code to `sglang_runner.py`:

```python
@sglang_cls(image=sglang_image_factory("v0.3.6.post3-cu124"), gpu="H100!", region="us-chicago-1")
class SGLang_CUSTOM(vLLMBase):
    model: str = modal.parameter()
    caller_id: str = modal.parameter(default="")
    server_config: str = modal.parameter(default="{}")
```

And you may set the version of TensorRT-LLM by selecting a version from PyPI and adding the following code to `tensorrt_llm_runner.py`:

```python
@tensorrt_llm_cls(image=sglang_image_factory("v0.3.6.post3-cu124"), gpu="H100!", region="us-chicago-1")
class SGLang_CUSTOM(vLLMBase):
    model: str = modal.parameter()
    caller_id: str = modal.parameter(default="")
    server_config: str = modal.parameter(default="{}")
```

As we did earlier, make sure to add your new classes to the class lookup table at the bottom of each of these files.

## Other parameters

The following parameters may also be passed to `vllm_cls`, `sglang_cls`, or `tensorrt_llm_cls` to change things about your LLM server's container:

|   Key    |                                                    Description                                                     | Default        |
| :------: | :----------------------------------------------------------------------------------------------------------------: | -------------- |
|  `cpu`   |                                                Number of CPU cores                                                 | 4              |
| `memory` |                                            Server memory, in megabytes                                             | 4096           |
|  `gpu`   |                                           GPU(s) attached to your server                                           | `H100!`        |
| `region` | Region your server will run in (see [Region Pinning](https://github.com/modal-labs/stopwatch/wiki/Region-Pinning)) | `us-chicago-1` |
