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


## Mistral 7B Instruct v0.3

### Zero Shot

=== ZERO-SHOT (Mistral-7B-Instruct-v0.3) KEYWORD-LEVEL ===
**{'precision': 0.1642, 'recall': 0.2391, 'f1': 0.1947, 'tp': 11, 'fp': 56, 'fn': 35}**

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD [/PROTEIN2] is also induced in response to amino acid depletion.
Gold: {'dependent', 'inducible'}
Pred: {"depends'", "interaction: 'induced"} | Raw='interaction: 'induced, depends''

Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.
Gold: {'recognize', 'promoter'}
Pred: {'recognition', 'transcription'} | Raw='transcription, recognition'

Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.
Gold: {'dependent', 'expression', 'drives', 'promoter'}
Pred: {'drives', 'transcription', 'responsible'} | Raw='drives, responsible, transcription'

Sentence: Three new [PROTEIN1] sigmaB [/PROTEIN1]-dependent genes (ydaE, [PROTEIN2] ydaG [/PROTEIN2] and yfkM) encoding proteins with still unknown functions were also described.
Gold: {'dependent'}
Pred: {'interaction: sigmab-dependent', 'regulates'} | Raw='interaction: sigmaB-dependent, regulates'

Sentence: Transcription of the cotB, cotC, and [PROTEIN2] cotX [/PROTEIN2] genes by final [PROTEIN1] sigma(K) [/PROTEIN1] RNA polymerase is activated by a small, DNA-binding protein called GerE.
Gold: {'transcription'}
Pred: {'transcription', 'depends'} | Raw='transcription, depends'


### One Shot 

=== ONE-SHOT (k=1) ===
{'precision': 0.2308, 'recall': 0.4565, 'f1': 0.3066, 'tp': 21, 'fp': 70, 'fn': 25}

### Few Shot

=== FEW-SHOT (k=5) ===
{'precision': 0.2714, 'recall': 0.413, 'f1': 0.3276, 'tp': 19, 'fp': 51, 'fn': 27}

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD [/PROTEIN2] is also induced in response to amino acid depletion.
Gold: {'dependent', 'inducible'}
Pred: {'depletion', 'induced', 'transcription', 'response'} | Raw='transcription, induced, response, depletion'

Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.
Gold: {'recognize', 'promoter'}
Pred: {'recognize', 'recognition'} | Raw='recognition, recognize'

Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.
Gold: {'dependent', 'expression', 'drives', 'promoter'}
Pred: {'drives', 'transcription', 'responsible'} | Raw='drives, responsible, transcription'

Sentence: Three new [PROTEIN1] sigmaB [/PROTEIN1]-dependent genes (ydaE, [PROTEIN2] ydaG [/PROTEIN2] and yfkM) encoding proteins with still unknown functions were also described.
Gold: {'dependent'}
Pred: {'transcription', 'encodes'} | Raw='transcription, encodes'

Sentence: Transcription of the cotB, cotC, and [PROTEIN2] cotX [/PROTEIN2] genes by final [PROTEIN1] sigma(K) [/PROTEIN1] RNA polymerase is activated by a small, DNA-binding protein called GerE.
Gold: {'transcription'}
Pred: {'binds', 'activation'} | Raw='activation, binds'


### Fine Tuning


***


## Qwen3-4B-Instruct-2507

### Zero Shot

=== ZERO-SHOT (Qwen3-4B-Instruct-2507) ===
{'precision': 0.2093, 'recall': 0.1957, 'f1': 0.2022, 'tp': 9, 'fp': 34, 'fn': 37}

### One Shot

=== ONE-SHOT (k=1) ===
{'precision': 0.3261, 'recall': 0.3261, 'f1': 0.3261, 'tp': 15, 'fp': 31, 'fn': 31}

### Few Shot

=== FEW-SHOT (k=5) ===
{'precision': 0.46, 'recall': 0.5, 'f1': 0.4792, 'tp': 23, 'fp': 27, 'fn': 23}

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD [/PROTEIN2] is also induced in response to amino acid depletion.
Gold: {'dependent', 'inducible'}
Pred: {'induced'} | Raw='induced'

Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.
Gold: {'promoter', 'recognize'}
Pred: {'recognize', 'control'} | Raw='recognize, control'

Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.
Gold: {'promoter', 'dependent', 'drives', 'expression'}
Pred: {'responsible', 'transcription', 'drives'} | Raw='drives, responsible, transcription'

Sentence: Three new [PROTEIN1] sigmaB [/PROTEIN1]-dependent genes (ydaE, [PROTEIN2] ydaG [/PROTEIN2] and yfkM) encoding proteins with still unknown functions were also described.
Gold: {'dependent'}
Pred: {'none'} | Raw='none'

Sentence: Transcription of the cotB, cotC, and [PROTEIN2] cotX [/PROTEIN2] genes by final [PROTEIN1] sigma(K) [/PROTEIN1] RNA polymerase is activated by a small, DNA-binding protein called GerE.
Gold: {'transcription'}
Pred: {'binds', 'transcription', 'activates'} | Raw='activates, transcription, binds'

### Fine Tuning


***


## Qwen3-30B-A3B-Instruct-2507

### Zero Shot

=== ZERO-SHOT (Qwen3-4B-Instruct-2507) ===
{'precision': 0.1961, 'recall': 0.2174, 'f1': 0.2062, 'tp': 10, 'fp': 41, 'fn': 36}

### One Shot

=== ONE-SHOT (k=1) ===
{'precision': 0.209, 'recall': 0.3043, 'f1': 0.2478, 'tp': 14, 'fp': 53, 'fn': 32}

### Few Shot

=== FEW-SHOT (k=5) ===
{'precision': 0.3704, 'recall': 0.4348, 'f1': 0.4, 'tp': 20, 'fp': 34, 'fn': 26}

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD [/PROTEIN2] is also induced in response to amino acid depletion.
Gold: {'inducible', 'dependent'}
Pred: {'none'} | Raw='none'

Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.
Gold: {'recognize', 'promoter'}
Pred: {'recognize', 'holoenzymes'} | Raw='recognize, holoenzymes'

Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.
Gold: {'promoter', 'drives', 'dependent', 'expression'}
Pred: {'responsible', 'transcription', 'dependent'} | Raw='dependent, responsible, transcription'

Sentence: Three new [PROTEIN1] sigmaB [/PROTEIN1]-dependent genes (ydaE, [PROTEIN2] ydaG [/PROTEIN2] and yfkM) encoding proteins with still unknown functions were also described.
Gold: {'dependent'}
Pred: {'none'} | Raw='none'

Sentence: Transcription of the cotB, cotC, and [PROTEIN2] cotX [/PROTEIN2] genes by final [PROTEIN1] sigma(K) [/PROTEIN1] RNA polymerase is activated by a small, DNA-binding protein called GerE.
Gold: {'transcription'}
Pred: {'activated', 'transcription'} | Raw='transcription, activated'



***

##  Mistral-8x22b


***

## google/gemma-3-1b-it

=== ZERO-SHOT (gemma-3-1b-it) ===
{'precision': 0.0816, 'recall': 0.087, 'f1': 0.0842, 'tp': 4, 'fp': 45, 'fn': 42}

Sentence: In addition to the typical [PROTEIN1] sigmaB [/PROTEIN1]-dependent, stress- and starvation-inducible pattern, [PROTEIN2] yvyD [/PROTEIN2] is also induced in response to amino acid depletion.
Gold: {'dependent', 'inducible'}
Pred: {'transcription', 'depends'} | Raw='transcription, depends
 thiếu
嗔
 Chou
 Chou
 Chou'

Sentence: We overproduced and purified sigma(X) from Escherichia coli and demonstrate that in vitro, both sigma(A) and [PROTEIN1] sigma(X) [/PROTEIN1] holoenzymes recognize promoter elements within the sigX-[PROTEIN2] ypuN [/PROTEIN2] control region.
Gold: {'recognize', 'promoter'}
Pred: {'transcription', 'depends'} | Raw='transcription, depends
 thiếu
嗔
嗔嗔
嗔嗔'

Sentence: The sigmaB-dependent promoter drives expression of yvyD under stress conditions and after glucose starvation, whereas a [PROTEIN1] sigmaH [/PROTEIN1]-dependent promoter is responsible for [PROTEIN2] yvyD [/PROTEIN2] transcription following amino acid limitation.
Gold: {'expression', 'dependent', 'promoter', 'drives'}
Pred: {'transcription', 'dependsrly'} | Raw='transcription, dependsrly
ame throatsrly'

Sentence: Three new [PROTEIN1] sigmaB [/PROTEIN1]-dependent genes (ydaE, [PROTEIN2] ydaG [/PROTEIN2] and yfkM) encoding proteins with still unknown functions were also described.
Gold: {'dependent'}
Pred: {'transcription', 'depends'} | Raw='transcription, depends
 thiếu
嗔
 Chou
 Chou
 Chou
 Chou'

Sentence: Transcription of the cotB, cotC, and [PROTEIN2] cotX [/PROTEIN2] genes by final [PROTEIN1] sigma(K) [/PROTEIN1] RNA polymerase is activated by a small, DNA-binding protein called GerE.
Gold: {'transcription'}
Pred: {'transcription', 'depends'} | Raw='transcription, depends
 thiếu
嗔
嗔
嗔
嗔
嗔
嗔
嗔'


=== ONE-SHOT (k=1) ===
{'precision': 0.1837, 'recall': 0.1957, 'f1': 0.1895, 'tp': 9, 'fp': 40, 'fn': 37}

=== FEW-SHOT (k=5) ===
{'precision': 0.3556, 'recall': 0.3478, 'f1': 0.3516, 'tp': 16, 'fp': 29, 'fn': 30}


***


## google/medgemma-27b-text-it