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