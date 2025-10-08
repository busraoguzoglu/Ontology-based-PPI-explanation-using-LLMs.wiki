Example Results:

Dataset: https://huggingface.co/datasets/bigbio/bioinfer

``
DatasetDict({
    train: Dataset({
        features: ['sentence', 'h', 't', 'label'],
        num_rows: 3459
    })
    val: Dataset({
        features: ['sentence', 'h', 't', 'label'],
        num_rows: 728
    })
})
Sample: {'sentence': 'alpha-catenin inhibits beta-catenin signaling by preventing formation of a beta-catenin*T-cell factor*DNA complex.', 'h': 'T-cell factor', 't': 'alpha-catenin', 'label': 'interaction'}
``


Example Result:

``
 SENT: Genetic analysis suggested that this phenotype was due to msh6-F337A sequestering MSH2 and preventing it from interacting with MSH3 and MSH6.
  HEAD: MSH3 | TAIL: msh6-F337A
  PRED: 'interaction' | GOLD: 'interaction'
``



***



Using base model: meta-llama/Meta-Llama-3-8B-Instruct

=== Diverse predictions on VAL ===
- SENT: Binding to human dipeptidyl peptidase IV by adenosine deaminase and antibodies that inhibit ligand binding involves overlapping, discontinuous sites on a predic...
  HEAD: dipeptidyl peptidase IV | TAIL: adenosine deaminase
  PRED: interaction | GOLD: interaction

- SENT: In investigating the mechanism by which pRb induces senescence, we have found that pRb causes a posttranscriptional accumulation of the cyclin-dependent kinase ...
  HEAD: KIP1 | TAIL: cyclin E
  PRED: interaction | GOLD: interaction

- SENT: Genetic analysis suggested that this phenotype was due to msh6-F337A sequestering MSH2 and preventing it from interacting with MSH3 and MSH6.
  HEAD: MSH3 | TAIL: msh6-F337A
  PRED: interaction | GOLD: interaction

- SENT: Although both receptors are involved in M21 and H2981 cell adhesion to vitronectin, only a alpha v beta 3 can be detected in focal contacts, colocalizing with v...
  HEAD: talin | TAIL: actin
  PRED: interaction | GOLD: no_interaction

- SENT: Moreover, ectopic expression of cyclin D1 and Cdk4 can stimulate the Brca1 promoter in an E2F-dependent manner, and this is inhibited by coexpression of the p16...
  HEAD: cyclin-dependent kinase inhibitor | TAIL: Brca1
  PRED: no_interaction | GOLD: no_interaction

- SENT: Archaeal histones are most similar to the globular histone fold region of eukaryal histone H4, and the results reported are consistent with archaeal nucleosomes...
  HEAD: histone | TAIL: nucleosomes
  PRED: interaction | GOLD: no_interaction

Macro-F1 on sample: 0.625
Confusion [rows=true, cols=pred]: [[1, 2], [0, 3]]