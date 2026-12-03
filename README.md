# Marcelo Cavazos

I’m an Engineering Research Associate and M.S. Computer Science student at the University of Texas Rio Grande Valley, specializing in GPU-accelerated machine learning systems. My railway inspection work starts at the sensor: I integrate cameras, encoders, and Linux acquisition systems, then use field measurements to determine what the resulting images can support.

## Technical focus

| Area | Experience and interests |
| --- | --- |
| GPU computing | Applied CUDA streams and CUDA Graphs in inference experiments. Current interests include C++/CUDA kernel development, GPU memory management, and parallel algorithms. |
| Inference engineering | Benchmarked TensorRT FP16 inference on NVIDIA GPUs, with an emphasis on p95 request latency. Interested in ONNX Runtime and latency–throughput tradeoffs. |
| Applied machine learning | Use Python and PyTorch for defect segmentation, validation, and controlled comparisons of accuracy and inference cost. |
| Systems engineering | Integrate cameras, motion encoders, and illumination with Linux data acquisition and storage. Validate the system in laboratory and field tests. |

## Selected projects

### Adaptive-resolution steel defect segmentation

In a graduate team project, we used a low-resolution model to scan each steel strip and ran a high-resolution model on at most one selected crop. We assessed routing coverage and mask quality separately because a correctly routed crop could still worsen the final mask.

In warm, batch-one TensorRT FP16 tests on an RTX 4070, the selective model reached **1.507 ms p95** versus **1.930 ms** for the full-resolution baseline at **73.16% and 72.76% Dice**, respectively, on 384 validation strips. These figures come from the final team report for that test setup.

[TensorRT benchmark and replay code](https://github.com/Venom-Ocelot/adaptive-resolution-steel-defect-segmentation/tree/master/benchmark) · [Project code and initial experiments](https://github.com/Venom-Ocelot/adaptive-resolution-steel-defect-segmentation)

### Motion-synchronized imaging for rail anchor inspection

A wheel encoder triggers a line-scan camera as the inspection platform moves. We found that encoder counts were outpacing saved image rows during field tests, so we changed the trigger divider and checked the recorded row count against a known track distance. Two passes at 5 and 10 mph yielded a provisional average of **0.634 mm per saved row** over the same 8.19 m interval. The result characterizes that interval and gives us a starting point for checking local geometry before measuring anchor-to-tie gaps from images.

### Linux data acquisition for railroad bearing tests

A laboratory system collects wired and wireless measurements across five bearing test rigs. Each Linux test station logs data locally and synchronizes it to a central database. A desktop interface and a headless mode let operators use the same acquisition system for interactive and unattended runs.

### CUDA kernel practice with TensorTonic

I implemented C++/CUDA kernels for matrix transpose, 1D and 2D convolution, and activations including GELU. The exercises cover two-dimensional launch grids, row-major indexing, and bounds checks.

[CUDA exercise implementations](https://github.com/Venom-Ocelot/TensorTonic-Solutions)

## Research and publications

- **Railway track inspection with computer vision** · M.S. thesis in progress. My research investigates how to acquire and calibrate imagery for assessing rail anchor conditions. [UTRGV thesis supervision listing](https://faculty.utrgv.edu/constantine.tarawneh/resume.pdf#page=20)
- **Linux-Based DAQ System for Testing Railroad Bearings in a Laboratory Setting** · Marcelo Cavazos and Rogelio Salinas, Joint Rail Conference, 2024. [Published poster abstract](https://event.asme.org/Events/media/library/resources/jrc/JRC-2024-Student-Poster-Abstracts.pdf#page=5)

## Résumé

[Download my one-page résumé (PDF)](Marcelo-Cavazos-Resume.pdf)
