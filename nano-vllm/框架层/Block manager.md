page映射、hash计算、prefix cache
分配与释放地址
# Member
blocksize（可以存放 blocksize个token）
hash_to_block id
free block id 
used block id
# Function
can allocate 

allocate
1. 复用已经命中的 prefix block；
2. 从 free_block_ids 中申请剩余的物理 block；
3. 把物理 block id 按顺序放进 seq.block_table。

