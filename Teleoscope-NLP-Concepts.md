### Acknowledgements
Thanks to Alamjeet for being the main driver behind the concept and implementation of this.

# Encoding Sentences
![](https://github.com/Teleoscope/Teleoscope/blob/0743aca30188b2cdb5a3b2a74d406f28e0c34256/images/Screen%20Shot%202022-04-12%20at%202.11.08%20PM.png)
Teleoscope's fundamental premise is that we can encode any document as a high-dimensional vector by feeding it into an already-existing neural network model (in this case, the [Universal Sentence Encoder](https://towardsdatascience.com/use-cases-of-googles-universal-sentence-encoder-in-production-dd5aaab4fc15#:~:text=The%20Universal%20Sentence%20Encoder%20encodes,publicly%20available%20in%20Tensorflow%2Dhub.)). This was chosen because it is a corpus-independent model that gives consistent 512-dimensional encodings. Although we may not know the meaning of these dimensions, it at least fulfills a requirement that documents that are spatially close will share some semantic association. 

A "Teleoscope" borrows from the idea of a telescope. We establish a vector in 512-dimensional space and then adjust the angle according to user input. Documents that are close to the Teleoscope are shown to the user as high-ranked documents. The similarity is simply the angular distance to the Teleoscope.

# The Teleoscope Workflow
![](https://github.com/Teleoscope/Teleoscope/blob/1680a493b20a9ebf67a2fa3695645d6c4500c0de/images/Screen%20Shot%202022-04-12%20at%202.43.18%20PM.png)
We start from the presumption that the user has some idea of what they want to look for since they've provided Teleoscope with a target corpus. In this case, we used Reddit's "Am I the Asshole" advice forum ([AITA](https://www.reddit.com/r/AmItheAsshole/)) as the target corpus. The mental model is "a researcher who knows some keywords, but not much more than that," (see [Personas](https://github.com/Teleoscope/Teleoscope/wiki/Personas-and-metaphors)). 

When a user has dragged one or more documents into the Workspace, a Teleoscope instance is initialized to the average vector of all the documents. Then, as the user adds more documents to the Workspace, they can choose to reorient the Teleoscope to one or more new documents. This moves the Teleoscope vector closer to the average vector of the selected documents, updating the list of closest documents to the Teleoscope vector.

![](https://github.com/Teleoscope/Teleoscope/blob/2628b11ce1e51d1a05214613003d0c8ad4e164b5/images/Screen%20Shot%202022-04-12%20at%203.01.32%20PM.png)

## Why the telescope metaphor?
The exploratory metaphor of a telescope was refined and chosen as most appropriate for the first stage of building the Teleoscope tool. This was after considering and implementing other models and metaphors. For example, we started with a keyword-based search design, where we expected users to manipulate the model via lists of keywords. This grew into the concept of generating many small models to classify documents based on user input. Although we found this intuitive from a computational perspective, we found it difficult to explain or predict consistent output. 

We decided that _reproducibility_ and _explainability_ were two top priorities for the full tool. Therefore, we refined the interactions to be as simple as possible, mirroring the qualitative research process of grouping documents into themes. This version of the tool simply moves towards or away from example documents. As users read more, they refine their topics by grouping documents together and reorienting a Teleoscope instance.

# Semi-Supervised Topic Modelling

So a user has identified some useful documents by iterating between keyword searches and using the teleoscope feature, great, but what about the rest of the feature space? Topic modelling is an unsupervised machine learning method that categorizes contextually similar documents of an unlabelled corpus into topics. Making use of this allows us to efficiently expose topics from a user’s database that would be otherwise impossible for a user to do in a reasonable amount of time. Typically topic models fit on entirely unlabeled data, but Teleoscope is unique in that some data is user labelled. Recall users build up groups as they explore their database using Teleoscope. These groups inherently represent a cluster of documents that a user deems meaningful together. Given this, we propose a semi-supervised approach to topic modelling in which we make use of user-defined labels–through the assignment of groups–to guide an otherwise unsupervised clustering pipeline.

[See the Code](https://github.com/Teleoscope/Teleoscope/blob/fda192a761304db1c2866f144d873cbbfacf86e8/backend/clustering.py)

## Preprocessing

The [USE embedding](https://github.com/Teleoscope/Teleoscope/wiki/Teleoscope-NLP-Concepts#encoding-sentences) handles the heavy lifting of preprocessing, but one important consideration to make is how many examples our feature space will include. For rich clusters, it would be ideal to model the entire corpus, but clustering algorithms are non-parametric and become intractable with a large number of examples. Thus, for a significantly large corpus (n=350,000 documents in the case of AITA) we must pull an appropriate subset of the data such that the interface remains reasonably responsive to the user. Our current solution is to sample the data by making use of the existing [Teleoscope workflow](https://github.com/Teleoscope/Teleoscope/wiki/Teleoscope-NLP-Concepts#encoding-sentences). We compute a Teleoscope vector relative to the user-provided groups and sample the first z documents; where z is the desired size of the subset. As a result, the subset’s feature space will contain documents that are most relevant to the user’s intent.

## Dimensionality Reduction

At this point, one might feel ready to apply a clustering algorithm to the preprocessed corpus. This would be naive as (1) the current dimensionality of the documents (d=512 with USE) is too large and will be inflicted with the curse of dimensionality, and (2) human clusters built by the user (referred to as groups on the interface) are entirely irrelevant to an unsupervised clustering model. 

To accommodate these issues we apply dimensionality reduction under the Uniform Manifold Approximation and Projection ([UMAP](https://umap-learn.readthedocs.io/en/latest/index.html)) technique. Unlike classic latent-factor models like Principle Component Analysis ([PCA](https://en.wikipedia.org/wiki/Principal_component_analysis)), UMAP can learn a non-linear basis that approximates data under a complex feature space. The t-Distributed Stochastic Neighbor Embedding ([t-SNE](https://en.wikipedia.org/wiki/T-distributed_stochastic_neighbor_embedding)) algorithm can handle this complexity condition as well but tends to perform worse on large datasets and crucially lacks the accommodation for a customized distance metric. 

The need for a custom distance metric is motivated by our goal of maintaining a user-in-the-loop workflow. Recall the benefit of transfer learning–through the USE embedding–is that not only do we mitigate the costs of directly modelling our data, but we also learn relevant similarities from a much larger dataset used in training the embedding. However, this poses a catch-22 since it is possible that the encoding via transfer learning removes the contextual relevancies that our unique, smaller dataset would express. For example, say a user builds a group of documents that the user deems are similar, the issue is that these documents may be entirely dissimilar according to the contextual co-occurrence in the dataset used to train the embedding. 

Using the precomputed argument for the metric hyperparameter, we can supply UMAP with a z-by-z matrix in which each element is the distance between two documents in the feature space. Initially, we [build the matrix](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.euclidean_distances.html) relative to the embedding vectors, but then we specifically modify the inter-cluster distance between documents in user-defined groups to be near zero (i.e., very similar). The result of the reduction is a feature space of reasonable dimensionality with documents in user-defined groups mapped to be close to one another. 

## Clustering

For clustering, we chose to use Hierarchical Density-Based Spatial Clustering of Applications with Noise ([HDBSCAN](https://hdbscan.readthedocs.io/en/latest/how_hdbscan_works.html)). Vanilla density-based clustering (eg., [DBSCAN](https://en.wikipedia.org/wiki/DBSCAN)) is limited in that it can’t appropriately distinguish between local and global densities. HDBSCAN employs a hybrid approach by hierarchically merging local clusters if their inter-cluster distance is less than a threshold defined by the cluster_selection_epsilon hyperparameter. Clustering with HDBSCAN classifies documents into clusters that we can then present to the user in the form of groups.  The number of resultant clusters is determined by the model and, as desired, the documents within a user-defined group will be placed in the same resultant cluster. 

## Topic Modelling

When HDSBCAN gives us back labelled data we know that (1) documents labelled -1 are considered outliers to any clusters, and (2) documents with the same label as the label given to a user-defined group are similar in semantic context to said user-defined group. For all other documents, the user will not be able to distinguish any meaning from the cluster classification unless they manually read through the documents and sum up a theme on their own. 

To make the clusters easily interpretable we look to extract topics from the clustered documents. Our current approach is a fairly unsophisticated use of Latent Dirichlet Allocation ([LDA](https://medium.com/analytics-vidhya/latent-dirichelt-allocation-1ec8729589d4)) following a “bag of words” encoding. Applying LDA to a small corpus of documents from a cluster provides an ordered list of keywords that are most likely to represent the cluster. This at least provides the user with some surface-level insight as to what they might expect to find when exploring a cluster.

## Ongoing Research
The current iteration of the semi-supervised topic model satisfies the general foundations of what we are looking for, but there is plenty of scope for improvement. 