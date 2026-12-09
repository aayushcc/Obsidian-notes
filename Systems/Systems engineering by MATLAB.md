  
# Part 1: What is Systems Engineering

Systems engineering is about how we can develop complex projects that meets objectives in an efficient way.

Efficient as in:
1. We're trying to **minimize unnecessary work or rework**
2. Catch errors or defects early in the design
3. Effectively communicate between all of the key participants in the program so that everyone is working towards the same common goal (Applicable when multiple people/teams are involved)

Systems engineering is a process that we can use to develop something that is too complex to design and build as a single monolithic entity.

Typically it starts as a vague or small idea that isn't clearly defined and putting form to it(as in scope).

It's about understanding the interaction of system with the outside world as a whole as well as the interaction of it's components with each other.

It's about guiding the engineering process so that the system can be defined in such a way that it can be implemented while ensuring it meets the project goals.

---


![[Pasted image 20261206101055.png]]
#Fig1_Project_needs
Stakeholders: Drivers and Creators of the project and it's objectives.
Project Management: Acts as middle management
Engineers: Need well defined yet flexible project objectives. They perform the real design and implementation steps. 
Systems Engineering: Makes sure the needs of all of he groups are met.

---


![[Pasted image 20261206102224.png]]
#Fig2_Steps_of_sysems_engineering

- We start with a nebulus idea 
- We create some concepts and discard those which don't meet the project objectives through analysis and simulation
- Usually those concepts are too complex and are decomposed into smaller components, Those components are also defined properly. 
- Those individual components are further broken down again and again until those components are simple enough for us to understand how to engineer them
- After designing and building, systems engineering is also about ensuring that each components do what they are supposed to do.
- We integrate them and ask the same question for the integrated components. Again and again.

In each of those above steps, there is interaction between the three bodies back and forth in #Fig1_Project_needs. Hence, that figure is not a linear progression, but an iterative one. 

##### Challenges of systems engineering:

1. Are these the right components logically, functionally and physically?
2. Do they meet the needs of the higher system?
3. Are they compatible with each other?

To help us with those challenges there are tools that help us model, simulate and analyze those systems so that we can find design issues sooner. 
We also have a set of standard milestones and review cycles to ensure that we're not proceeding in a design that cant be implemented or wont meet a specific need.

Simple projects don't need systems engineering, while complex ones absolutely do. Anything in between kinda depends on the system, there simply isnt a one size fits all systems engineering solution or process.

The video shows 2 examples using and without using systems engineering which is also valuable so please go back time to time to rewatch it.


# Part 2: Towards a Model-Based Approach

Systems engineering helps find balance between Stakeholder needs, Management needs and Engineering needs. Imbalance between them will result in failure of the project.

That's why we need to optimize the process by making good decisions over the course of the project.

Optimization here means we're trying to find a working solutions. not the best solution we can find. 

![[Pasted image 20261207093650.png]]

#Fig3_Branching_of_concepts

To find the best solution we have to venture into every path there is possible. And for that we need perfect knowledge about each and every decision step/stage. That is highly redundant and inefficient as we'd need to completely discuss all the possibility of the 1st decision even before making it. 

There are many viable options, not the best but good enough. We simply are looking for one viable option and in the process trying not to venture too deep into any dead ends and have to backtrack. 

How do we do that then?

#### Exploring the option space

First is to rely on domain experts. People who have already built those systems. Whats being researched and whats available are also important questions to ask. 
If our team has experience building a helicopter, then it would be a safe choice. 

However, we should not be biased by that kind of thinking: not believing an option is viable just because it hasn't been done before. Due to which we keep on building same kind of thing over and over again. We can take their insights from their experience but cannot imply choose the said concept just because of that. 

Systems engineering workflows try to address this by getting us to really consider the problem we're trying to solve before thinking about a specific implementation. 

![[Pasted image 20261207122339.png]]
Form is implementation here.


Different options give different tradeoffs, we sacrifice something to gain something. This decision making process is called **Trade Study**.

![[Pasted image 20261207122638.png]]

#Fig4_Trade_study_table

The problem with a Trade Study is that how can we know any required information for comparison during this early stage of design. 

Two options:
1. Explore every options in #Fig3_Branching_of_concepts which requires perfect knowledge of every thing -> so impractical
2. Make assumptions, follow your gut -> using knowledge and experience, agan impractical as we're always doing something new.

This is where modeling comes in.
**Model** is an approximation of reality. 
They can take the form of:
1. Physical Models
2. Mathematical models
3. Behavior Diagrams
4. Architecture Diagrams
5. Or some other types 

We make models for aerodynamics which provides us with estimates to make a decision. 
To solve the trade study issue, we take a part of he system and approximate it for our options/concepts. That can hep us decide to choose a concept. After we have committed to it, we can go further as shown in fig below. 


![[Pasted image 20261207132013.png]]
#Fig5_Next_level_trade_study

After making the decision, the next level trade studies begin again as shown in above figure.
Modeling = Approximation -> we approximate reality/system/part_of_system using modeling.

The richness of our model is directly proportional to the complexity and importance of problem.

![[Pasted image 20261207132650.png]]
#Fig6_Models_are_more_than_approximations



# Part 3: The Benefits of Functional Architectures


We're going to build a functional architecture of a Toaster...

![[Pasted image 20261207133642.png]]
#Fig5_architecture_types 
![[Pasted image 20261207133818.png]]#Fig6_Decomposition_of_architecture

A single function represents stakeholder needs. That function is decomposed into smaller functions that take some portion of the responsibility of the parent function. 

To achieve those functions, some logical components are required. 

The functions are grouped if they achieve same higher level goals or are related to each other in some sort of way. 

![[Pasted image 20261207135705.png]]
#Fig7_Basic_functional_architecture

Here, what we can see in the diagram is suitable for any type of toaster. However, the function Set Toast Level cannot be added carelessly, at this state the stake holder needs are under-specified. 
This is how the back and forth between the engineering team and stakeholders occur. 

It is also important to understand that functions need to be clear of any implementation details. 

Tools can be used to make complex architectural diagram filter out irrelevant functional blocks for a specialization. An electrical engineer doesnt have to know about the mechanical parts, at least for now.

But whats the difference between stakeholder needs and requirements?
Requirements are something that accomplishes one or more of the stakeholder needs

# Part 4: An Introduction to Requirements

A requirement consists of:
1. What it needs to accomplish
2. No 1 is worth doing
3. A way to validate that no 1 actually accomplishes no 2

##### Types of requirements:

1. Functional
2. Performance
3. Constraint
4. Environmental
5. Human factors
6. Safety 
7. etc....

##### Validity of a requirement

![[Pasted image 20261207142446.png]]

Each requirements by itself can look valid. But for it to be actually valid, it needs to be able to fit the two conditions below (read carefully there are numerous requirements packed):

1. It must be something we want to levy
	It should either help or actually achieve one or more Stakeholder needs. It needs to be consistent with all the stakeholder needs.
	The second requirement is invalid because it cannot be mapped to any stakeholder needs and it conflicts with the -fit on the counter requirement 

2. It must be clear, concise and unambiguous. Only one thought, interpretation and doesn't contain any unnecessary information. It cannot be vague like minimize, maximize or user-friendly. What does minimize mean? Research it and then produce the corresponding requirements until it is verifiable. Remove or revise those requirements. 

3. Requirements should not have implementation. What and How only. Unless we dont want flexibility due to laws.


##### Traceability 

After a requirement is validated, we allocate them into an implementation. And vice versa. Now we have different components of system as designs and its corresponding requirements.
This helps us to:

1. Audit requirement list to see if we missed designing anything
2.  Audit for each design -> justification for each design through its corresponding requirements
3. Helps us design a verification test ass those implementation needs to satisfy/accomplish their corresponding requirement


Now, implementation shouldn't be included in the requirements until and unless it helps us go further in the decomposition of lower level requirements. We can choose a concept of an implementation which still has freedom as in, a machine type may be chosen but it's specifics still aren't. 


# Part 5: Some Benefits of Model-Based Systems Engineering


![[Pasted image 20261207145133.png]]


Systems engineering isn't a list of well defined requirements that the stakeholders throw at domain experts and then they simply build it.

There will be back and forth as we have seen in previous examples where input from domain experts(engineers) are needed to refine the requirements which is needed to move further ahead in the development process.

So it's more of a gradient process. On top of that, different components move at different speeds due to their varying complexity, procurement, or unknowns. Component 7 is an example where they simply choose a concept because researching would be a lot of hassle. 

![[Pasted image 20261207145722.png]]

We also use already existing components. So the process becomes opposite for those. We need to ensure that those component's requirements are accounted for, the input for those components exist on the system and the interfaces are compatible with the system. 

![[Pasted image 20261207150016.png]]
Systems engineering basically guides this process so everything doesn't fall apart because it so complex and makes sure project objectives are being fulfilled. Makes sure that people, components and system design are compatible with each other.


![[Pasted image 20261208082338.png]]

For any function in the model, it has been designed in consistency with the rest of the system. It may care for flexibility but not anything that is incompatible with any stakeholder needs.

This model may be made by middle level management. To break this model down even further, the domain experts need to get involved.

However, the experts can use any of the functions as a starting point, instead of guessing anything. In that case, since the function is already consistent with the system, starting with the same said function ensures the broken smaller functions or components(or implementations) stay consistent with the said system itself. 

For a function like "Convert EE to TE", the experts need to start trading possible implementations. Now it helps with choosing any implementation that may be inconsistent with the unit that the other function or the rest of the system uses or is simply outright physically incompatible to install.

**Interface violations is the term or problems we should be aware of, and these kinda models help with that**

Same can be said for models of components we have decided to use, instead of building it. So we import the components and check the consistency(interface, constraint).

The point is that we catch them before going further into the design. Hence, rework avoided!!!


Simulation also helps with meeting performance needs (in software it could be cpu load, memory needed to run, lags, etc). 


MODELS CAN ALSO BE THE IMPLEMENTATION ITSELF. 