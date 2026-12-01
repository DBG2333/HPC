### 1 加载模型文件
``` python
parser = argparse.ArgumentParser(description=__doc__)

parser.add_argument(

"--model", type=Path,

default=WORKSPACE / "models" / "Qwen3-0.6B",

)
```
### 2 Tokenlization
