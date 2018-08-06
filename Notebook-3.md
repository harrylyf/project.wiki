## Last week's critique

Last week, Jerry brought up a very insightful suggestion: instead of saying draw with ruler, draw line can be much simpler and understandable. Yes, definitely! I have already changed it in *parser.scala*. I will also continue having conversations with my domain experts(my friends at Zhejiang University) to check my grammar's clarity.

## Description
This week, I was working on implementing parser based on professor's guidance. I have finished all the grammar design for this language showed in *parser.scala*. I tried to implement most features given the experience in the *external-lab*. However, during the process, I was having trouble implementing ```pointname ::= <identifier>```. I could not make the parser parse **(0.1, 0.1)** into type **point**. Besides, the ```number    ::= <number>``` also troubles me. I will send a detailed report to the professor through Schoology later today.

## Questions for you to answer
- What is the most important issue for your project? For example, what design decision do you need to make, or what implementation issue are you trying to solve?

Still, the most important issue for my project would be parser. I plan to finish all the work on parser this week and start to optimize earlier next week to keep up with the schedule. 

- What questions do you have for your critique partner? What feedback can they give you that would help you the most?

Can you read through my grammar design showed in *parser.scala* and give me some feedback? (Add/delete some features, grammar issue, completeness)

- How much time did you spend on the project this week?

More than 8 hours. (like last week, most of the time was spent on getting familiar with scala grammar and java parser grammar)