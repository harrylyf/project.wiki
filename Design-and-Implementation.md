## Language design
- How does a user write programs in your language (e.g., do they type in commands, use a visual/graphical tool, speak, etc.)?

In general, users type in commands to write programs in my language. They are asked to type down each steps with necessary details for program to run. The closest example will be Picobot in which users simply call each step for the robot to sweep.

- What is the basic computation that your language performs?

The basic computation is the drawing. My language provides users a better, easier, more straight-forward channel to draw what they have learnt in Geometry class.

- What are the nouns, verbs, adjectives, and adverbs in your language?

 - Nouns: line, point, arc, circle, center, length, step
 - Verbs: draw, mark, connect, repeat, set, delete
 - Adjectives: angle, side, end, distance, color
 - Adverbs: counterclockwise/clockwise

- What kind(s) of input does a program in your DSL require? What kind(s) of output does a program produce?

My program takes several steps called by users and returns a image filled with lines, circles and other geometry elements. 

- Error handling: How can programs go wrong, and how does your language communicate those errors to the user?

The programs can go wrong in multiple ways including wrong grammar, impossible definition and false structure. My language will contain error codes with instructions on how to fix it. In addition, I will make a tutorial page available for users.

- What tool support (e.g., error-checking) does your project provide?

My project will provide a tutorial page with most possible errors and solutions. In addition, it will have necessary grammar hints when users are typing.

- Are there any other DSLs for this domain? If so, what are they, and how does your language compare to these other languages?

Yes, Matlab and Walframe Alpha are two of the most influencial DSLs for this domain. However, those two DSLs concern bigger problems like economic models. My language has a more user-friendly grammar and is more Domain Specific.

## Example computations

```Scala
DrawWithRuler(Point(0.5, 0.5), Point(0.7, 0.5)) 
```
If I run this program, I will get a line with the starting point at (0.5, 0.5) and ending point at (0.7, 0.5). 

```Scala
DrawWithCompass(Point(0.5, 0.5),0.5,Rotation(0,70,CW))
```
If I run this program, I will get an arc with the center at (0.5, 0.5), radius of 0.5. The arc will rotate from 0 degree to 70 degrees clockerwise.

*Ultimately*, once I finished most implementations on basic calls. I will try to make the code more simpler like what we did on Picobot. The examples above should be like this (or in a better form):

```Scala
DrawWithCompass Point(0.5, 0.5) 0.5 Rotation 0, 70, CW
```

## Language implementation
(This page will be updated along with my process)

- This language will be an external implementation. Because the language itself is considered complex to users. I want users to have their expected result with less, or zero, efforts on language itself.

- The host language will be ***Scala***. My professor is more famaliar with Scala compared to other languages, so I can get more help from him. Besides, Scala is the language I learnt from the class so I myself is also more famaliar with Scala.

- Any other significant syntax design decisions would be updated in the future.

### An overview of the architecture of my system
For my language, I have front-end, middle-end and back-end. The front-end is where users type their steps. The middle-end is where the program *sorts* users code's verbs, nouns and adjectives into certain **classes** or **case classes**. The back-end is where the program finally *translates* users code into host language and runs for the result.
