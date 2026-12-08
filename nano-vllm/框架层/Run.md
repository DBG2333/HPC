# Function
KV cache初始化

# Progress
  
ModelRunner.__init__()

申请KV cache空间

把调度器里的 Sequence 对象，转换成 GPU 模型和 KV Cache 内核需要的张量。

## prefill 过程

 准备好要计算的index（start=end index of cache length =seq length）

变长序列边界: Query/Key
例1 ：length Q_1=3 length Q_2=2   cu_seqlens_q = [0, 3, 5]
key同理，但是K存在prefix cache，所以Q和K不一定等长
例2:  length Q_1=3 lengthQ_2=2 ，其中length Q_1=2有cache
cu_seqlens_q = [0, 1, 3]
cu_seqlens_k = [0, 3, 5]
因为旧前缀的输出已经计算过了，旧 token 的 Q 没有必要再次计算；但新 token 仍然需要查询旧 token 的 K/V，
所以当检测到：cu_seqlens_k[-1] > cu_seqlens_q[-1]，就说明存在 prefix cache，于是准备 block_tables。

写入新 K/V：slot_mapping
读取历史 K/V：block_tables

block_tables 是逻辑 block 到物理 block 的映射表
例如：

seq.block_table = [5, 9]

表示：

逻辑 block 0 -> 物理 block 5
逻辑 block 1 -> 物理 block 9



# Function

## allocate_kv_cache
self.kv_cache = torch.empty(2, hf_config.num_hidden_layers, config.num_kvcache_blocks, self.block_size, num_kv_heads, head_dim)
# prepare_prefill



# prepare_decode

# prepare_block_tables
逻辑地址和物理地址的映射

# prepare_sample


# capture_cudagraph
