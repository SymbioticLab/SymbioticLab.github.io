---
title: Research
date: 2022-09-10 14:17:52
excerpt: "SymbioticLab research themes"
---

SymbioticLab focuses on *large-scale data systems* that can yield order-of-magnitude performance and efficiency improvements.
We tailor existing Big Data and AI/ML applications and design new ones to best leverage their underlying infrastructure.
This boils down to three operating regimes: single-microsecond latency *within a rack*, single-millisecond latency *within a datacenter*, and hundreds-of-milliseconds latency *across the world*.

![Overview](/assets/latency-domains.png)

Across these operating regimes, our research falls into one of the following overarching themes or combinations thereof.

## [Systems + AI](/publications/#/topic:Systems%20+%20AI)
We build systems that make training and serving modern AI models efficient at scale.
As models grow larger and increasingly multimodal, their heterogeneous components and inputs break the assumptions behind existing infrastructure.
Our recent focus is on distributed training of multimodal models and on serving systems for generative workloads ranging from any-to-any multimodal models to image generation.
We also have a long line of work on GPU resource management, including cluster scheduling and resource sharing for training, inference, and hyperparameter tuning.
Major projects include [Cornserve](https://cornserve.ai), [Cornstarch](https://github.com/cornstarch-org/Cornstarch), [Salus](https://github.com/SymbioticLab/Salus), and [Tiresias](https://github.com/SymbioticLab/Tiresias).

## [Energy-Efficient Systems](/publications/#/topic:Energy-Efficient%20Systems)
Energy and power have become central bottlenecks for computing with the rise of AI.
While the hardware community has invested considerable effort in energy optimizations, similar efforts on the software side are significantly lacking.
[The ML.ENERGY initiative](https://ml.energy) measures, explains, and optimizes the energy consumption of AI training and inference from software, and extends to coordinating AI datacenters with the power grid.
Major projects include [Zeus](https://ml.energy/zeus), the first GPU energy-vs-performance tradeoff optimizer for DNN training, and [the ML.ENERGY Leaderboard](https://ml.energy/leaderboard).

## [Agentic AI](/publications/#/topic:Agentic%20AI)
AI agents are moving from answering questions to carrying out long-running, multi-step tasks on their own.
We build more capable and efficient agents, along with the systems to support them, for using computers, navigating the web, and automating reasoning and discovery.
We also study how agents can reuse skills across tasks, websites, and robot embodiments, and how to rigorously evaluate them.
Major projects include [Branch-and-Browse](https://github.com/SymbioticLab/Branch-and-Browse) and [ASPIRE](https://research.nvidia.com/labs/gear/aspire/).

## [Disaggregation](/publications/#/topic:Disaggregation)
Modern datacenters often overprovision application memory to avoid performance cliffs, leading to 50% underutilization on average.
Our research addresses this fundamental problem via practical memory disaggregation, whereby an application can leverage both local and remote memory by leveraging high-speed networks, and more recently with emerging CXL technology.
We are building systems that can ensure a disaggregated system with 100s of nanoseconds latency.
We are generally interested in disaggregating all resources for fully utilized datacenters.
Major projects include [Infiniswap](https://infiniswap.github.io/), the first practical memory disaggregation software, and [TPP](https://arxiv.org/abs/2206.02878).

## [Wide-Area Computing](/publications/#/topic:Wide-Area%20Computing)
Most data is generated outside cloud datacenters.
Collecting voluminous remote data to a central location not only presents a bandwidth and storage problem but increasingly is likely to violate privacy regulations such as General Data Protection Regulation (GDPR).
In these settings, data systems must minimize communication instead.
We are developing systems, algorithms, and benchmarks to analyze data distributed across multiple cloud datacenters and end-user devices to enable geo-distributed/federated learning and analytics.
Major projects include [FedScale](https://fedscale.ai/), the largest benchmark and a scalable and extensible platform for federated learning.

## [Datacenter Networking](/publications/#/topic:Datacenter%20Networking)
We also work on network resource management schemes to isolate Big Data and AI systems at the edge and inside the datacenter network.
Our recent focus has primarily been on emerging networking technologies such as low-latency RDMA-enabled networks, programmable switches, and SmartNICs.
We are also interested in improving the existing networking infrastructure such as improving QoS for low-latency RPCs in datacenters.
Major projects include [Aequitas](https://github.com/SymbioticLab/Aequitas) and [Justitia](https://github.com/SymbioticLab/Justitia).

## [Big Data Systems](/publications/#/topic:Big%20Data%20Systems)
In the recent past, we worked on designing and improving big data systems via new algorithms for resource scheduling, caching data in memory, and dynamic query planning to improve resource efficiency, application performance, and fairness.
