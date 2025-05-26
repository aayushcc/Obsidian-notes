
**True Creativity** 
Models do not have true creativity. The LLM's work by remixing the words based on probability as we have seen before. For creativity we need certain properties like understanding, emotion and experiences. AI cant have that. It doesn't have self-reflection. If I try to become creative I could write something new by myself even if someone has already done it, I don't need to see it. However all AI will do is smartly mix some words that make it look creative, but isn't.

**Hallucination**
LLM's are prone to making stuff up. Can range from minor inconsistencies to completely fabricated bs. Can be divided into:
1. Sentence contradictions(Contradicting itself in the same run) 
2. Prompt Contradiction(giving opposite answer like prompt=write good review, answer the restaurant was shitty)
3. Factual Contradiction: Saying wrong facts(Water is made up of carbon and iron)
4. Non Sensical: Talking out of context, stuff that has no place in the same answer

**Why:**
1. Data quality: When question is out of scope of the training data or the training data is from inaccurate sources like reddit where people can be wrong. AI can't see what's accurate or not, It'll pump out whatever it's fed. Improvement on reasoning qualities reduce hallucinations on LLMs.
2. Generation Method: Different generation methods like beam search, sampling, Reinforcement learning, max likelihood estimation are the solutions but introduce their own tradeoffs. 
3. Input Context: This is more like a man made error. When enough context is not provided or the wrong context is provided, AI will give the answer that is simply wrong for the user.

**Reduce Hallucination:**
1. Clearer and specific prompts
2. Active Mitigation strategies: Settings of LLMs that control the parameters of LLMs during generation. Example: Temperature Parameter
3. Multi-Shot Prompting: Giving multiple examples for specific tasks. Useful for those tasks like writing code, articles, etc.

**No True Memory:**
They do not remember past conversations unless set with such feature. Only remember the context of the current conversation up to a certain limit.

![[Pasted image 20250517134550.png]]