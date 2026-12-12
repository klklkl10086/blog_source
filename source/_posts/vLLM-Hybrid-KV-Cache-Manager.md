---
title: vLLM Hybrid KV Cache Manager
tags:
  - ["vLLM"]
categories:
  - ["AI Infra"]
mathjax: false
date: 2026-12-12 19:19:30
description:
typora-root-url: ./vLLM-Hybrid-KV-Cache-Manager
---

[Hybrid KV Cache Manage](https://docs.vllm.ai/en/v0.11.2/design/hybrid_kv_cache_manager)

> **Hybrid KV Cache Manager 的核心目标是：使用统一的物理内存池，为不同类型的 Attention Layer 分配不同数量的 KV Cache Block，同时保证缓存复用和显存管理的正确性。**



| Attention 类型          | KV Cache 需求              |
| ----------------------- | -------------------------- |
| Full Attention          | 全部历史 Token             |
| Sliding Window          | 最近W个 Token              |
| Local Chunked Attention | 与局部块及其上下文需求有关 |
| Mamba                   | 状态空间模型的状态缓存     |

| 模型      | 混合结构              |
| --------- | --------------------- |
| Gemma 2/3 | Sliding Window + Full |
| GPT-OSS   | Sliding Window + Full |
| Llama 4   | Local Chunked + Full  |
| Jamba     | Mamba + Full          |
| Bamba     | Mamba + Full          |

## Definitions

```python
一个逻辑 Block 的概念形状:
[num_layers, 2, block_size, num_kv_heads, head_size]
```

![image-20261212195459339](image-20261212195459339.png)

- **kv_hidden_size**:表示单个 Layer 保存一个 Token 的 KV Cache 所需要的字节数。

- **block_size**:表示一个 Block 能够存储多少个 Token。

- **page_size**:描述逻辑block物理显存大小
  $$
  page\_size = num\_layers \times block\_size \times kv\_hidden\_size
  $$
  其中 `num_layers` 不是模型总层数，而是当前分组中**一个逻辑 Block 所代表的 Layer 数量**。

## Allocation

### 统一内存池

所有 Attention Layer 共用一个物理内存池，但根据 Attention 类型，为不同 Layer 分配不同数量的 Block。

vLLM 希望所有 KV Cache Group 使用**相同大小的物理 Page**。这样可以统一管理显存，避免不同类型的 KV Cache 使用不同尺寸的物理内存块。



### Case1:简单模型

模型结构：

- 1 个 Full Attention Layer。
- 3 个 Sliding Window Attention Layer。
- 所有 Layer 的 `kv_hidden_size` 相同。

假设：

```
block_size = 16
sliding_window_size = 32
request_length = 112
```

那么 Full Attention 需要：
$$
N_{full}=\lceil112/16\rceil=7
$$
每个 Sliding Window Layer 需要：
$$
N_{sw}=\lceil32/16\rceil=2
$$
 这里采用的是最直接的分配方式：**每个 Layer 独立分配。**

但是，如果模型有几十个 Layer，**逐层分配会产生大量分配操作**。因此需要进一步优化。

### Case 2：kv_hidden_size相同，而且Layer存在规律性排列

> BlockPool 管理的并不是某一层的 Block，而是**组内所有 Layer 对应的缓存空间**

假设模型有：

- 10 个 Full Attention Layer。
- 20 个 Sliding Window Attention Layer。

```
block_size = 16
sliding_window_size = 32
request_length = 112
```

结构如下：

```
Full Attention：
F0 F1 F2 F3 F4 F5 F6 F7 F8 F9

Sliding Window：
S0 S1 S2 S3 S4 S5 S6 S7 S8 S9
S10 S11 S12 S13 S14 S15 S16 S17 S18 S19
```



如果继续逐层分配：

- Full Attention 需要调用分配器 10 次。
- Sliding Window 需要调用分配器 20 次。

总共 30 次分配操作。

vLLM 的优化方法是：**将具有相同 Attention 类型、相同 KV Cache 需求的 Layer 分组，让同一组 Layer 共享相同的Block ID。**

**第一步：进行分组**

因为 Full 和 SW 的 Layer 数量比例是：
$$
Full:SW=10:20=1:2
$$
因此可以划分为三个 Group：

![image-20261212194830500](image-20261212194830500.png)

**第二步：计算每个 Group 的 Block 数量**

| Group   | Layer 数量 | Block 数量 |
| ------- | ---------- | ---------- |
| Group 0 | 10         | 7          |
| Group 1 | 10         | 2          |
| Group 2 | 10         | 2          |

**第三步：为什么相同 Group 内可以共享 Block ID？**

因为同一个 Group 内的 Layer 具有相同的 Attention 类型和 KV Cache 需求。

例如 Group 0：

```
F0 -> Block IDs [0,1,2,3,4,5,6]
F1 -> Block IDs [0,1,2,3,4,5,6]
F2 -> Block IDs [0,1,2,3,4,5,6]
...
F9 -> Block IDs [0,1,2,3,4,5,6]
```

这里的共享不是说 F0 和 F1 使用相同的 K、V 数值。

而是说：**它们在各自的 KV Cache Tensor 中，使用相同的逻辑 Block ID。**

F0 的 Block 0 和 F1 的 Block 0 是不同的数据，只是它们的逻辑索引相同。

因此，**同一 Group 只需要进行一次逻辑 Block 分配，就能为组内多个 Layer 提供相应的缓存位置。**



**第四步：为什么 Page Size 相同？**

每个 Group 包含 10 个 Layer。

因此：
$$
PageSize=10\times16\times kv\_hidden\_size
$$
三个 Group 的 Page Size 完全相同：
$$
PageSize_0=PageSize_1=PageSize_2
$$
这样就可以使用统一的物理内存池。

![image-20261212195012659](image-20261212195012659.png)

**相比逐层独立分配的 50 个 Layer-Block 位置，减少了分配单元的管理数量。**

注意：这里优化的是 Block 分配与管理方式，不是将模型的 KV Cache 数据量减少为原来的 11/50。每个逻辑 Block 仍然包含组内所有 Layer 对应的数据。

![image-20261212195743132](image-20261212195743132.png)

即,对一个Group一次分配block实际上分配的是二维结构

### Case 3：kv_hidden_size 相同，但是 Layer 数量比例不规则

并不是所有模型都类似Case2这么规整,存在layer数量比例不规则的情况

以 Gemma-3-27B 为例：

```
Full Attention：10 层
Sliding Window：52 层
```

如果仍然使用前面的比例分组方式：
$$
 GCD(10,52)=2
$$
就会形成：

- 5 个 Full Group，每组 2 层。
- 26 个 SW Group，每组 2 层。

Group 数量太多，管理成本增加。

**vLLM 的解决方案：使用最小 Layer 数量作为分组大小**


$$
group\_size=\min(10,52)=10
$$
 

于是：

| Group | Full Layer | SW Layer | Padding |
| ----- | ---------- | -------- | ------- |
| 0     | 10         | 0        | 0       |
| 1     | 0          | 10       | 0       |
| 2     | 0          | 10       | 0       |
| 3     | 0          | 10       | 0       |
| 4     | 0          | 10       | 0       |
| 5     | 0          | 10       | 0       |
| 6     | 0          | 2        | **8**   |

![image-20261212200615682](image-20261212200615682.png)

为了保证所有 Group 的 Page Size 必须相同,因此必须对Group6进行padding,代价是产生一定的内存浪费。

如果最后一个 Group 只有两个 Layer，那么它的 Page Size 就会变成：


$$
2\times block\_size\times kv\_hidden\_size
$$
而其他 Group 是：
$$
10\times block\_size\times kv\_hidden\_size
$$
两者不相等。

### Case 4：不同 kv_hidden_size，主要针对 Hybrid Mamba

前面三个 Case 都假设：

```
kv_hidden_size_full == kv_hidden_size_sw
```

但 Mamba 和 Attention 的缓存结构不同。

标准 Attention 保存 K、V。

Mamba 则保存 SSM 状态等信息，其每个 Token 对应的状态存储量可能比普通 Attention 的 KV Cache 大很多。

例如：

```
Attention Layer：
每个 Token 的 KV Cache = K_att

Mamba Layer：
每个 Token 的 State = S_mamba
```

假设：
$$
S_{mamba}\gg K_{att}
$$
此时，即使两种 Layer 的 `block_size` 相同，Block 的物理大小也不同。

这会破坏统一 Page Size 的设计。

**v0.11.2 文档给出的解决方案**

第一步：增加 Attention Layer 的 Block Size。

直到：
$$
block\_size\times kv\_hidden\_size_{att} \geq state\_size
$$
第二步：将 Mamba 的 State Padding 到相同大小。

第三步：使用 Case 3 的分组策略。

这样就能让 Mamba 和 Attention 的缓存使用统一大小的 Page。

**这种方案的问题**

Attention 的 Block Size 可能变得非常大。

原文指出，某些情况下甚至可能超过 400。

这意味着：

- 单个 Attention Block 变大。
- 内部未充分利用的空间可能增加。
- Prefix Cache 的粒度变粗。
- 内存分配的灵活性降低。

原文还提出了另一种方案：
$$
 block\_size\times kv\_hidden\_size_{att} \times num\_attn\_layers \geq state\_size_{mamba}
$$
通过利用多个 Attention Layer 的容量来协调 Mamba 的状态空间。

但文档明确指出，这种 Padding 策略当时仍在开发中



### Case 5：KV Sharing

KV Sharing 和 Prefix Caching 都是在复用 KV Cache，但**共享的维度不同**。

- KV Sharing：不同 Layer 之间共享 KV Cache。
- Prefix Caching：不同 Request 之间共享相同前缀的 KV Cache。

假设：

```
Layer 0：自己计算 KV Cache
Layer 1：自己计算 KV Cache
Layer 2：复用 Layer 0 的 KV Cache
Layer 3：自己计算 KV Cache
```

Layer 2 不需要独立分配 KV Cache。

因为它直接使用 Layer 0的缓存。

vLLM 的处理方式是：

1. KVCacheManager 忽略需要共享其他 Layer KV 的 Layer。
2. 只为真正需要独立缓存的 Layer 分配空间。
3. Model Runner 将分配结果应用到 KV Sharing Layer。

## Prefix Caching：混合模型如何实现前缀缓存？
