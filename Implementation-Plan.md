**Preliminary step**: play around with GPT-3 on Hugging Face and Google Colab
* Study transformer architecture, input & output
* Regenerative models 

1. Draft an initial set of static questions we could use as initial question
2. Get approval from the ethical board to collect data for research purposes [REBs](https://research.utoronto.ca/ethics-human-research/research-ethics-boards) - [DERC](https://research.utoronto.ca/ethics-human-research/ethics-review-course-based-research)
   * Ask admin or course instructor about the process to get approval 
   * Submit the paperwork 
3. Develop a dataset
   * Select an existing dataset and try importing it on Google Colab
   * Create a dataset using prolific.co (depending on funding)
   * Create a dataset using responses to the initial set of static questions collected from friends and family via Google Forms (depending on ethical board approval)
   * Processing (clean & augment) the dataset so it is consistent regardless of the source 
   * Need to add example curious questions
4. Train simple baseline models and test them
   * Plain/0-shot/few-shot gpt-2 
5. Train and test GPT-2 or GPT-3 model on Google Colab
   * CNN can be used to classify if a follow up question is curious or not
6. How to fine tune GPT-2/3 : fine tune final connected layer (if we get access to parameters)
7. Creating a front-end web page to showcase the project results to the public, could use:
   * [Gradio](https://gradio.app/)
   * From scratch using React, etc.