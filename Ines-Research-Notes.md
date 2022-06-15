### Table of Contents:
* #### [Related Works](#related-works-1)
* #### [Existing Datasets](#existing-datasets-1)
* #### [Additional Resources](#additional-resources-1)
***

### Related Works
### [Counseling-Style Reflection Generation Using Generative Pretrained Transformers with Augmented Context](https://aclanthology.org/2020.sigdial-1.2.pdf)
Why this paper is relevant: provides insight into automatic creation of relevant and inquisitive reflections/responses to a patient's statements which elicit the continuation of the conversation 
* Based on a dialogue between a client and a therapist, develops a reflection from the therapist's perspective
* model built using generative pretrained transformer architecture
* use context augmentation techniques based on traditional counselling strategies
* the purpose of reflecting is to: focus on the patient, summarize what a patient says, confirm what a patient is expressing, move the conversation forward
* unlike other works, this paper focuses on automatically generating reflections rather than first analyzing a patient's emotional state and then interacting with the counselor to produce a response
* uses Generative Pretrained Transformer 2 (GPT 2) as the base model
* GPT 2 is useful for dialogue generation, in this case a reflection in response to a statement
* counselor-client dialogue context content is augmented by applying part-of-speech tagging using Stanford CoreNLP & English WordNet to produce rephrased utterances
* datasets used include the Motivational Counselling dataset which includes 276 conversations between therapists and patients and the Alexander Street Dataset which boasts 400 psychotherapy videos

### [Ask to Learn: A Study on Curiosity-driven Question Generation](https://arxiv.org/abs/1911.03350)
Why this paper is relevant: sought to generate questions that enrich knowledge or clarify aspects of previous dialogue (hence curiosity-driven). Authors created their own data, which can be useful example for us

### ["What makes a question inquisitive?" A Study on Type-Controlled Inquisitive Question Generation](https://arxiv.org/abs/2205.08056)
Why this paper is relevant: investigates the creation of deeper inquisitive questions based on an inquisitive question dataset

### Existing Datasets
* Motivational Counselling dataset 
  * collection of 276 counselling dialogues, including the topic of smoking cessation
* Alexander Street Dataset 
  * 400 psychotherapy videos and transcripts

### Additional Resources
* Previous work on this topic done by Prof. Rose and Fahad Almusharraf
  *  https://www.eecg.utoronto.ca/~jayar/pubs/theses/Almusharraf/FahadAlmusharraf.pdf
  * https://www.jmir.org/2020/11/e20251/