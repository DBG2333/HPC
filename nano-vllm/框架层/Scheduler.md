管理seq的调度，

## member
deque waiting （prefill 的队列）
deque runing   （decode 队列）

# Function
# 构造函数

Prefill 过程
 1.  不存在 prefix，调用block_manager.can_allocate通过输入的seq生成 block table
 2. 存在 prefix，

decode过程
while not self.block_manager.can_append(seq):
    ...
self.block_manager.may_append(seq)

may_append() 只有在序列即将跨入新的 block 时，才申请一个新物理 block：
