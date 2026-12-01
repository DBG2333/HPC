### 1 加载模型文件与问题
模型path以及参数
``` python
parser = argparse.ArgumentParser(description=__doc__)

parser.add_argument(

"--model", type=Path,

default=WORKSPACE / "models" / "Qwen3-0.6B",

)
```

问题（自然语言）：
```
questions = args.prompt or ["请用三句话解释什么是 KV Cache。"]
```

### 2 Tokenlization与Prompt
tokenizer在每个模型下是不一样的，要根据模型选
``` python
tokenizer = AutoTokenizer.from_pretrained(str(model_path), local_files_only=True)
```
把自然语言通过tokenizer翻译成向量
``` python
prompts = [

tokenizer.apply_chat_template(

[{"role": "user", "content": question}],

tokenize=True,

add_generation_prompt=True,

enable_thinking=False,

)

for question in questions

]
```

### 4 启动服务(LLM engine)
具体见[[Engine]]，启动要包括最大上下文，调度器同时运行的最大处理prompt数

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
### 5 得到推理结果
```python 
outputs = llm.generate(

prompts,

SamplingParams(temperature=0.7, max_tokens=args.max_tokens),

)
```