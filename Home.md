Welcome to the Structured Programming wiki!
# Managing Requirement
  What is the primary purpose of the software? The answer varies depending on whom you ask. The majority of answers will be, Software is about implementing requirements in order to automate otherwise a manual process. From a programme manager or a business leader's point of view, this seems to be the correct answer. Ultimately it's all about the return on investment(ROI). So they tend to give more focus on managing the requirements and understanding the details and nuances of the concrete use case in hand.
# Managing Complexity
  But for an architect, it is about managing the complexity. He/She has more parameters to think about other than the concrete use case in hand. He should be able to extract just the essence of the requirement (Abstraction) in order to identify the pattern of the problem. He/She should be able to search in his tools box to see if anything is readily available or something can be adaptable in order to solve the problem(Architecture and design patterns). He should be aware of the fact that every requirement has transient nature, which means the software should be able to cope with future changes in the requirements(Scalability).
# Power of Abstraction 
 Implementing software in terms of abstraction will significantly help an architect in managing complexities effectively. Abstractions help him to think about the problem clearly, in other words, it gives better clarity on the complexity. A solution for an abstracted problem ends up in creating reusable components. Hence enhancing his tools box by adding the new tool he just discovered, helping him ready for future similar use cases.

# Reusable Components
  The abstracting process helps us to decompose higher-level abstraction into much simpler lower-levels of abstractions and hence discovers newer abstraction. This generates much simpler smaller reusable components. This is the top-down approach and it happens in the analysis part of problem-solving. The end result of the process is potential candidates for smaller, simpler reusable components. Now our synthesis process starts. This is the bottom-up approach. Here we try to discover different connectors using which these smaller reusable components can be fitted together. Again the power of abstraction helps us to identify the natural connectors (APIs) for the parts. We iterate over both top-down and bottom-up phases several times before settling down with the essential set of reusable components. Once those parts are available, it is a relatively easy process to build complex software from those parts. 

# Scalability
  If we succeed in identifying the essential abstractions(reusable components) and the natural uniform connectors (APIs) between them, then we are ready to address the scalability of the software. Usually, it is just a replacement of one smaller component for another one. We should not underestimate the power of having a generic connectors to achieve this. 

# Connectors
  Identifying reusable components is only a half of the story. The remaining half is in identifying the essential set of connectors between them. The smaller the set is the better. The more general the connector is the better.  It is better to explain the concept with an example.
In mathematics we make complex computational expressions just by using +,-,*,/,d/dx and integral operators. These operators are so generic that it takes arbitrary expression involving the same operator as its operands. Thus we can build complex expressions from lesser complex ones in a recursive manner using those generic operators. As we all know, how powerful mathematics is in encoding the world's complex natural phenomena in an expression. 

# Structured Programming 
 Identifying well defined, concise set of generic operators is the key to express the complex world in a human-readable format. This applies to software as well. The fathers of computer science already knew about this. As with every other discipline, computer programs started with ad-hoc language semantics and unstructured programming practices. The "Go to" statements were Omni present in the software. This results in spaghetti code.  Human has to run the code in their brain, as computers do, to understand a programme. It was a nightmare to modify part of the code in those days. Thus the computer scientists invented a new programming paradigm "Structured Programming". One of them(Dijkstra) declared that the "Go to" statement should be considered harmful. 

A well structured program should have the following qualities

* Use of abstraction as building blocks
* Recursive decomposition of the program
* Locality of reasoning
* Code blocks with one entry and one exit point
* Soundness and completeness

# Functions
  When I discussed reusable components I did not mention how it is represented in software. Functions are fundamental blocks of abstraction. Functions give names for abstractions. Thus we make vocabularies for abstractions.  
A well-defined pure function gives a better locality of reasoning. The word "pure" is very important here. It tells that the function has no side effects and it consistently gives the same output for the same inputs. Though the purity of a function is not mandated in structured programming, from the locality of reasoning point of view it is very important to obey the purity principle. 
A reusable component in its concise form should obey single functionality principle. If we have pure concise functions, it is context insensitive and always does the same semantic computation irrespective of the values of its arguments or the time at which it is called. Then the name of the function becomes the name for an abstraction. Thus we get a named abstraction that we can talk and reason about. 
A function follows single entry and single exit principles of structured programming. When you call a function it always enters through one door. and it is always returned to the caller in the same manner, Exit via exception may or may not violate this rule. It depends on how we use exceptions. 

# Revisiting Connector
I talked about function as foundational blocks of abstraction. But I did not tell you how we can connect different functions to make a value-added software program. In the case of functions, the operator that is used for connecting two or more of them is determined by the function's interface. The Genericity of a function is dictated by the rules of the language in which the function is implemented. For Eg: we cannot define a generic "add" function that adds two integers,  two real numbers, or two complex numbers using "C". Even though "C" prohibits defining reusable generic abstractions, it is far better than the assembly language that does not mandate any structured programming principles. 
However, in C++ we can define generic abstraction as template functions. Function signatures are declared generically, It is not tied to any particular type. The function parameters just need to obey/satisfy the concepts(constrains) required by the function implementation. In the case of our "add" function, the concept is simply the existence of an addable interface. The generic add function can take any type that satisfies the addable constraint, whether it be int, float, complex or string, it does not matter. 
The add function may look trivial to you but I took it as an example to talk about the generic reusable components. With these simple facilities, we can easily connect multiple functions to describe complex computations such as below
```
 auto res = add(complex(8,6),
                 mult(complex(5,7),
                     div(complex(2,3),complex(3,5)));
    
 auto res = add(std::string("Hello"),std::string("world"));
```
Even though the above code looks far better in terms of combining reusable components in a structured manner to make a complex computation, it has some flaws.
1. It is eagerly computing the results, which may not be suitable in some scenarios.
2. The computation is not readily re-usable for another set of parameters unless we wrap it in another function. This pollutes the namespaces.
3. We need to read backwards to understand the flow of control which is counter-intuitive especially when the chain becomes longer.

In modern C++, functions can be easily defined as first-class objects using lambdas. That means we are not limited to using the function's interface as connecting operators. Since functions are first-class objects we can pass them around as if they are values, for example, as arguments and return values of another function. This opens the door for creating higher-order functions. This enables us to create anonymous complex computational structures from smaller parts, that can be reused multiple times in local scope ( No need to create a new named function in the global namespace). You can evaluate these functions lazily when values are needed by the programme( Avoids unnecessary computation). You can define an external operator for connecting(stitching) functions together. Thus you are no more limited by function signature for defining connectors. Chaining functions using external operators gives an intuitive left-to-right flow of control.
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
You can see the complete code [here](https://github.com/abhilashraju/StructuredProgrammingDemo).

It is debatable if everyone like the above style of coding. Though it may look an overkill for a trivial example as above, do remember that func1 and func2 are reusable computing objects now. It does not immediately produce values. You should evaluate it to produce values(Lazy evaluation). It can be reused as much as possible. Moreover, I can use it in other expressions to create further complex computational objects. Thus func1 and func2 become building blocks for further complex computational structures. 

When you encounter a complex problem, decomposing it into the essential reusable generic components and providing a generic mechanism to connect them will help in long-term maintainability, scalability and performance fronts. 

Whatever I wrote here is not a new or recent discovery. It has been used for ages, Unix shell scripting is a good example of the above style of coding. Why I wrote this now is because I wanted to introduce you to another topic "Structured Concurrency". There are several articles and blogs written about it already. Think about writing a concurrent programme in the above style without using any kind of synchronisation primitives and spatial/temporal reasoning complexities. Wouldn't it be nice?. I will write about it in my way in another blog. Before that, you can see my [Bongo](https://github.com/abhilashraju/Bongo) library as a reference. This library exposes sender-receiver style APIs for Rest based concurrency Applications. 
