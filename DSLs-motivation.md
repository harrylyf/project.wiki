According to a research made in 2014 by IDC, 18.5 million people knew at least one programming language, which made 0.3% of the earth's total population [1]. With the development of the technology, the computer is gradually transforming the way people work in many fields: mathematicians are using the computer to prove hypothesizes, scientists are using the computer to reckon their discovery, and financial tycoons are using the computer to calculate complex financial models. Thinking back to the day when the early generation learned the programming language: C, C++, Java, they would hardly believe the data showed above. The program is complex and hard that it requires a bunch of time to fully manipulate one language. So who opened the door of programming to the world? Domain Specific Languages (DSLs).

DSL, Domain Specific Language, is a language designed for the specific purpose within the certain field, or domain. Compared to those most common languages, DSL only contains limited features while developed to have comparatively simple expressions, in turn, provides a friendlier user experience. Though for most of the time our consciousness tells us the programming languages are complex, most of the languages existing in the world, including SQR, can be defined as DSL. In many cases, experts in certain fields needed to use the computer to simplify their daily work would choose to learn the special DSLs designed for their expertise. With that in mind, the potential market for DSL is untold. It is worth spending time digging into the DSLs and uncovering its mysterious veil.

The implementation of the DSL will improve the efficiency for those domain experts, the people working in a certain domain with limited programming knowledge. For them, DSL is a strong and powerful tool to use. There are several occasions when DSL is perfectly suitable to implement. First, the user, or the domain expert, doesn't know how to program. The reason for developing the DSL is for the computer to understand domain experts’ needs while programmer certainly does not need. Second, the code’s clearness. DSL code needs to be clear in a way which has to be easy to read as well as less redundancy. If the DSL code is hard for other domain experts to read, such DSL has no difference with the General Purpose Language (GPL). Third, the code has to be as much like as Nature Language. Unlike GPL, which runs a program with data and operations, DSL runs a program with nouns and verbs. Because most DSLs are descriptive [2], in order to improve its expressive ability, it is necessary for language implementer to make the DSL as much alike nature language like English as possible. 

In developing a DSL, the first thing languages implementers will do is go to a domain expert and try to understand the professional terminology and the way expert constructs a command. Implementer needs to add fluency to the DSL so that the nouns and verbs fit together. Then implementer will decide whether to use internal or external DSL. The difference between the two forms of DSLs is whether it has a host language. If the DSL is internal, it is necessary for the implementer to remove the host flavor. In Scala example, implementers most likely choose to use the *“chaining in OOP”* technique to remove the host flavor, as well as omitting the “.” from method calls. Other techniques including infix operators, (re)defining operators, *pre-* and *postfix* operators and literal extension [3].  Unlike internal DSL, which is built on top of the host language, external DSL has its own grammar and operators. A good example of external DSL is **[Graphviz](https://www.graphviz.org)**: *Sample Code*
```
Graph {  
  a -- b;  
  b -- c;  
  a -- c;  
  d -- c;  
  e -- c;  
  e -- a;  
}
```
it does not like any existing GPL while the code, like all other DSLs, is easy to understand. One thing language implementer needs to keep in mind is that DSL has to get as much close as possible to the domain problems, to eliminate unnecessary indirection and complexity [4]. The output of the above sample code is [here](https://graphs.grevian.org/resources/static/images/example1.png). A well-designed DSL has to contain a rational and proper grammatical form. Take **ContextFree** as an example, this language covers expressions limited in generating certain pattern images. One example code: ```shape Blossom {CIRCLE [size 2] loop 6 [r 60] LeftOrRightFlower [size 0.4 y 3]}```[5]
 turns out to be easily understandable even without knowing anything about this language in prior. The grammar and function names are all daily words like circle, square and curve. These features make ContextFree a good tool for domain experts. 

As mentioned before, despite the fact that the idea of DSL does not have much heat based on *Google search*, the potential of DSL is great. DSL can be seen as a bridge which connects implementers and domain experts. In that way, the domain experts can best use their ability to solve problems in their familiar language. 



### References
1. "How many people on earth know computer programming?", Quora. Accessed August 10, 2018. https://www.quora.com/How-many-people-on-earth-know-computer-programming.
2.  “Domain-specific Language.” Wikipedia. June 19, 2018. Accessed June 20, 2018. https://en.wikipedia.org/wiki/Domain-specific_language.
3. https://pioneer-dsl-2018.github.io/class/DSLs_Internal.pdf
4. Fowler, Martin, and Rebecca Parsons. Domain-Specific Languages. Addison-Wesley, 2011.
5. John.  “Context-free.” GitHub. Accessed June 20, 2018. https://github.com/MtnViewJohn/context-free/wiki.