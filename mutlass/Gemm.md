Pipeline pipeline(settings);
using Traits = Mp31WeightOnlyGemm<Half, int8_t, RowStride, WeightStride, WeightStride, RowStride, TileShape, 3, 4, 1>;

Traits::PipelineABState read;

pipeline.consumer_wait(read);
sequence.wait();
const int stage = read.index();


auto write = mutlass::make_mp31_producer_start_state<Pipeline>();
pipeline.producer_acquire(write);
const auto barrier = pipeline.producer_get_barrier_id(write);
const int stage = write.index();