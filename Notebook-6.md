# Design notebook entry

## Last week's critique

Last week, Jerry helped a lot with the default settings: line weight, shape color, background color and canvas size. In response to those suggestions, I have updated my ***set*** function so that users can change color and line thickness more convenient.

## Description
This week, I made many modifications to my project and discovered many bugs that some of them I still could not solve. I decided to give up the ***mark*** function because the project could not save the data so far. I also made some changes to the option input feature: I changed it to the default input value for the point and line class to make the ***set*** function easily implemented. Though all functions work well on my computer, the commands cannot be combined or recorded. That to say, each command is independent of others. Which made drawing a triangle impossible to do.
 
## Questions for you to answer
- What is the most important issue for your project? For example, what design decision do you need to make, or what implementation issue are you trying to solve?

As I mentioned before, all commands seem not continuous from each other. This week, my major focus will be on solving how to combine multiple commands. One solution, as I have started to try in Aug 27th commit, is to make parser parses the String and get a String[] of arguments in the main function. Another solution is to do what Teo does: user put their command in a text under a folder and the parser parses from the text.

- What questions do you have for your critique partner? What feedback can they give you that would help you the most?

Jerry, you know JAVA better than me. So what do you think about my first solution? Is that possible to do? Or you have a better solution?

- How much time did you spend on the project this week?

About 8 hours.
