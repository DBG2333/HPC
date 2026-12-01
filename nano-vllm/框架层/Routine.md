### 1 加载模型文件与问题
``` python
parser = argparse.ArgumentParser(description=__doc__)

parser.add_argument(

"--model", type=Path,

default=WORKSPACE / "models" / "Qwen3-0.6B",

)
```

问题（自然语言）：

### 

### 2 Tokenlization
``` python
tokenizer = AutoTokenizer.from_pretrained(str(model_path), local_files_only=True)
```
### 3 加载Prompt



### 4 启动服务(LLM engine)
具体见[[Engine]]，启动要包括参数
``` python
llm = LLM(

str(model_path),

tensor_parallel_size=1,

enforce_eager=True,

max_model_len=max_model_len,

max_num_seqs=2,

max_num_batched_tokens=2048,

gpu_memory_utilization=0.8,

)
```