**Dec 19 2018, Kivanc**

Now I am filtering them, even some of them have successful results on benchmarks, they might be of little inspiration to our research for instance; 
PointCNN https://arxiv.org/abs/1801.07791

I recommend one recent idea to check for; 
PointSIFT https://arxiv.org/abs/1807.00652 
We might be wondering why such a fundamental work took that long to be extended to deep learning. Very logical, and it performs significantly better in S3DIS (Stanford) benchmark.

I find some papers which propose simple modification of complicated ideas can be more educational, especially if they are clearly written, such as this: 
https://arxiv.org/abs/1802.01500v1 
In this paper there are plenty elements that we can pay attention, such as, how to incorporate Pointnet in our own framework (the code is clear too), how to design new architectural block units, incorporate GRU RNN network, and finally maybe the least difficult; to variate Pointnet for multi-scale multi-neighbour blocks. I think the whole paper is a good tandem to the very rich Superpoint Graph paper.  

I am surprised by the recent improvements in Scannet benchmark results by recent papers. 
http://kaldir.vc.in.tum.de/scannet_benchmark/  

Huge surpass of SparseConvNet, for instance over Pointnet++, I'd like to read and understand the general idea of this paper, but it seems there are concepts I am not familiar with for the moment.
https://arxiv.org/pdf/1711.10275.pdf 

Just for your information, one very interesting paper I came across that could bring another new dimension to the current research might be of this type; 
3DCNN-DQN-RNN http://openaccess.thecvf.com/content_ICCV_2017/papers/Liu_3DCNN-DQN-RNN_A_Deep_ICCV_2017_paper.pdf 
Deep Reinforcement Learning is a big research field in Artificial Intelligence (AlphaGo for instance), interesting to witness that it makes its entrance into point clouds finally.