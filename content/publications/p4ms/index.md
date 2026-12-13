---
title: "P4Ms: Privacy Measurements for Multistage and Multimodal Models"
authors:
- Bartłomiej Marek*
- Antoni Kowalczuk8
- Om Thakkar
- Adam Dziedzic
- Franziska Boenisch

date: "2026-12-03"
doi: ""

publishDate: "2026-12-03"

publication_types: ["paper-conference"]

publication: "The Fortieth AAAI Conference on Artificial Intelligence (AAAI 2027)"
publication_short: "AAAI 2027"

tldr: "We introduce P4Ms, a synthetic-PII benchmark across five LMM training stages and three modalities, and audit 158 models: leakage peaks after multimodal adaptation, vision and speech leak more than text, and defenses trade off utility or leave remaining PII more exposed."

abstract: "Training a large multimodal model (LMM) involves several stages and different types of data. Privacy studies of pretrained large language models (LLMs) tell us little about how these stages and modalities affect leakage. We introduce Privacy Measurements for Multistage and Multimodal Models (P4Ms), a benchmark dataset that places synthetic personally identifiable information (PII) in five training stages across text, images and speech. We adapt a membership inference attack to test whether a model was trained on a particular piece of personal information. Using this method, we conduct the first empirical privacy audit across training stages and modalities on 158 LMMs trained with P4Ms. We find the highest leakage after the final multimodal adaptation stage, with vision and speech leaking more than text. The direction of a cross-modal attack also matters. Visual queries expose more speech training data than speech queries expose visual training data. Greedy decoding recovers up to 42.0% of the PII, with extraction rates rising sharply after several epochs of little or no extraction. We test defenses on the models with the highest leakage. Scrubbing can leave a subset of PII with higher observed membership inference leakage, while model-level defenses offer modest protection at a cost to utility."

tags:
- Privacy
- Multimodal
- LLM
- Membership Inference

featured: true

links:
  - name: Project
    url: 'https://sprintml.com/P4Ms/'
    icon_pack: fas
    icon: globe

url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: 'https://sprintml.com/P4Ms/'
url_slides: ''
url_source: ''
url_video: ''

projects: []
slides: ""
---

{{< callout note >}}
**AAAI 2027 — Main Track**
{{< /callout >}}
