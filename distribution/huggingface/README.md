---
language:
- nb
pipeline_tag: token-classification
tags:
- pii
- privacy
- norwegian
- research
---
# REHT Norwegian PII classifier pair — research record

Two locally trained experimental Norwegian clinical PII classifiers, total serialized weight artifact 1,421,402 bytes. Training: 910 synthetic UNN records, disjoint halves. Inference is CPU-local. This is not an LLM and is not validated for real clinical text. Nynorsk performance has not been independently established.

Paired evaluation on reused synthetic datasets (670 texts; 2,360 annotated spans): classifier union 2,133/2,360 (90.38%); Rampart existing whole-word adapter 1,033/2,360 (43.77%); full research pipeline 2,276/2,360 (96.44%). Full-span coverage ignores whitespace. Not independent blind validation, not an anonymization or safety guarantee. Three incompletely masked texts passed the research pipeline's gate. No Runa comparison. Public preview browser extension uses Rampart and rules, not these classifiers.

Results and methods: https://github.com/rrglab/reht-privacy-shield/tree/main/research

Weight distribution status: withheld pending explicit clarification from the dataset rights holders. https://github.com/UNN-SPKI/Nor-DeID-SynthData/issues/1

No model weights, source corpus, or derived vocabulary in this research record. No public model repository has been created on Hugging Face. Publishing the weights requires documented redistribution permission and a write-authorized account. Do not infer a model license from this metadata.
