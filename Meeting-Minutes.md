<p>* indicates meetings with Prof. Rose, the rest are internal team meetings</p>

<details>
  <summary>Thursday, 13 October 2022 </summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines, Prof.Rose

**Agenda** :
* We should split up roles
  * Valentina wants to be prolific.co expert
  * GPT-3 expert (0 shot especially)
  * GPT-2 expert
  * Hugging Face try not OpenAI
  * Fine tune using train 
  * Team Lead / Manager
  * Meha Gradio expert 
  * 0 shot gpt-3 can be used to generate curious questions
  * Need someone to make questions and someone to qa the label
  * Github repo for just good data


**Next Steps** :
* Update github

</details>

<details>
  <summary>Thursday, 18 August 2022 </summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines

**Agenda** :
* Decide when to meet Prof. Rose in early September - pick 2/3 dates and times
* Select time availabilities for recurring meetings during Fall Semester
* Write the first draft of Project Requirements
* Email Prof. Rose with all of the above info

**Meeting Notes** :
* Emailed Prof. Rose with time availabilities: Mondays 6-7pm, Thursdays 1-3pm, Fridays 5-7pm
* Created Project Requirements document https://docs.google.com/document/d/1qCyW_sXJu3lgFi0lKfNISXN5nfTgz4B8L1pxl70kYd8/edit?usp=sharing

**Next Steps** :
* Fill in the draft of Project Requirements and potentially meet on the 24th of August

</details>

<details>
  <summary>Tuesday, 16 August 2022 *</summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines, Prof. Rose

**Agenda** :
* Ask Prof. Rose our questions and generally improve our understanding of our project

**Priyanshi's Meeting Notes**:
* Curiosity 
  * generating general curiosity
  * given a statement given by a person, the goal is to ask questions about what they said 
  * create a series of questions based off of the response the person gave 
  * we are generating curiosity in the form of the questions we produce, not necessarily invoking curiosity in the person we speak to 
  * We could come with a list of questions, get responses, and then generate curiosity in the questions we ask the person
  * We will need to dwell a little but on the psychology of things when defending curiosity in a way we all agree so that we label the dataset  the same way 
  * we are looking to create questions that have curiosity
  * curious questions tend to start with why, what caused this, etc
* there is the question-answering NLP problem, the methods to solve this could be relevant to us 
* could use this textbook to help us (mainly the first 11 chapters) - https://web.stanford.edu/~jurafsky/slp3/
* create a page of what our project is, with a definition of curiosity as a starting point
* are we going to generate questions based on general text? or question answer sequence? 
* we should think about narrowing our area as opposed to an open area 

**Ines' Meeting Notes**
- can be general curiosity, not related to smoking, but we may want it to be related
- given a few statements (reaction to a stimulation to speak i.e. an opening question), ask questions related to  what they said that represent curiosity 
- need to build a machine that comes up with a series of questions
- machine should be curious about what person says, not person being curious/reflect on what machine asks
- want the computer to be curious
- "someone just told me this, give me a good question to ask"
- simple i.e. "what do you mean by x", reflective/curios "is this related to y that you mentioned before"
- we will curate a bunch of opening questions, and then get an answer, and then ask more CURIOS questions (reflect upon answer)
- need to define curiosity for our metric purposes and labelling purposes
-  need to define what questions exhibit curiosity
- our machine should be able to relate, associate, and reflect
- frame dataset as pieces of conversations rather than question answer sets
- the INITIAL question, could be our own or we could use GPT and judge which qs r best
- a general problem in NLP is the QA problem -> SQUAD 2 dataset
- given a paragraph, produce q and a
- given an answer to a q, produce another curios q
- are we going to generate questions from text, or generate a sequence
- will we narrow the area or not

**Valentina' Meeting Notes**
- Based on a human answer we want the computer to be curious about that answer and generate a series of relevant questions about it
- Create a bunch of static questions for introduction; gather human answers and then generate questions that exhibit machine curiosity towards the answers 
- Narrow the scope - talk about smoking or another topic as long as you have a precise setting will make things easier (research datasets before picking one)
- Question answering problem in NLP
- Write the project scope on one page with a definition of curiosity and narrow area of conversation down

**Next Steps:**
* need to give a selection of times for bi-weekly meetings during the semester 
* have our final internal meeting for the summer and consolidate our thoughts 
* write a one pager describing our project

</details>

<details>
  <summary>Thursday, 11 August 2022</summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines

**Agenda** :
* Individual updates on data research
* Brainstorming on how to define Curiosity
* Outlining questions for Prof. Rose
* Discuss the internal structure and organization

**Meeting Notes**:
* Defining curiosity:
* Questions: 
  * IMPORTANT to clarify: the goal is therapy/mental health or generating curiosity in general?
  * How do we want to define curiosity? We need to take into consideration some classifying criteria/metrics (e.g Made to Stick?)
  * Is the beginning of our conversation related to smoking? should we assume smokers that will use the chatbot are curious to engage in a conversation related to smoking and addiction?
  * Type of data/dataset i.e. format
  * Could we contact the Ph.D. student that worked on the previous chatbot?
  * An open-ended question about the model: do we need another model in addition to the generating model to evaluate curiosity?
  
**Next Steps:**
* meet on Tuesday 16, with Prof. Rose

</details>

<details>
  <summary>Monday, 25 July 2022</summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines

**Agenda** :
* Individual updates 
* Talk about the project and our ideas about possible approaches
* Planning out the next sprint tasks

**Meeting Notes**:
* Focus for the next 2-week sprint is to do research and individually propose a workflow for the project 
* The team will discuss the proposed workflows during the next meeting and collaborate to create a rough draft together
* We can run the plan by Prof. Rose during our next meeting with him and get his input on it
* The following are some examples of data workflows, we should try to be as detailed as is possible at this stage  
![Screen Shot 2022-07-26 at 1 37 04 PM](https://user-images.githubusercontent.com/49126997/181073786-1f3ab7da-d690-4f03-82e5-bd04308c4259.png)

https://www.researchgate.net/figure/Data-Flow-Diagram-for-the-CERTAIN-Automation-and-Validation-Project_fig1_273096706
* The goal is to start thinking about how we will implement things, when we say we want to create a dataset, what does the dataset look like? What is the model doing? How is it doing it?

**Next Steps:**
* Update task board 
* Next meeting is on August 5th 

</details>

<details>
  <summary>Friday, 15 July 2022</summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines

**Agenda** :
* Go over what we did, and the things we learned 
* Discuss next steps 
* Set new goals for the next week sprint 

**Updates**:
* Meeting was originally supposed to be on the 8th, it was moved to today instead 

**Meeting Notes**:
* Did updates

**Next Steps:**
* meet on July 22nd 

</details>

<details>
  <summary>Saturday, 18 June 2022</summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines

**Updates**:
* n/a

**Agenda** :
* Set some concrete goals for the summer 
* Update the timeline 
* Decide another time to meet with Prof. Rose during the summer to show our research 

**Meeting Notes**:
* Being more strict in our internal meeting so we are wasting time during and in planning it 
  * bi-weekly meetings during the summer to catch up and explain our progress to team
  * Valentina set up bi-weekly meetings on zoom, July 8th - Sept 9th
* meeting with Prof. Rose on Aug 1st 
  * try leading the meeting more so we are using the time productively
  * send Prof. Rose an agenda and list of questions a week in advance to make sure meetings are more structured
* created more concrete goals, will work in 2 week sprints and make new goals during internal meeting
  * all to-do items should be completed during the 2 week, backlog will be addressed during meeting to plan the next sprint

**Next Steps:**
* work on our goals on our tasks 
* meet on July 8th 
* Priyanshi will fix the timeline 
* Valentina will send the email to Prof. Rose for next meeting in August

</details>

<details>
  <summary>Wednesday, 15 June 2022 *</summary>
<br/>

**Attendees**: Prof. Rose, Valentina, Priyanshi, Meha, Ines

**Updates**:
* Set up the wiki, task boards, timeline

**Agenda** :
* Show Prof. Rose our wiki and timeline
* Revise a rough plan for the project timeline

**Meeting Notes**:
* Our current timeline has a dataset and then a model stage, Prof. Rose suggested we do those things in parallel
* There is the GPT-3 and other models that are able to talk given a prompt
* Look at a [paper](https://arxiv.org/abs/2005.14165) for GPT-3 about few-shot learning 
* Some other articles and papers related:
  * https://www.nytimes.com/2022/04/15/magazine/ai-language.html
  * https://www.nytimes.com/2020/11/24/science/artificial-intelligence-ai-gpt3.html
* Ones of these models could do curiosity, it could be a quick place to start with this as it does not require much data
* Reading papers tips:
  * read the title, and see if that makes sense 
  * then try the abstract
  * then try the introduction
  * might not want to read everything, read relevant parts 
* Learn as much on the NLP side before the term starts:
  * Hugging Face: https://huggingface.co/
    * Transformers: https://huggingface.co/docs/transformers/index
    * Spaces (has a lot of models that can be easily tried): https://huggingface.co/spaces
  * Gradio (classify pictures): https://gradio.app/
* Consider creating at least part of the dataset, not just finding one
* Question -> Answer -> Question (this second question is the one we are most interested in, to demonstrate curiosity)

**Next Steps:**
* We will continue working on our background research and learning about NLP 
* Set some concrete goals for the summer 
* Update the timeline 
* Decide another time to meet with Prof. Rose during the summer to show our research 
</details>

<details>
  <summary>Tuesday, 14 June 2022</summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines

**Updates**:
* Set up the wiki and task boards

**Agenda** :
* Catch up with each other's progress 
* Create a rough plan for the project timeline 

**Meeting Notes**:
* Everyone took different approaches to doing background research 
* Created a rough timeline for the project

**Next Steps:**
* We will continue working on our background research 
* Determine expectations for model and dataset during summer meeting with Prof. Rose
</details>

<details>
  <summary>Monday, 18 April 2022</summary>
<br/>

**Attendees**: Valentina, Priyanshi, Meha, Ines

**Updates**:
* Prof. Rose approved the project

**Agenda** :
* Review email together
* Decide summer date
* Send email to Rose
* Start proj management 

**Meeting Notes**:
* Decided Date for summer meeting - Wed, June 15th, 2022 - 5:15 PM (second week of June)
* Using GitHub for entire project management
* Group gmail: teamcuriosity2022@gmail.com
* GitHub Organization: https://github.com/Team-Curiosity-2022
* Team Introduction (Mini-Resume):
* https://www.canva.com/design/DAEaoR2FsCo/share/preview?token=AYQCKna7BHbxQ8_DW2w-4g&role=EDITOR&utm_content=DAEaoR2FsCo&utm_campaign=designshare&utm_medium=link&utm_source=sharebutton

**Next Steps:**
* Start on individual homework
* ECE324 lectures + assignments (specifically assignment 5)
* Look for papers on NLP and curiosity
* Update GitHub
</details>