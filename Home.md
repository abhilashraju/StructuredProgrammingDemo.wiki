Welcome to the Structured Programming wiki!
# Managing Requirement
  What is the primary purpose of the software? The answer varies depending on whom you ask. The majority of answers will be, Software is about implementing requirements in order to automate otherwise a manual process. From a programme manager or a business leader's point of view, this seems to be the correct answer. Ultimately it's all about the return on investment(ROI). So they tend to give more focus on managing the requirements and understanding the details and nuances of the concrete use case at hand.
# Managing Complexity
  But for an architect, it is about managing the complexity. He/She has more parameters to think about other than the concrete use case at hand. He should be able to extract just the essence of the requirement (Abstraction) in order to identify the pattern of the problem. He should be able to search in his tools box to see if anything is readily available or something can be adaptable in order to solve the problem(Architecture and design patterns). He should be aware of the fact that every requirement has transient nature, which means the software should be able to cope with future changes in the requirements(Scalability).
# Power of Abstraction 
 Implementing software in terms of abstraction will significantly help an architect in managing complexities effectively. Abstractions help him to think about the problem clearly, in other words, it gives better clarity on the complexity. A solution for an abstracted problem ends up in creating reusable components. Thus enhancing his tools box by adding the new tool he just discovered, helping him ready for future similar use cases.

# Reusable Components
  The abstracting process helps us to decompose higher-level abstraction into much smaller levels of abstractions and hence discovers newer abstraction. This generates much simpler smaller reusable components. This is the top-down approach and it happens in the analysis part of problem-solving. The end result of the process is potential candidates for smaller, simpler reusable components. Now our synthesis process starts. This is the bottom-up approach. Here we try to identify the ways in which these smaller reusable components can be fitted together. Again the power of abstraction helps us to identify natural connectors (APIs) for the parts. We iterate both top-down and bottom-up phases several times before settling down with the essential set of reusable components. Once those parts are available, it is a relatively easy process to build complex software from those parts. 

# Scalability
  If we succeed in identifying the essential abstractions(reusable components) and the natural uniform connectors (APIs) between them, then we are ready to address the scaleability part of the software. Usually, it is just a replacement of one smaller component for another one. We should not underestimate the power of having a generic connector(APIs) in order to achieve this. 

# Connectors
  Identifying reusable components is only a half of the story. The remaining half is in identifying the essential set of connectors between them. The smaller the set is the better. The more general the connector is the better.  It is better to explain the concept with an example.
In mathematics we make complex computational expressions just by using +,-,*,/,d/dx and integral operators. These operators are so generic that it takes arbitrary expression involving the same operator as its operands. Thus we build complex expressions from lesser complex ones in a recursive manner using the generic operators mentioned above. We all know how powerful mathematics is in encoding the world's complex natural phenomena in an expression. 

# Structured Programming 
 Identifying well defined, concise set of generic operators is the key to expressing the complex world in a human-readable format. The same is applicable to software as well. The fathers of computer science already knew about this. As with every other discipline, computer programmes started with ad-hoc language semantics and unstructured programming practices. The "Go to" statements were Omni present in the software. This results in spaghetti code.  Human has to run the code in their brain, as computers do, in order to understand a programme. It was a nightmare to modify part of the code in those days. Thus the computer scientists invented a new programming paradigm "Structured Programming". One of them(Dijkstra) declared that the "Go to" statement should be considered harmful. 
Structured programming practices should have the following qualities

* Use of abstraction as building blocks
* Recursive decomposition of the program
* Locality of reasoning
* Code blocks with one entry and one exit point
* Soundness and completeness

# Functions
I have already talked about the first two properties in this article.  I discussed reusable components, but I did not tell about how it is represented in software. Functions are fundamental blocks of abstraction. The function gives a name for an abstraction. This helps us to reason about a software programme.  A well-defined pure function gives a better locality of reasoning. The word pure is very important here. It tells that the function has no side effects and it consistently gives the same output for the same inputs. Though the purity of a function is not mandated in structured programming, from the locality of reasoning point of view it is very important to obey the purity principle. A reusable component in its concise form should obey single functionality principles. If we have such functions, it is context insensitive and always does the same semantic computation irrespective of the values of its arguments. Then the name of the function becomes the name for an abstraction. Thus we get a named abstraction that we can talk and reason about. 
A function has a single entry and single exit point. When you call a function it always enters through one door. and it is always returned to the caller in the same manner. 
A function implements its behaviour using a simple control structure. We never use the goto statement within the function to arbitrarily jump to another location in another function. We always use well-defined control statements such as loops(Repetition), if(selection) and for. Thus a function exhibits the soundness and completeness properties of structured programming.   

# Revisiting Connector
I talked about function as fundamental blocks of abstraction and as a representation of the reusable component. But I did not tell you about how different functions can be connected. In the case of functions, the operator that is used for connecting two or more of them is dictated by the function's interface. How generic a function can be is dictated by the rules of the language in which the function is implemented. For Eg: we cannot define a generic "add" function that adds two integers,  two real numbers, or two complex numbers using "C". Even though "C" limits defining reusable generic abstractions, it is far better than the assembly language that does not mandate structured programming principles. 
However, in C++ we can define generic abstraction as template functions. Function parameters are declared in a generic manner . The parameter just need to obey the concepts required by the function implementation. In the case of our "add" function, the concept is simply the addable interface. So the generic add function can take any type that has an addable interface, whether it be int, float, complex or string does not matter. 
The add function may look trivial to you but I took it as an example to talk about the generic reusable components. With these simple facilities, we can easily connect multiple functions to describe complex computations such as below
```
 auto res = add(complex(8,6),
                 mult(complex(5,7),
                     div(complex(2,3),complex(3,5)));
    
 auto res = add(std::string("Hello"),std::string("world"));
```
Even though the above code looks far better in terms of combining reusable components in a structured way to make a complex computation from its parts, it has some flaws.
1. It is eagerly computing the results, which may not be suitable in some scenarios.
2. The computation is not readily re-usable for another set of parameters unless we wrap it in another function that takes a different set of parameters. This pollutes the namespaces.
3. We need to read backwards to understand the flow of control which is counter-intuitive especially when the chain becomes longer.

In modern C++, functions can be easily defined as first-class objects using lambdas. That means we are not limited to using the function interface as connecting operators. Since functions are first-class objects we can pass them around as if they are values, for example, as arguments and return values of another function. This opens the door for creating higher-order functions. This enables us to create anonymous complex computational structures from smaller parts, that can be reused multiple times in local scope ( No need to create a new named function in the global namespace). You can evaluate the functions lazily when values are needed by the programme( Avoids unnecessary computation). You can define an external operator for connecting(stitching) functions together. Thus you are no more limited by function signature for defining connectors. Chaining functions using external operators gives an intuitive left-to-right flow of control.
```
    auto eval2= just(complex(1,3))
                    |[](auto v){return complex(5,6)+v;}
                    |[](auto v){return complex(1,2)*v;}
                    ;                
    auto v2= evaluator(eval2);
    printf("%d+i%d\n",v2.real(),v2.imag());
    //prints -12+i21
    auto eval3= just(std::string("hello"))
                    |[](auto v){return v+"world";}
                    |[](auto v){return  "{"+v+"}";}
                    |[](auto v){return  "<B>"+v+"</B>";};

    printf("%s", evaluator(eval3).data());
    //prints <B>{helloworld}</B>
```
You can see the complete code [here](https://github.com/abhilashraju/StructuredProgrammingDemo)
It is debatable if everyone like the above style of coding. But believe me, it may look an overkill for a trivial example as above. But real software is not this simple. When you encounter a complex problem, decomposing it into the essential reusable generic components and providing a generic mechanism to connect them together will definitely help in long-term maintainability, scalability and performance fronts. 
Whatever I mentioned above is nothing new or recent discovery. In fact, it has been used for ages, Unix shell scripting is a good example of the above style of coding. Why I wrote this now is because I wanted to introduce you to another topic "Structured Concurrency". There are several articles and blogs written about it already. Think about writing a concurrent programme in the above style without using any kind of synchronisation primitives and spatial/temporal reasoning complexities. Wouldn't it be nice?. I will write about it in my way in another blog. But you can see my [Bongo](https://github.com/abhilashraju/Bongo) library as a reference. 
