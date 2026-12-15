Pipeline pipeline(settings);


using Traits = Mp31WeightOnlyGemm<Half, int8_t, RowStride, WeightStride, WeightStride, RowStride, TileShape, 3, 4, 1>;
Traits::PipelineABState read;