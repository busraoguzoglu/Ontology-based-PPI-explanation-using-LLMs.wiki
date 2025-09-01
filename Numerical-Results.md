This page will have numerical results

***

## Llama 3.1 8B

### Zero Shot

**Raw scores and examples,  without lemmatization and ID Matching**

**=== ZERO-SHOT KEYWORD-LEVEL ===**

**{'precision': 0.4054, 'recall': 0.3261, 'f1': 0.3614, 'tp': 15, 'fp': 22, 'fn': 31}**

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD 
[/PROTEIN2] is also induced in response to amino acid depletion.

Gold: {'dependent', 'inducible'}

Pred: {'induced', 'dependent'} | Raw=',dependent, induced'


Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.

Gold: {'recognize', 'promoter'}

Pred: {'recognize'} | Raw='recognize'


Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.

Gold: {'dependent', 'drives', 'expression', 'promoter'}

Pred: {'dependent', 'transcription'} | Raw=',dependent, transcription'


Sentence: Three new [PROTEIN1] sigmaB [/PROTEIN1]-dependent genes (ydaE, [PROTEIN2] ydaG [/PROTEIN2] and yfkM) encoding proteins with still unknown functions were also described.

Gold: {'dependent'}

Pred: {'depends'} | Raw=', depends'


Sentence: Transcription of the cotB, cotC, and [PROTEIN2] cotX [/PROTEIN2] genes by final [PROTEIN1] sigma(K) [/PROTEIN1] RNA polymerase is activated by a small, DNA-binding protein called GerE.

Gold: {'transcription'}

Pred: {'binds', 'activated'} | Raw=', binds, activated'


**With Lemmatization and ID Matching**

### One Shot

**{'precision': 0.4, 'recall': 0.3913, 'f1': 0.3956, 'tp': 18, 'fp': 27, 'fn': 28}**

### Few Shot

=== FEW-SHOT (k=5) KEYWORD-LEVEL ===
**{'precision': 0.4318, 'recall': 0.413, 'f1': 0.4222, 'tp': 19, 'fp': 25, 'fn': 27}**

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD [/PROTEIN2] is also induced in response to amino acid depletion.
Gold: {'dependent', 'inducible'}
Pred: {'none'} | Raw='none'

Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.
Gold: {'promoter', 'recognize'}
Pred: {'recognize'} | Raw='recognize'

Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.
Gold: {'promoter', 'dependent', 'drives', 'expression'}
Pred: {'responsible', 'dependent', 'drives', 'transcription'} | Raw='dependent, drives, responsible, transcription'


### Fine Tuning

=== FT (QLoRA + assistant-only loss) KEYWORD-LEVEL ===
**{'precision': 0.7447, 'recall': 0.7609, 'f1': 0.7527, 'tp': 35, 'fp': 12, 'fn': 11}**

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD [/PROTEIN2] is also induced in response to amino acid depletion.
Gold: {'dependent', 'inducible'}
Pred: {'dependent', 'induced'} | Raw='dependent, induced'

Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.
Gold: {'promoter', 'recognize'}
Pred: {'recognize', 'promoter'} | Raw='promoter, recognize'

Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.
Gold: {'dependent', 'promoter', 'drives', 'expression'}
Pred: {'dependent', 'transcription', 'promoter'} | Raw='dependent, promoter, transcription'

Sentence: Three new [PROTEIN1] sigmaB [/PROTEIN1]-dependent genes (ydaE, [PROTEIN2] ydaG [/PROTEIN2] and yfkM) encoding proteins with still unknown functions were also described.
Gold: {'dependent'}
Pred: {'dependent'} | Raw='dependent'

Sentence: Transcription of the cotB, cotC, and [PROTEIN2] cotX [/PROTEIN2] genes by final [PROTEIN1] sigma(K) [/PROTEIN1] RNA polymerase is activated by a small, DNA-binding protein called GerE.
Gold: {'transcription'}
Pred: {'transcription'} | Raw='transcription'


***


## Mistral 7B Instruct v0.2

### Zero Shot

=== ZERO-SHOT (Mistral-7B-Instruct-v0.2) KEYWORD-LEVEL ===
**{'precision': 0.0877, 'recall': 0.1087, 'f1': 0.0971, 'tp': 5, 'fp': 52, 'fn': 41}**

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD [/PROTEIN2] is also induced in response to amino acid depletion.
Gold: {'dependent', 'inducible'}
Pred: {'induced', 'transcription', 'response'} | Raw='transcription, response, induced'

Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.
Gold: {'recognize', 'promoter'}
Pred: {'binds', 'recognizes'} | Raw='recognizes, binds'

Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.
Gold: {'dependent', 'expression', 'drives', 'promoter'}
Pred: {'transcription', 'depends'} | Raw='transcription, depends'

Sentence: Three new [PROTEIN1] sigmaB [/PROTEIN1]-dependent genes (ydaE, [PROTEIN2] ydaG [/PROTEIN2] and yfkM) encoding proteins with still unknown functions were also described.
Gold: {'dependent'}
Pred: {'transcription', 'depends'} | Raw='transcription, depends'

Sentence: Transcription of the cotB, cotC, and [PROTEIN2] cotX [/PROTEIN2] genes by final [PROTEIN1] sigma(K) [/PROTEIN1] RNA polymerase is activated by a small, DNA-binding protein called GerE.
Gold: {'transcription'}
Pred: {'none. in this sentence', 'there is no direct interaction mentioned between [protein1] rna polymerase and [protein2] cot'} | Raw='none. In this sentence, there is no direct interaction mentioned between [PROTEIN1] RNA polymerase and [PROTEIN2] cot'


### One Shot 

### Few Shot

### Fine Tuning
