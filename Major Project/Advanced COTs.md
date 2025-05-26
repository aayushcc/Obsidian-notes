
1. Vanilla: Just simple basic prompt. Just the question.
2. Chain of thought(COT) : Question but with extra command to show the step by step reasoning.
3. Self-Consistency: We basically do COT but with different temperatures. Then we compare the answers and whichever is the most repeated will be chosen as the answer.
4. Ensemble refinement:
		1.We do few shot COT(Few shot COT is simply cot but with examples on how to solve the problem, zero-shot COT is without examples). We create this type of prompt.
		2. Then we vary the temperature to get the output with the reasoning steps.
		3. Save all of that.
		4. Create a new prompt that has the original prompt with the question with also the multiple reasoning steps
		5. Then ask the model to read all of that and produce a more refined explanation and a final answer. 
		6. Repeat up to step 5 a few times and do democracy just like self consistency.
5. Auto-COT: For few shot COT, the examples must be chosen, good examples manually. This automates that process. The process of Auto-COT seems confusing and not much of good results.
6. Complex COT: Few shot COT is kind of applied here. The idea is, if the model can solve complex tasks, it can even do simpler tasks. So the examples given are most complex ones. Then we do sampling(by varying temperature) and pick the answer with the most reasoning steps and apply democracy among them.
7. Program of thought: The idea is that, model has to think and calculate at the same time. Model might mess up the calculation. So instead of asking it to give an answer we tell it to write the program that solves this problem. Then we get the answer externally by running in python.