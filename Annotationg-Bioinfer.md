**Interaction Type Assignment Documentation**

This section explains how interaction types from the INO ontology were assigned to protein–protein interactions (PPIs) extracted from the BioInfer dataset. (https://github.com/bengisucam/PPI_datasets/blob/main/PROTEIN_INO/annotations.txt)

Each example includes:

- Identified trigger word(s)

- Selected INO interaction type

- Ontology identifier

- Confidence level

- Detailed reasoning

All examples below are derived from the following sentence:

_“alpha-catenin inhibits beta-catenin signaling by preventing formation of a beta-cateninT-cell factorDNA complex.”_

## Example 1

### Entities

**Protein 1:** T-cell factor

**Protein 2:** alpha-catenin

**Assigned Interaction Type**

**interaction_type:** inhibit

**interaction_type_id:** INO_0000124

**trigger:** inhibits

**confidence:** high

### Reasoning

The verb _“inhibits”_ explicitly describes the biological action of alpha-catenin. The sentence clearly states that alpha-catenin suppresses beta-catenin signaling by preventing the formation of the beta-catenin–T-cell factor–DNA complex. Because T-cell factor is part of this inhibited complex, the interaction between alpha-catenin and T-cell factor is classified as inhibitory. The INO ontology class inhibit (INO_0000124) directly corresponds to this relationship.

Example 2
Entities

Protein 1: T-cell factor

Protein 2: beta-catenin

Assigned Interaction Type

interaction_type: inhibit

interaction_type_id: INO_0000124

trigger: inhibits

confidence: medium

Reasoning

There is no explicit phrasing such as “beta-catenin inhibits T-cell factor” or vice versa. However, the sentence specifies that alpha-catenin prevents the formation of a beta-catenin–T-cell factor–DNA complex as part of an inhibitory mechanism. Thus, this PPI instance is inferred to be involved in the same inhibitory event. The confidence is set to medium because the inhibitory interaction is implied by context rather than explicitly stated.

Example 3
Entities

Protein 1: T-cell factor

Protein 2: beta-catenin (second mention)

Assigned Interaction Type

interaction_type: inhibit

interaction_type_id: INO_0000124

trigger: inhibits

confidence: medium

Reasoning

This case represents a repeated mention of the same beta-catenin–T-cell factor interaction within the same sentence. The biological context and syntactic structure are unchanged, and the complex formation being prevented still implies inhibitory regulation. As in Example 2, inhibition is inferred rather than explicitly described, justifying a medium confidence level.

Recommended Annotation Format

To ensure consistency, reproducibility, and clarity, the following JSON format is recommended for interaction annotations:

{
  "sentence": "...",
  "protein1": "T-cell factor",
  "protein2": "alpha-catenin",
  "trigger": "inhibits",
  "interaction_type": "inhibit",
  "interaction_type_id": "INO_0000124",
  "confidence": "high",
  "reasoning": "Explicit inhibitory verb indicates direct inhibition by alpha-catenin."
}


This schema provides:

A clean, machine-readable structure

Full traceability of annotation choices

Compatibility with ontology-based downstream tasks

A consistent foundation for automated evaluation or model training