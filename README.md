# Hayek Engine


Independent AI inference research focused on throughput, efficient GPU use, and lossless model-package compression.


**Official live results and methodology:** https://hayekengine.netlify.app/benchmarks


## Published results


| Experiment | Hayek measurement | Published reference | Notes |
| --- | ---: | ---: | --- |
| GPT-OSS-20B, full run, 1× H100 | **19,544 output tok/s** | NVIDIA **11,403 tok/s** per H100 | **+71.4%** arithmetic difference; benchmark conditions matched according to the project owner |
| GPT-OSS-20B, steady-state decoding | **32,099 tok/s** | — | Separate phase; excluded from the full-run percentage |
| OpenMath-Nemotron-14B-Kaggle / BF16, 1× H100 | **846.2 aggregate tok/s** | NVIDIA **34.6 average sample tok/s** on 2× H100 | The **346 tok/s** aggregate-equivalent and **+144.6%** comparison are owner-derived; execution methods differ |
| OpenMath model-package compression | **29.56 GB → 19.343 GB** | — | **34.56%** lossless reduction, a separate experiment |


## Read and discuss


- [GPT-OSS-20B benchmark and evaluation questions](https://github.com/HayekEngine/HayekEngine/discussions/1)
- [OpenMath-Nemotron-14B benchmark and compression](https://github.com/HayekEngine/HayekEngine/discussions/2)


The figures above are owner-reported measurements. The [official Hayek Engine site](https://hayekengine.netlify.app/) is the current record when results are updated. Independent technical evaluation is welcome.


For licensing, partnerships, or acquisition inquiries: **ahmed.alhayek011@gmail.com**.


This repository contains public announcements and discussion. Hayek Engine implementation, algorithms, and model weights are not published here.

