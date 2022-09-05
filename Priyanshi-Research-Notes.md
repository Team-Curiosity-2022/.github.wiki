### Table of Contents:
* #### [Related Works](#related-works-1)
* #### [Existing Datasets](#existing-datasets-1)
* #### [Additional Resources](#additional-resources-1)
***

### Related Works

-  [Inquisitive Question Generation for High Level Text Comprehension](https://aclanthology.org/2020.emnlp-main.530/)
   -  generating curiosity-driven questions when reading through a passage of text
   -  uses the GTP-2 model to generate questions 
      -  GTP-2 is a deep neural network model provided by OpenAI that can 
         - translate text
         - answers questions
         - summarize passages
         - generates text output

-  [Stay Hungry, Stay Focused: Generating Informative and Specific Questions in Information-Seeking Conversations](https://aclanthology.org/2020.findings-emnlp.3/)
   -  implementing question generation in a chatbot scenario where the questioner is not given context on where the answers are drawn from 
   -  must rely on the conversation history to generate questions 
   -  problem setup:
      -  two agents (teacher and student) engage in a topic of discussion 
      -  teacher has access to private information 
      -  student must acquire knowledge while relying on the conversation history and asking questions on the topic of conversation 
   -  implemented a model for the student by training a sequence-to-sequence model
      -  seq2seq models are a special class of Recurrent Neural Networks 
      -  BiLSTM: to model shared information
      -  hierarchical LSTM encoders: encode conversation history 
         -  BiLSTM - feed question and answer pair 
         -  unidirectional LSTM: pass pair representations in order of conversation
      - LSTM decoder with attention to topic and conversation history: to generate questions

-  [It Doesn’t Hurt to Ask: Question-Asking Increases Liking](https://www.hbs.edu/ris/Publication%20Files/Huang%20et%20al%202017_6945bc5e-3b3e-4c0a-addd-254c9e603c60.pdf)
   -  "we identify a robust and consistent relationship between question-asking and
liking: people who ask more questions, particularly follow-up questions, are better liked by their conversation partners." (pg.1)
   -  asking questions makes a person appear more understanding, validating, and caring 
   -  these findings are based on a series of experiments conducted in the context of a speed dating
   -  classified questions in the following categories: follow-up, full-switch, partial switch, mirror, rhetorical, and introductory (pg.10)
      -  ![Screen Shot 2022-06-14 at 11 04 50 PM](https://user-images.githubusercontent.com/49126997/173728013-7d74e044-2255-476a-a7b7-3c6dd460a6e9.png)
      -  follow-up questions resulted in increased responsiveness and liking more than any other type of question 

-  [#MeTooMaastricht: Building a chatbot to assist
survivors of sexual harassment](https://arxiv.org/pdf/1909.02809.pdf)
- [Designing Personality-Adaptive Conversational Agents for Mental Health Care](https://link.springer.com/article/10.1007/s10796-022-10254-9)
 
### Existing Datasets
- [SNAP: Counseling Conversation Analysis](http://snap.stanford.edu/counseling/)
   - “SMS texting-based counseling service where people in crisis (depression, self-harm, suicidal thoughts, anxiety, etc.), engage in therapeutic conversations with counselors. The data contains millions of messages from eighty thousand counseling conversations conducted by hundreds of counselors over the course of one year.” 
-  [The Standford Question Answering Dataset (SQuAD)](https://rajpurkar.github.io/SQuAD-explorer/)
   - "reading comprehension dataset, consisting of questions posed by crowd workers on a set of Wikipedia articles, where the answer to every question is a segment of text, or span, from the corresponding reading passage"
-  [Unanswerable questions for SQuAD](https://aclanthology.org/P18-2124/)
   -  "over 50,000 unanswerable questions written adversarially by crowd workers to look similar to answerable ones."

### Additional Resources
-  Tess by X2ai: A mental health chatbot that is providing help to 29 million people currently. 
   - May be good to look into to better understand dataset generation and models implementation process.
