# The loom-side box: what your model must fit into

The mill will fix a small computer next to each loom. It has one slow processor core, no graphics card and no internet. It looks at 60 patches every second.

| Limit | Value |
| --- | --- |
| Model file | 60 KB or less |
| Time for one patch on one processor thread, measured on your own laptop | 2 milliseconds or less (the box is about 5 times slower) |
| Allowed to install | numpy and one small runtime (onnxruntime or tflite-runtime). No PyTorch or TensorFlow on the box |
| Holes found | 95% or more |
| Other defects found (average of the three) | 88% or more |
| False alarms | 4% or less of good patches |

A hole tears the whole roll if the loom runs on, so missing a hole costs about 40 times more than a false alarm. If you cannot meet every limit, say which one you would give up and why.
