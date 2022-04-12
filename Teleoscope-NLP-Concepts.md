### Acknowledgements
Thanks to Alamjeet for being the main driver behind the concept and implementation of this.

# Encoding sentences
![](https://github.com/Teleoscope/Teleoscope/blob/0743aca30188b2cdb5a3b2a74d406f28e0c34256/images/Screen%20Shot%202022-04-12%20at%202.11.08%20PM.png)
Teleoscope's fundamental premise is that we can encode any document as a high-dimensional vector by feeding it into an already-existing neural network model (in this case, the [Universal Sentence Encoder](https://towardsdatascience.com/use-cases-of-googles-universal-sentence-encoder-in-production-dd5aaab4fc15#:~:text=The%20Universal%20Sentence%20Encoder%20encodes,publicly%20available%20in%20Tensorflow%2Dhub.)). This was chosen because it is a corpus-independent model that gives consistent 512-dimensional encodings. Although we may not know the meaning of these dimensions, it at least fulfills a requirement that documents that are spatially close will share some semantic association. 

A "Teleoscope" borrows from the idea of a telescope. We establish a vector in 512-dimensional space, then start adjusting the angle according to user input. Documents that are close to the Teleoscope are shown to the user as high-ranked documents. Similarity is simply angular distance to the Teleoscope.

# The Teleoscope Workflow
![](https://github.com/Teleoscope/Teleoscope/blob/1680a493b20a9ebf67a2fa3695645d6c4500c0de/images/Screen%20Shot%202022-04-12%20at%202.43.18%20PM.png)
We start from the presumption that the user has some idea of what they want to look for, since they've provided Teleoscope with a target corpus. In this case, we used Reddit's "Am I the Asshole" advice forum ([AITA](https://www.reddit.com/r/AmItheAsshole/)) as the target corpus. The mental model is "a researcher who knows some keywords, but not much more than that," (see [Personas](https://github.com/Teleoscope/Teleoscope/wiki/Personas-and-metaphors)). 

When a user has dragged one or more documents into the Workspace, a Teleoscope instance is initialized to the average vector of all the documents. Then, as the user adds more documents to the Workspace, they can choose to reorient the Teleoscope to one or more new documents. This moves the Teleoscope vector closer to the average vector of the selected documents, updating the list of closest documents to the Teleoscope vector.

![](https://github.com/Teleoscope/Teleoscope/blob/2628b11ce1e51d1a05214613003d0c8ad4e164b5/images/Screen%20Shot%202022-04-12%20at%203.01.32%20PM.png)