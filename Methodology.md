![image](https://user-images.githubusercontent.com/56429448/213889226-992ca582-9c82-4eab-9d6e-d3f4afcad1d4.png)

A pipeline was implemented to carry out the main tasks of the project as well as to provide us
with an automated way to test different approaches and filters. An overview of the different steps
can be seen in the figure above. It was used to try different approaches, filters, databases,
etc., but specially to perform very demanding tasks (like Phylogenetic Profiling or Machine Learning
models training), as it was the algorithm used to run in the MareNostrum4 supercomputer. We should make clear
that each of this step has its own development and problems associated. We are not going to get into
further details of all of them but only the most relevant ones for the main objective of this work,
which is assess the performance of a ML model based on the Phylogenetic Profiles information.

The first question we went through is whether using a binary vector for the Phylogenetic
Profiles or not. We decided to use the counts of the orthologs found for each protein in each reference
species, instead of a just the presence/absence (binary vector). Due to gene duplications occurred in
one lineage, one protein can have multiple co-orthologs within a given species and the number of co-orthologs may provide some extra information to the ML model.

For the creation of the Phylogenetic Profiling matrix, we used as protein samples the proteins
set by Quest for Orthologs for the reference human proteome. Not all of them mapped with the
available human proteome in MetaPhOrs database (in the 2016 release). In total, 18821 human
proteins were found, which was around **90% of coverage with QfO reference human proteome**. High
enough to perform the analysis. After creating the Phylogenetic Profiling matrix, we assigned GO
terms to each protein. Of course, not of all of them have a GO term associated, this would be the
final goal of this kind of algorithms, to predict the function for these uncharacterized proteins.
However, our main concern now is not to predict the function of these proteins but to evaluate if the
Phylogenetic Profiles provide enough information to help in this objective. For this, we should use
only those proteins that already have at least one GO term assigned, so we then can compare this GO
term to one that the model had predicted. Further, we decided that not all GO terms are valid to be
assigned. They must meet the following conditions:
* They must belong to the Biological Process Ontology.
* The GO term must be supported by one of the following evidence codes: Experimental
(EXP, IDA, IPI, IMP, IGI and IEP), Author statements (TAS y NAS) and others that
are known to be high reliable (ISS, RCA and IC).

In addition to the explicit GO terms associated with each protein, we experimentally proved
that assigning the whole lineage of implicit GO terms helped the ML algorithm to better find patterns
underlying the data. With implicit GO terms we refer to the relation that exists between GO terms
and their parents in the ontology. When a GO term is assigned to a protein, each parent of that GO term is also implicitly assigned to the same gene (this is due to the directed acyclic nature of ontologies). Thus, we could follow the path from any GO term to its root (i.e., the lineage), which in
this case will be always the GO term GO:0008150 (“biological process”).

This matrix is then used as input for the ML algorithm. Before stepping into the ML model training, the proteins without any
GO term associated are dropped out from the matrix. Further, those GO terms that are not present in
at least 100 proteins or present in more than 5000 proteins, are removed from the matrix, as suggested
in related works. Too common GO terms tend to have low information content, which may raise
the problem of giving good results without really learning anything: just guessing this too repetitive
GO term (like a dummy classifier does) would result in a high accuracy. Too rare GO terms, on the
other hand, does not provide enough information to the prediction, as they are not present in enough
samples for the ML model to extract a pattern from it. In contrary, they may add noise to the learning
process.

Regarding the ML step, we first tried an aggressive approach in which we address the problem
with multilabel classifiers. Multilabel refers to the multiple class/labels, in this case GO terms, nature
of the samples (the proteins in our case). Most of them have not only one but several GO terms
associated. Thus, the ML model should be able to predict multiple GO terms for each protein.
Unfortunately, this approach did not work. The ML models were not able to find enough patterns
within the given data to predict that high number of labels. We understood that there were just too
many GO terms to predict: almost 1000 different GO terms.

Then, we tried different approach, which at the end resulted in better performance. We tried
using binary classifiers instead. We trained one model for each GO term, so if we have 1000 different
GO terms, we will train 1000 different models. This strategy, also known as “OneVsAll” or
“OneVsRest”, is often used in multiclass classification to adapt classifiers which does not inherently
support multilabel classification. Therefore, the training data for each classifier is reduced to just
positive and negative samples (binary classification). As positive samples we would take all the
proteins that have been assigned with a GO term in concrete. Remember that each protein has been
assigned with its explicit and implicit (all the lineage of GO terms to the root) GO terms, and this is
of really importance for this use case. As negative samples we would take the same number of
positive samples but with a random selection of the rest of proteins. This is done to avoid class
imbalance, a situation in which there are more samples for one class than for the other, resulting in
an unequal learning rate as well as in tricky evaluation results. The selection of negative samples is
performed randomly and is repeated 5 times (resampling) to avoid possible skews.
Lastly, to evaluate the performance of this approach, we decided to use a **5-fold cross**
**validation**. The resulting metrics are, therefore, represented by the mean of the results of the 5
processes.