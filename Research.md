## Readings

### Paper Summary: Fake News Detection on Social Media using Geometric Deep Learning

[Link to paper](https://arxiv.org/abs/1902.06673)

This paper introduces a novel approach to detecting fake news by leveraging _geometric deep learning techniques_. Unlike traditional methods that rely primarily on textual analysis, the authors propose a model that incorporates news propagation patterns, user activity and social network structures. The motivation behind this approach stems from **the observation that fake and real news exhibit distinct dissemination behaviors on social media** which can be exploited for automatic classification!

The paper argues that content-based fake news detection is inherently limited because it requires an understanding of political and social context (something that current natural language processing models struggle with). More, fake news is often crafted in ways that make it difficult to detect through text analysis alone. However, propagation-based methods which analyze how news spreads through social networks, offer several advantages: language independence and greater resilience to adversarial attacks, as altering the propagation structure of news is significantly harder than modifying its textual content.

To test this, the researchers constructed a dataset of news stories that had been fact-checked by professional organizations such as [Snopes](https://www.snopes.com/) and [PolitiFact](https://www.politifact.com/). The dataset consists of tweets referencing these stories, with associated metadata including user interactions and social network structures. Using this data, they built a geometric deep learning model based on graph convolutional networks (GCNs). This model processes the news dissemination graph where **tweets are treated as nodes** and **social interactions (in this context retweets and follow relationships) define the edges**. 

Experimental results demonstrate that the proposed method is highly effective  achieving an ROC AUC of 92.7% outperforming traditional approaches!! Also, the model proves capable of detecting fake news early in its lifecycle, often within a few hours of its initial spread. This early detection capability is crucial in mitigating the impact of misinformation before it reaches a large audience. Furthermore, the study explores the robustness of the model over time, showing that its predictive power remains strong even when applied to news events that occur months after the training period.

A key finding of the study is that fake news propagates through distinct communities within social networks, often forming "echo chambers" where misinformation circulates among users with similar beliefs. 

The authors conclude that their propagation-based method represents a promising alternative—or complement—to traditional content-based fake news detection. By leveraging geometric deep learning, their model is able to integrate multiple data sources, including user profiles, network structures and spreading patterns into a unified framework. They suggest that future research should explore the model’s generalizability across different languages and social media platforms as well as its resilience to adversarial attacks aimed at manipulating propagation patterns. Additionally, they propose extending the model beyond fake news detection to related tasks such as virality prediction and topic classification.


### Paper Summary: The Graph Neural Network Model

[Link to paper](https://ieeexplore.ieee.org/document/4700287)

This paper introduces a novel neural network framework specifically designed to handle graph-structured data. Traditional neural networks struggle with such data because they are inherently designed for Euclidean spaces where inputs have a fixed structure. However, many real-world problems involve relationships that are best represented as graphs such as molecular structures, social networks, the web... The Graph Neural Network (GNN) model extends existing neural network architectures to process data directly in graph domains, allowing for more efficient learning and inference.

The key idea behind GNN is that each node in a graph has an associated state that represents its information, which is iteratively updated based on its neighbors until a stable representation is reached. This approach allows the model to capture both node-level and graph-level dependencies in a natural way. The paper presents a _supervised learning algorithm_ for training GNNs where the parameters of the model are optimized based on a given dataset of labeled graphs. The authors also ensure that the learning process is computationally efficient by enforcing a contraction mapping property which guarantees the convergence of the state update function.

A significant contribution of the paper is its **generalization over previous methods**. The GNN model extends recursive neural networks, which are limited to acyclic graphs, by allowing the processing of **cyclic, directed, and undirected graphs** without requiring additional preprocessing steps. Moreover, GNNs incorporate a **random walk-based learning mechanism**, which generalizes Markov chain models and enables the model to learn from both local and global graph structures.

To validate the effectiveness of the proposed model, the paper presents experimental results on multiple tasks, including **subgraph matching, molecular classification (Mutagenesis dataset), and web page ranking**. The results demonstrate that GNNs outperform traditional methods in learning graph-based patterns, particularly in cases where relationships between nodes play a crucial role. Notably, in the **Mutagenesis dataset**, GNNs achieve state-of-the-art performance in classifying chemical compounds based on their mutagenic properties. Additionally, in **subgraph matching**, the model shows promising results in identifying substructures within larger graphs, a task relevant to object detection and molecular analysis.

The computational complexity of GNNs is analyzed in depth, showing that while the forward propagation of information is relatively efficient, the learning process can be expensive due to the need for iterative updates. However, the authors introduce optimizations such as **backpropagation through time** and **Jacobian-based updates**, which make the model scalable to large graphs. The experiments confirm that despite higher training costs, GNNs generalize well and require fewer parameters compared to fully connected networks.

Overall, this paper lays the foundation for modern **graph-based deep learning**, influencing subsequent developments in **graph convolutional networks (GCNs)** and **attention-based models for graphs**. By demonstrating the ability of neural networks to operate on **non-Euclidean data**, the work significantly broadens the applicability of deep learning beyond traditional structured datasets.


### Paper Summary: Deep Convolutional Networks on Graph-Structured Data

[Link to paper](https://arxiv.org/abs/1506.05163)

This paper explores how convolutional neural networks (CNNs) can be extended to handle data that is structured as graphs rather than traditional low-dimensional grids like images or audio signals. Traditional CNNs leverage stationarity, locality and compositionality in structured data, like images, where neighboring pixels exhibit strong correlations. However, many real-world datasets including text corpora and biological networks do not adhere to this grid-like structure, making the direct application of standard convolutional networks ineffective.

The authors build upon Spectral Networks, an earlier approach that defines convolutions in the spectral domain using the **Graph Fourier Transform (GFT)**. This method represents graph-structured data using eigenvectors of the graph Laplacian, allowing convolution operations to be performed in the spectral domain. However, the challenge arises when the structure of the underlying graph is unknown, as is the case with many datasets. To address this, the paper introduces a **Graph Estimation Procedure**, which enables learning representations on arbitrary graphs by estimating a similarity matrix that defines the graph structure.

The study investigates two key approaches for constructing the graph structure:  
1. **Unsupervised Graph Estimation** where pairwise similarities between data features are computed using standard statistical measures such as Euclidean distance or correlation, followed by kernel-based transformations like Gaussian diffusion kernels. This method is useful when labeled data is not available.  
2. **Supervised Graph Estimation** where a fully connected neural network is trained to optimize feature similarity based on classification tasks. This method refines the learned graph structure based on task-specific importance, enabling the model to extract more meaningful relationships between data points.

The paper applies these methods to three domains:  
- **Text categorization (Reuters dataset)**: The proposed graph-based CNNs are compared with traditional fully connected networks. The results indicate that spectral networks achieve comparable or better accuracy while reducing the number of trainable parameters.  
- **Computational biology (Merck Molecular Activity Challenge)**: The authors test their model on predicting molecular activity, where relationships between features are unknown and must be learned. Again, supervised graph estimation performs significantly better than unsupervised methods, confirming that task-specific graph construction improves classification accuracy.  
- **Computer vision (ImageNet dataset)**: The authors compare their spectral network with a traditional CNN, using the 2D image grid as the known graph structure. They find that spectral networks perform similarly to conventional CNNs, with the added advantage of flexibility for non-Euclidean data.

One of the main limitations of spectral networks is computational complexity. Unlike traditional CNNs, which exploit fast Fourier transforms (FFT) with **O(N log N)** complexity, spectral networks require **O(N²)** operations due to graph Fourier transformations. The authors suggest future research directions, including exploring approximate eigenbasis computations to reduce this complexity.

In conclusion, the paper demonstrates that **deep convolutional networks can be extended beyond Euclidean grids to arbitrary graph-structured data**. By estimating graph structures and using spectral convolutional operations, the approach enables CNN-like architectures to be applied to domains such as text and biology, where relationships between data points are not predefined. However, challenges remain, particularly in computational efficiency and the robustness of graph estimation methods. The work provides a strong foundation for further research into deep learning on non-Euclidean domains.
