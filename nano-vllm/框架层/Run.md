# Function
KV cache初始化

# Progress
  
ModelRunner.__init__()

申请KV cache空间

把调度器里的 Sequence 对象，转换成 GPU 模型和 KV Cache 内核需要的张量。

## prefill 过程
 准备好要计算的index（start=end index of cache length =seq length）
变长序列边界:
page 映射
prefix cache

# Function

## allocate_kv_cache
self.kv_cache = torch.empty(2, hf_config.num_hidden_layers, config.num_kvcache_blocks, self.block_size, num_kv_heads, head_dim)
# prepare_prefill



# prepare_decode

# prepare_block_tables

# prepare_sample


# capture_cudagraph
