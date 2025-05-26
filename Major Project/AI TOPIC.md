	
So instead of just training models from scratch, my friend Sushant Niraula has introduced me to GenAI. The point is to improve Generative AI's, as they have done so much for us. (I literally passed 3 subjects using AI). I like the fact that aside from GenAI being a big part of the world which obviously gives bigger job opportunities, we're trying to improve it just because it has helped us so much, we like it and we want to support it.

Now whatever the project may be, the main focus is definitely going to be reducing the limitations of GenAI. They are: 
![[Pasted image 20250516222009.png]]

Hallucinations =  Making shit up in the absence of facts

GenAI covers everything that's generative and AI(obviously). It has wide types of models and architectures. More details on: https://medium.com/@social_65128/the-comprehensive-guide-to-understanding-generative-ai-c06bbf259786


Since this is still a new concept to me on a technical level, I'll spend some time exploring it more.

Facts that look important to me:
1. So GenAI is a subset of Deep Learning.
2. ANN =  Artificial Neural Network, DNN=guess..
3. The main point of GenAI and why it's so special is that, it does what humans were supposed to do.
4. LLM is a type of GenAI. They are ell basically the webisites(hosting the LLM's) I visit most during exams.
5. LLMs are specially designed to predict the probability of a word or sentence based on the words that come before it, allowing them to generate coherent and contextually relevant text.
6. Mainly uses deep learning techniques to understand patterns and context in text data to predict probability of next word in the sequence.

So for project's problem statement, we have to focus on improving genAI by reducing its limitations(tyo mathi ko chaar ota matra haina hai). We could go two ways:
1. Focusing on reducing genAI's limitation for overall LLM, wherever it's used.
2. Same but the solutions are sector oriented, so the LLM overcomes it's limitation in that specific sector. 

I'd love to straight jump on the limitations but I need to at least see what's under the hood. And how they work. It's always a good ideas to know how something works. I don't want to be limited to LLM's, but we will see. 
1. First I'll do some research on how they work. 2 to 3 types.
2. Then I'll focus extensively on the limitations and challenges with introduction to their solutions.
	1. Model Limitations (Hallucination, Bias, Safety, Controllability):tyeiy mathi ko 4 ota
	2. Efficiency and Deployment: Expensive to runn (computationally)
	3. Data Challenges: Bad data + difficulty to get em for niche subjects
	4. Evaluation: Evaluation metrics not good enough
	5. Building Agents and Tool Use: 
		More details on gemini :-)


**Understanding GPT3**
It's the publicly accessible version of ChatGPT3.5. GPT=Generative Pretrained Transformer. These models are trained on a huge amount of text or code before releasing it for use. It has made billions of connections between the words in that text and can produce a reasonable continiuation. ![[Pasted image 20250517065753.png]]

Major takeaway: All ChatGPT does is add one word at a time to a prompt. 

Alignment: Just training isnt enough. The GPT's should value what the user values. Their word selection should align with helpfulness, truthfulness and harmfulness. 
![[Pasted image 20250517071005.png]]
Policy is the brain of AI agent. For X situation in Y state do Z.
PPO(Proximal Optimization Policy) is a smart way to update policy in Reinforced Learning where it keeps the policy near the initial one.
In Step 3: The agent makes an output to a prompt. The reward model gives a reward value and the policy is updated using PPO.

*Neural Networks and Transformers*


![[Pasted image 20250517072836.png]]![[Pasted image 20250517072855.png]]![[Pasted image 20250517072925.png]]
This is how it chooses the next work, how does it do that though?

For a sentence it's generated, it breaks the input(the existing sentence is the input, the next word is the output) into bunch of little pieces called tokens:
![[Pasted image 20250517073157.png]]For image or audio, token could be little patches of that image or chunks of sound.
then:
![[Pasted image 20250517073348.png]]The vectors encode the meaning of that token. 

These now series of vectors are passed through an ***Attention block*** which allows them to talk to each other and update their values. This is important  for context. The same word can mean different things in different sentences, well the attention blocks make sure that the vectors are different for when its used with other tokens. 

The its passed through ***Multilayer Perception***(also called feed forward layer) : It's like asking a series of question to each vector and updating their respective answers based on the questions.(No talking between vectors here)

These two steps are repeated over many times hoping that the essential meaning of the passage has been baked onto the last vector in the sequence of token. Now we perform a certain operation on that last vector that produces a probability distribution over all possible tokens(like every words there are) that might come next. ![[VS--YouTube-TransformershowLLMsworkexplainedvisuallyDL5-5’35”.jpg]]

Now a random seed is applied and that's basically it. For it to be used as an Ai model, the users prompt is used to choose what a helpful AI bot might choose for the next word.

The in depth process is explained here: https://www.youtube.com/watch?v=wjZofJX0v4M
A lot of info is missing but this will do for now, if more info is needed just research or watch the video completely.

Transformer is a type or combination of neural networks. The one we discussed is Transformers that is mainly for LLM's. For other models, other NN's may be required to be studied.

[[How to use models through API]]

Now we focus on the limitations and technical hurdles of GenAI:
[[Limitations]]

Some Project ideas: [[Ideas]]
