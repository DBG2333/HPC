# Function
KV cache初始化

# Progress
  
ModelRunner.__init__()

申请KV cache空间

# Function

## allocate_kv_cache
self.kv_cache = torch.empty(2, hf_config.num_hidden_layers, config.num_kvcache_blocks, self.block_size, num_kv_heads, head_dim)

