## Last week's critique
Jerry mentioned that the unclarity on my variable names. In response to that, I was working on the parser last week and tried to split the original phrases into two parts. Ex.: *DrawWithRuler* => *Draw with ruler*. I believe space can help users to understand the code. 

Another suggestion on manipulating shapes is intriguing. So I plan to add a new verb called ***Change***. However, due to the fact that I haven't much finished the *Draw* command, this new feature will be implemented this week hopefully.

## Questions for you to answer
- What is the most important issue for your project? For example, what design decision do you need to make, or what implementation issue are you trying to solve?

So far Last week's problem still exists, which burns my most of time on researching. I learned that the ***case match*** only returns one output. So what I did before in ***interpreter.scala*** does not work. One possible way to solve that is using a list which contains all output actions. However, my trail was failed due to its complexity and other mystery grammar issues. So I decided to do the parser first and see what it will lead me to. Then there is another problem. When I try to put ```import scala.util.parsing.combinator._``` , the font is gray (it is not imported). The scala version I have on my computer is 2.12.6. I googled how to import library but still could not solve the problem.

- What questions do you have for your critique partner? What feedback can they give you that would help you the most?

Can you check my grammar design in *parser.scala* and give me some suggestions?

## How much time did you spend on the project this week?
About 7 hours. 2 hours on doing research on ***case match*** grammar. 3 hours on doing the *external_DSL lab*. 2 hours on working on my project (mainly googleing how to import the parsing library).