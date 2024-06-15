# Learning Outcomes for COM5013:

### 1️⃣: Identify the performance of algorithms when run on a data structure.
### 2️⃣: Evaluate which data structures and algorithms are appropriate for a brief.
### 3️⃣: Implement data structures and algorithms in one or more object-oriented language.

# Assignment Task:
1. Write a 1000-word report that justifies your choice of data structures and algorithms for your chosen scenario (2️⃣), having compared their performance of potential options with Big O notation (1️⃣). (**50%**)
2. Implement the chosen data structures and algorithms in a programming language (Python or other), with commit history tracked on GitHub, in addition to testing of features (3️⃣). (**50%**)

_Please note that tutors will want to view progress made on this assignment in class. This is both an opportunity to provide you with formative feedback before the official submission, and also to confirm authorship. Furthermore, your commit history should show your development and debugging activities. Marks will be lost for failure to provide a commit history._

# Marking criteria and guidance: 
## Introduce your chosen scenario (5 marks)  
You should give a brief introduction to your chosen scenario, including the key features and requirements for users. For your inspiration, examples could be:
* A ‘contacts’ app that stores details (names, phone numbers, postal address etc), in which users can search via these details.   
* Email exchange server for an organisation with 500 staff members. 
* A University library that holds thousands of books, journals and other media items. Users need to be able to locate books, take them out and return them by a specified date (of the library loan). 
* Simulation of train arrivals and departures on Zone 1 of London Underground network.
* Social media network which simulates the ability for user profiles to log in, post and follow/add friends

## Consider potential options (10 marks) 
Given that there is no ‘best algorithm’ for every circumstance, consider and discuss a range of alternative choices your project. For example, consider how you will resolve collisions in a hash map; is it advantageous to use separate chaining, or open addressing? Alternatively, if you need to sort data, which algorithm is most suitable relevant to the size of data structure? Is Merge Sort appropriate for a list of 200 contacts? Vice versa, is Bubble Sort the best choice for a dataset of a million rows? Any sources cited in this report should be in Harvard Referencing style. Please refer to authoritative sources such as those listed in the **COM5013 Reading List**.

## Identify correct performance of algorithms on data structures (15 marks)
As you consider which data structures and algorithms to implement, you should consider a range of potential options. You should refer to typical operations with Big O notation measurements. This will enable easier comparison of these operations. Furthermore, you should also consider how performance can vary between the ‘best case’, ‘worst case’ and ‘average case’. Remember to use Harvard Referencing style when you cite sources that inform the discussion.

## Justify your chosen selection of data structures and algorithms for your implementation (20 marks)
As you consider alternative approaches, giving performance measurements in Big O terms, you should also consider how they would ‘fit’ with the context (ideas/features/requirements/environment/other factors) of your project.
For example, a hash map may offer the fastest access to elements (assuming no collisions of course), however, your project scenario may not require maps or hashing functionality. Likewise, you may side with linked lists due to the need to insert and remove data from the middle of the data structure. These are examples of making choices based on your context. Not only is advantageous to think through your solution before development, but the ability to justify choices based on contextual factors is a valuable skill, which this assignment aims to develop. 

