# Designing the current prototype
By [Vita Chan](https://vita3825.myportfolio.com/teleoscope)

The telescope/constellation metaphor suggested that there were three major stages in the qualitative analysis user flow: 
     1. Querying documents
     2. Grouping/finding similar documents 
     3. Forming topics from documents
As a result, I decided to create a more sectioned interface in order to reflect the differentiated stages as well as the varying tasks that were associated with each phase. 
I first divided the originally infinite workspace into different sections so users could determine what they should be doing, and at what stage in the workflow they are currently at based on the area of the interface they are interacting with.

![](https://github.com/Teleoscope/Teleoscope/blob/a7067bdc0d579775659b805e7219a53d59e75e98/images/67b8b637-8294-443e-a5b9-6c6984ba2f87_rw_1200.jpg)

I also rearranged the document window to allow further differentiation and segmentation between the documents that were recommended by the NLP model and the documents that have been approved by the user.

![](https://github.com/Teleoscope/Teleoscope/blob/a7067bdc0d579775659b805e7219a53d59e75e98/images/187803a0-22b3-4203-aa42-b0d02511f5a7_rw_1200.png)

However, I was not entirely satisfied with the document window as the design felt particularly restricting when considering scenarios where a user might want to move an individual document between two windows. I was also having difficulties with creating the subsequent interactions for when topics would be formed from the approved documents.
When I presented these problems to my group, they suggested that I separate these components by allowing the individual documents to freely populate the workspace and therefore allow more flexibility. Additionally, the list of recommended documents should be its own window, separate from the approved documents.

![](https://github.com/Teleoscope/Teleoscope/blob/a7067bdc0d579775659b805e7219a53d59e75e98/images/ba8fa9d7-22ef-4fbc-a14e-7d99ceaf5f20_rw_1200.jpg)

While reiterating on the designs, the concept of 'favouriting' and 'hiding' documents became even unclearer to me, especially considering the new workflow that we had created. In the context of the original interface, these mechanisms were used to separate relevant documents from the dataset for easier access and to remove irrelevant documents. But this was changed when the NLP model was introduced so the user could provide positive and negative feedback to receive more accurate recommendations. 
There was value in both of these interactions which motivated me to consider including both of them in the prototype. But when these features were discussed amongst the group, there was always a lot of confusion regarding which interactions we were referring to. This was a sign to me that the differences were too subtle, and I therefore needed to reconsider the functions in order to  make them more distinct.

# Mapping the document flow
The three major stages identified in the workflow had naturally resulted in a document flow where documents progressed through different phases. Based on this information, I created a mapping of these different stages, and by doing this, I was able to address the confusion by organizing and identifying the appropriate document interactions at each stage.

![](https://github.com/Teleoscope/Teleoscope/blob/8e5450ecae9b45b46304ff92c54ac2bce5c7c6a5/images/602dbd08-f694-4560-bd88-e6a27a910e15_rw_1920.jpg)