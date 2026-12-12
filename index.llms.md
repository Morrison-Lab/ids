# Information Theory for Data Science

Code

Published

Last modified: 2026-12-12 02:55:28 (PST)

## Welcome

Information theory quantifies uncertainty and information: how many [bits](entropy.llms.md#def-bit) a message needs, how much one [random variable](https://morrison-lab.github.io/pds/random-variables.html#def-random-variable) tells us about another, and how fast data can cross a noisy channel. Data science uses its quantities directly: [cross-entropy](https://morrison-lab.github.io/pds/expectation.html#def-cross-entropy) is the quantity that [logistic regression](https://morrison-lab.github.io/sds/logistic-inference.html#def-logistic-regression) and neural networks minimize, [Kullback–Leibler divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence) links the fit of a model to the data it describes, and [mutual information](entropy.llms.md#def-mutual-information) drives the [information gain](entropy.llms.md#def-information-gain) of decision trees.

These notes gather the information theory that data science courses use. They are new. The pages written so far are:

- [Entropy and mutual information](entropy.llms.md): [surprisal](entropy.llms.md#def-surprisal), joint and [conditional entropy](entropy.llms.md#def-conditional-entropy), mutual information, and the [information gain](entropy.llms.md#def-information-gain) of decision trees
- [Source coding](source-coding.llms.md): the source coding [theorem](https://morrison-lab.github.io/mcs/proof-writing.html#def-theorem), and [cross-entropy](https://morrison-lab.github.io/pds/expectation.html#def-cross-entropy) as the cost of coding with a code built for the wrong source
- [Huffman codes](huffman-codes.llms.md): [prefix codes](huffman-codes.llms.md#def-prefix-code), the [Huffman code](huffman-codes.llms.md#def-huffman-code) and its optimality, and its length within one [bit](entropy.llms.md#def-bit) of the entropy
- [Stream codes](stream-codes.llms.md): the [arithmetic code](stream-codes.llms.md#def-arithmetic-code) and the [Lempel–Ziv code](stream-codes.llms.md#def-lempel-ziv-code)
- [Channel capacity](channel-capacity.llms.md): [discrete memoryless channels](channel-capacity.llms.md#def-channel), the [capacity](channel-capacity.llms.md#def-channel-capacity) of the [binary symmetric channel](channel-capacity.llms.md#def-binary-symmetric-channel) and the [binary erasure channel](channel-capacity.llms.md#def-binary-erasure-channel), and the noisy-channel coding theorem
- [Error-correcting codes](error-correcting-codes.llms.md): [Hamming distance](error-correcting-codes.llms.md#def-hamming-distance), the Hamming and [Reed–Solomon codes](error-correcting-codes.llms.md#def-reed-solomon-code), and how [locally decodable codes](error-correcting-codes.llms.md#def-locally-decodable) lead to hardness amplification and the PCP theorem

The planned topics still to come are:

- [KL divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence) and its link to fitting models to data
- proofs of the [noisy-channel coding theorem](channel-capacity.llms.md#thm-channel-coding), and codes that approach [capacity](channel-capacity.llms.md#def-channel-capacity)

[Entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy), [cross-entropy](https://morrison-lab.github.io/pds/expectation.html#def-cross-entropy) and [KL divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence) are defined in [*Probability for Data Science*](https://morrison-lab.github.io/pds/expectation.html#sec-entropy); pages here link to those definitions rather than repeating them. Computational complexity has its own library, [*Computational Complexity for Data Science*](https://morrison-lab.github.io/ccds/). [Kolmogorov complexity](https://morrison-lab.github.io/ccds/kolmogorov-complexity.html), which relates the shortest description of a single string to [Shannon entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy), is covered there.

## Where to read about the planned topics

Stanford’s information theory courses cover many of the planned topics above, and they publish their course pages:

- [EE 276, *Information Theory*](https://web.stanford.edu/class/ee276/) (Tsachy Weissman) covers [entropy](https://morrison-lab.github.io/pds/expectation.html#def-entropy) and [mutual information](entropy.llms.md#def-mutual-information), the asymptotic equipartition property, [prefix codes](huffman-codes.llms.md#def-prefix-code) and [Huffman codes](huffman-codes.llms.md#def-huffman-code), [channel capacity](channel-capacity.llms.md#def-channel-capacity) and the [channel coding theorem](channel-capacity.llms.md#thm-channel-coding), and lossy compression. Its [reading page](https://web.stanford.edu/class/ee276/reading.html) lists books and the founding papers of the field.

- [EE 274, *Data Compression, Theory and Applications*](https://stanforddatacompressionclass.github.io/Fall22/) covers entropy coding and how tools such as gzip and bzip2 work, then lossy coding of pictures and video.

- [Stats 311/EE 377, *Information Theory and Statistics*](https://web.stanford.edu/class/ee377/) (John Duchi) applies these tools to statistics and machine learning. It covers:

  - [KL divergence](https://morrison-lab.github.io/pds/expectation.html#def-kl-divergence) and other divergences
  - the [data processing inequality](entropy.llms.md#thm-data-processing-inequality)
  - concentration inequalities and PAC-Bayes [bounds](https://morrison-lab.github.io/mds/algebra-sums.html#def-upper-bound)
  - differential privacy
  - [lower bounds](https://morrison-lab.github.io/mds/algebra-sums.html#def-lower-bound) on [estimation error](https://morrison-lab.github.io/sds/estimation.html#def-estimation-error), by the methods of Le Cam, Fano and Assouad
  - proper [loss functions](https://morrison-lab.github.io/pds/expectation.html#def-loss-function) and calibration

  Its textbook, Duchi’s *Information Theory, Learning, and Statistics*, is a draft that Cambridge University Press lets him keep [free online](https://web.stanford.edu/~jduchi/projects/Duchi27.pdf) before publication. An earlier version, Duchi’s *Lecture Notes on Statistics and Information Theory* (2023), is still [online at the course’s site](https://web.stanford.edu/class/stats311/lecture-notes.pdf).

The courses’ own notes, slides and textbook draft carry no license, so these notes link to them and do not reuse their text.

## Related courses at Western Washington University

Two courses in the catalog of Western Washington University cover neighboring topics:

- [M/CS 478, *Fundamentals of Cryptography* (Fall 2024 syllabus)](https://faculty.sarkara.wwu.edu/478%28Fall2024%29syll.pdf) (4 credits) is an introduction to mathematical cryptography. It covers classical cryptosystems, the RSA and ElGamal cryptosystems, Diffie-Hellman key exchange, digital signature schemes, and an introduction to complexity theory.
- [EECE 565, *Signal Estimation and Detection*](https://morrison-lab.github.io/swc/course/EECE-565.html) (4 credits) covers [minimum](https://morrison-lab.github.io/mds/algebra-basics.html#def-minimum) [variance](https://morrison-lab.github.io/pds/variance-covariance.html#def-variance) [unbiased estimators](https://morrison-lab.github.io/sds/estimation.html#def-unbiased) and the Cramér-Rao [lower bound](https://morrison-lab.github.io/mds/algebra-convexity.html#def-lower-bound), [maximum likelihood](https://morrison-lab.github.io/sds/intro-MLEs.html#def-mle) and Bayesian estimation, Kalman filtering, and hypothesis testing with generalized [likelihood ratio tests](https://morrison-lab.github.io/sds/intro-MLEs.html#def-lrt-stat).

## Further reading

- Dave’s [review of MacKay’s *Information Theory, Inference, and Learning Algorithms*](https://dfd.github.io/mackay-itila/) (2024) describes how the book connects compression, noisy-channel coding and neural networks.
- David MacKay’s [*Information Theory, Pattern Recognition, and Neural Networks* lecture playlist](https://www.youtube.com/playlist?list=PLruBu5BI5n4aFpG32iMbdWoRVAA-Vcso6) (University of Cambridge, YouTube) has sixteen lectures covering the core of his book ([MacKay 2003](#ref-mackay2003information)).

## Using these notes in another site

Course sites link to these pages by URL; they do not include this repository as a git submodule. A host site that keeps a copy of this repository at its root, named `ids`, can still include fragments with paths that start with `ids/`. This site includes its own fragments the same way, through a `ids` symlink that points at the repository root.

Quarto resolves `@id` cross-references only within one rendered page, so a host site that links to a result here uses an explicit link to the page and anchor.

Back to top

## References

MacKay, David J. C. 2003. *Information Theory, Inference, and Learning Algorithms*. Cambridge University Press.
