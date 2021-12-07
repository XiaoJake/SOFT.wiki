https://mp.weixin.qq.com/s?__biz=MzU4NTY4Mzg1Mw==&mid=2247516177&idx=2&sn=8ca2cf6c0db1fca392617aa176c01919&chksm=fd8406f3caf38fe56c4b779d8e34c2d11cb7fde09a72aa25106403e01b736cda4d9cc41bd863&mpshare=1&scene=1&srcid=1202jmtTseX4xNWXNc597D0K&sharer_sharetime=1638438204682&sharer_shareid=040ce859203a3ad6dcf8281210787564&version=3.1.20.6008&platform=win#rd

Transformer 模型存在一个瓶颈，即计算和内存使用的二次复杂度。这是自注意力机制的内在特征：给定一系列 token（例如，单词或图像块）作为输入，自注意力模块通过将一个 token 与所有其他 token 相关联来迭代地学习特征表示。这导致计算（时间）和内存（空间）中 token 序列长度为 n 的二次复杂度 O(n 2 )，因为在推理过程中需要计算和保存 n × n 大小的注意力矩阵。这个问题在视觉中尤为严重：即使空间分辨率适中，在 tokenization 的 2D 图像也会产生比 NLP 中的序列长得多的序列。因此，这种二次复杂性阻止了 ViT 模型以高空间分辨率对图像进行建模，这对于视觉识别任务通常是至关重要的。

为了克服这个障碍，该研究提出了一种新的无 softmax 的自注意力机制，命名为 SOFT，在空间和时间上具有线性复杂度 O(n)。具体来说，SOFT 使用 Gaussian kernel 来定义相似度（self-attention）函数，不需要后续的 softmax 归一化。有了这个 softmax-free 注意力矩阵，该研究进一步引入了一种新的低秩矩阵分解算法来逼近。通过采用 Newton-Raphson 方法可靠地计算矩阵的 Moore-Penrose 逆，理论上可以保证近似的稳健性。

该研究的主要贡献包括：
提出了一种具有线性空间和时间复杂度的新型 softmax-free Transformer；
该研究的注意力矩阵近似是通过一种具有理论保证的新型矩阵分解算法来实现的；
为了评估该方法在视觉识别任务上的性能，该研究使用 SOFT 作为核心自注意力组件设计了一系列具有不同能力的通用骨干架构。大量实验表明，具有线性复杂性（图 1b），SOFT 模型可以将更长的图像 token 序列作为输入。因此，在模型大小相同的情况下，SOFT 在准确度 / 复杂度权衡方面优于 ImageNet [9] 分类上最先进的 CNN 和 ViT 变体（图 1a）。