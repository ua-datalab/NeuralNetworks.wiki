## Welcome to the Neural Networks Workshop!

<img src="https://images.unsplash.com/photo-1677442135703-1787eea5ce01?q=80&w=1932&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=840>

(Image credit: [Steve Johnson](https://unsplash.com/@steve_j). Unsplash.com)

***

## From Neural Networks to Transformers: The Evolution of Deep Learning

### Topic Overview

This intensive eight-session workshop charts the remarkable evolution of machine learning, guiding students/staff/postdocs from foundational neural networks to the cutting-edge architectures reshaping the AI landscape. Participants will explore the journey of innovation that has led to models capable of understanding complex patterns, generating novel content, and tackling previously intractable problems (Goodfellow et al., 2016; Vaswani et al., 2017). The series is designed for participants with some foundational understanding of machine learning concepts who wish to dig deeper into the "how" and "why" behind pivotal deep learning models.

Each session dissects a key architectural milestone: beginning with Perceptrons and basic Neural Networks, moving through the ingenious designs of **Autoencoders** for representation learning, **Generative Adversarial Networks (GANs)** for synthetic data generation, **Convolutional Neural Networks (CNNs)** for image processing, and **Recurrent Neural Networks (RNNs)** for sequential data. The workshop culminates in a two-part exploration of **Transformers**, the architecture now dominating natural language processing and beyond, and an introduction to **Diffusion Models**, which are powering the next generation of generative AI (Ho et al., 2020; Rombach et al., 2022).

The workshop will emphasize the conceptual underpinnings, core mechanisms, and significant breakthroughs associated with each model. Interdisciplinary applications will be highlighted, showcasing how these advanced AI techniques are revolutionizing fields such as drug discovery, medical imaging, climate science, robotics, natural language understanding, and creative arts. Participants will also touch upon the societal impact and ethical considerations of these powerful tools, fostering a responsible approach to AI development and deployment. While theoretical understanding is paramount, connections to practical implementation using popular open-source frameworks will be made, encouraging further independent exploration.

### References for Overview:

* Goodfellow, I., Bengio, Y., & Courville, A. (2016). [Deep Learning](https://www.deeplearningbook.org/). MIT Press. (A foundational textbook in deep learning).
* Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., ... & Polosukhin, I. (2017). [Attention is all you need](https://arxiv.org/abs/1706.03762). Advances in neural information processing systems, 30. (The seminal paper introducing the Transformer architecture).
* Ho, J., Jain, A., & Abbeel, P. (2020). [Denoising diffusion probabilistic models. Advances in Neural Information Processing Systems](https://proceedings.neurips.cc/paper/2020/file/4c5bcfec8584af0d967f1ab10179ca4b-Paper.pdf), 33, 6840-6851. (A key paper on diffusion models).
* Rombach, R., Blattmann, A., Lorenz, D., Esser, P., & Ommer, B. (2022). [High-resolution image synthesis with latent diffusion models](https://openaccess.thecvf.com/content/CVPR2022/papers/Rombach_High-Resolution_Image_Synthesis_With_Latent_Diffusion_Models_CVPR_2022_paper.pdf). In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (pp. 10684-10695). (Paper for * Stable Diffusion, a prominent latent diffusion model).
* LeCun, Y., Bengio, Y., & Hinton, G. (2015). [Deep learning. Nature, 521(7553), 436-444](https://www.nature.com/articles/nature14539.pdf). (A high-level overview of deep learning by pioneers in the field).


### Learning Goals

Upon completion of this eight-session workshop series, participants will be able to:

* **Trace Key Architectural Innovations:** Understand the historical progression and evolutionary relationships between major neural network architectures, from early perceptrons to contemporary models like Transformers and Diffusion Models.
* **Explain Core Model Mechanics:** Articulate the fundamental principles, mathematical concepts, and operational mechanisms of Perceptrons, Autoencoders, GANs, CNNs, RNNs, Transformers, and Diffusion Models.
* **Identify Appropriate Model Applications:** Recognize the types of data and tasks for which each discussed architecture is best suited (e.g., images, sequences, generative tasks) and understand their typical application domains.
* **Appreciate Implementation Frameworks:** Gain awareness of how these models are implemented using industry-standard open-source deep learning libraries (e.g., TensorFlow, PyTorch), facilitating further self-study and practical application.
* **Critically Evaluate Advanced AI:** Discuss the capabilities, current limitations, potential societal impacts, and ethical considerations associated with sophisticated AI models, particularly Transformers and generative AI like GANs and Diffusion Models.

***

**RESOURCES AND NOTES:**

**Register(?)** to join in person or via Zoom.

**When:** Tuesdays @ 1 PM

**Where:** Weaver Science and Engineering Library, Room 212.

**Zoom:** (?)

_**(Content schedule and content are subject to change)**_

### Fall 2025

**Instructors:** Enrique Noriega,  Carlos Lizárraga


## Workshop Overview

| Date | Topic | Description | Materials | Code | YouTube |
| :--: |  :-- | :-- | :-- | :-- | :-- |
|  08/26 |  **Session 1: Perceptrons and Neural Networks** 🧠 | This session will cover the foundational concepts, starting with the **Perceptron** algorithm, its biological inspiration, and limitations (e.g., the XOR problem). It will then introduce **Multi-Layer Perceptrons (MLPs)**, the role of activation functions, the intuitive idea behind **backpropagation** for learning, and the structure of a basic neural network (input, hidden, output layers), along with an introduction to loss functions and gradient descent at a conceptual level. | [Notes](https://github.com/ua-datalab/MLWorkshops/wiki/Perceptrons-and-Neural-Networks) | [Code](https://github.com/ua-datalab/MLWorkshops/blob/main/Perceptrons_and_Neural_Networks/Perceptron.ipynb) | Video() | 
| 09/02 | **Session 2: Autoencoders** 🗜️ | This session focuses on **Autoencoders** as a neural network architecture for unsupervised learning, primarily for **representation learning** and dimensionality reduction. It will explore the encoder-bottleneck-decoder structure, the concept of reconstruction loss, and briefly touch upon variants like Denoising Autoencoders and an introduction to the generative capabilities of Variational Autoencoders (VAEs). Applications like anomaly detection and data compression will be discussed.  | [Notes](https://github.com/ua-datalab/MLWorkshops/wiki/Autoencoders) | [Code](https://nbviewer.org/github/ua-datalab/MLWorkshops/blob/main/Autoencoders/autoencoder.ipynb) | Video() | 
| 09/09 | **Session 3: GAN (Generative Adversarial Networks)** 🎭 | This session will introduce **Generative Adversarial Networks (GANs)**, explaining the innovative adversarial training process involving a **generator** and a **discriminator** locked in a minimax game. Key concepts like loss functions for both networks and common challenges such as mode collapse and training instability will be discussed, alongside examples of GANs' ability to generate realistic data, particularly images.  | [Notes](https://github.com/ua-datalab/MLWorkshops/wiki/Generative-Adversarial-Networks) | [Code 1](https://github.com/ua-datalab/MLWorkshops/blob/main/GAN/GAN_Tutorial_1.ipynb) [Code 2](https://github.com/ua-datalab/MLWorkshops/blob/main/GAN/GAN_Tutorial_2.ipynb)| Video() | 
| 09/16 | **Session 4: CNN (Convolutional Neural Networks)** 🖼️ | This session delves into **Convolutional Neural Networks (CNNs)**, the workhorse for image processing and computer vision tasks. It will cover the core components: **convolutional layers** (filters, stride, padding), **pooling layers**, and the role of fully connected layers. The concepts of parameter sharing, local receptive fields, and hierarchical feature learning will be explained, with a brief mention of influential CNN architectures.  | [Notes](https://github.com/ua-datalab/MLWorkshops/wiki/Convolutional-Neural-Networks) | [Code](https://nbviewer.org/github/ua-datalab/MLWorkshops/blob/main/Convolutional_Neural_Networks/CNN.ipynb) | Video() | 
| 09/23 | **Session 5: RNN (Recurrent Neural Networks)** 🔄 |  This session focuses on **Recurrent Neural Networks (RNNs)**, designed to handle sequential data like text and time series. It will explain the concept of a **hidden state** that allows RNNs to have "memory," the challenges of training RNNs (vanishing/exploding gradients), and how variants like **LSTMs (Long Short-Term Memory)** and **GRUs (Gated Recurrent Units)** address these issues through gating mechanisms.  | [Notes](https://github.com/ua-datalab/MLWorkshops/wiki/Recurrent-Neural-Networks) | [Code](https://github.com/ua-datalab/MLWorkshops/blob/main/RNN/pytorch_char_rnn_classification_tutorial.ipynb) | Video() | 
| 09/30 |  **Session 6: Transformers I** 💡 |  The first part of a two-session exploration of **Transformers**, this session will introduce the revolutionary "Attention is All You Need" concept. It will break down the **self-attention mechanism** (queries, keys, values), **Multi-Head Attention**, and the necessity of **positional encoding**. The discussion will focus on how attention allows models to weigh the importance of different parts of the input sequence, overcoming limitations of RNNs.  | [Notes]() | [Code]() | Video() | 
| 10/07 |  **Session 7: Transformers II** 🚀 | This session continues the deep dive into the **Transformer architecture**, detailing the full **encoder-decoder structure**. It will cover the interaction between encoder and decoder stacks, masked self-attention in decoders, and how these components work together in tasks like machine translation. The impact of pre-trained models like BERT and GPT, which are built upon Transformer architectures, will also be highlighted.  | [Notes]() | [Code]() | Video() | 
| 10/14 |  **Session 8: Diffusion Models** ✨ |  This session introduces **Diffusion Models**, a powerful class of generative models achieving state-of-the-art results in creating high-fidelity data. It will explain the core intuition: a **forward process** that gradually adds noise to data and a **reverse process** where a model learns to denoise it, effectively generating data from noise. The role of U-Net-like architectures and conditioning will be discussed, along with examples like Stable Diffusion.  | [Notes]() | [Code]() | Video() | 

***

* [Perceptrons and Neural Networks](https://github.com/ua-datalab/MLWorkshops/wiki/Perceptrons-and-Neural-Networks)
* [Autoencoders](https://github.com/ua-datalab/MLWorkshops/wiki/Autoencoders)
* [Generative Adversarial Networks](https://github.com/ua-datalab/MLWorkshops/wiki/Generative-Adversarial-Networks)
* [Convolutional Neural Networks](https://github.com/ua-datalab/MLWorkshops/wiki/Convolutional-Neural-Networks)
* [Recurrent Neural Networks](https://github.com/ua-datalab/MLWorkshops/wiki/Recurrent-Neural-Networks)
* Transformers I
* Transformers II
* Diffusion Models 

***

**Collaborators:** Brennon Huppenthal, Megh Krishnaswamy, Enrique Noriega, Carlos Lizárraga. 


Created: 06/11/2024 (C. Lizárraga) <br> Updated: 06/09/2025 (C. Lizárraga)


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/a/a3/Cc.logo.circle.svg/64px-Cc.logo.circle.svg.png" width=20> 2025. [University of Arizona DataLab](https://datascience.arizona.edu/education/uarizona-data-lab), [Data Science Institute](https://datascience.arizona.edu/).


<a href="https://creativecommons.org/licenses/by-nc-sa/4.0/"><img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128"></a>

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)