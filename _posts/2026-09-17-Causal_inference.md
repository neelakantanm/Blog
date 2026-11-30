---
layout: post
title: "Causal inference"
date: 2026-09-17
comments: true
---
I love reading about statistical paradoxes. The usual classics like [Berkson's paradox](https://en.wikipedia.org/wiki/Berkson%27s_paradox), [Simpson's paradox](https://en.wikipedia.org/wiki/Simpson%27s_paradox) and the [Monty Hall problem](https://en.wikipedia.org/wiki/Monty_Hall_problem) are part of my all-time favorites. For a while, I had been trying to learn more about such statistical paradoxes, and I found a whole list of such ostensible "paradoxes" that occur in statistical analysis. Here is a list of some of the major ones: [statistical paradoxes](https://en.wikipedia.org/wiki/Category:Statistical_paradoxes). The conundrum I had was that most of the time I understood the solution to these riddles once the statement of the paradox was shown to me, or in the worst-case scenario I could quickly verify the solution once it was shown to me. However, I didn't have a clue as to why such paradoxes existed, or when one can expect to encounter such a fault in our intuition when doing statistical analysis of raw data. This eventually led me to the book *The Book of Why* by Judea Pearl.

<img src="{{ '/assets/css/images/thebookofwhy.jpg' | relative_url }}" style="display: block; width: 250px; max-width: 100%; height: auto; margin: 1rem auto 0;">

It was truly an enlightening experience learning about the "causal revolution" as Pearl puts it. Let me start by stating the three rungs of causal inference as defined by Pearl in the book: Rungs 1, 2 and 3 are "association", "doing" and "imagination" respectively. You might have heard about the common phrase in statistics, "correlation does not imply causation". This difference between correlation and causality is what the three rungs discern. 

* The first rung is about correlation; for example, computing $$P(X\mid Y), P(Y\mid X)$$ and $$ P(X, Y)$$ (joint distribution) for two random variables $$X, Y$$. Observe that computing these probabilities doesn't require you to understand whether $$X$$ is the cause of $$Y$$ (or vice versa). For example, say $$X$$ is the random variable "smoking", and $$Y$$ the random variable "lung cancer" (by abuse of notation we will also use variables $$X, Y$$ to denote the events smoking = True, lung cancer = True respectively). So, we can ask questions like "how correlated are smoking and cancer?", "what is the probability that you have lung cancer given that you have been smoking?", "what is the probability that you have been smoking given that you have lung cancer?" etc. 

* The second rung is about more than just correlations. Continuing the previous example, in the second rung, we want to ask questions like "what is the probability that you have lung cancer given that you have been forced to smoke?". Observe that this question cannot be answered by just finding conditional probabilities $$P(X\mid Y)$$ and $$P(Y\mid X)$$. It was a big debate among statisticians and doctors in the mid-twentieth century whether "smoking causes cancer or not". Renowned statistician Ronald Fisher was a proponent of the idea that there might be a smoking gene in humans that makes them want to smoke [^gene]. So, it could be that the smoking gene causes cancer, and that smoking is just a mediator between smoking gene and lung cancer. Therefore, one cannot claim that $$P(Y\mid X)$$ is the same as $$P(Y \mid \textrm{do}(X))$$. This is one way to see why we cannot simply answer the questions in rung 2 just by looking at the distribution of $$X$$ and $$Y$$; one needs to have a world model that relates the two variables. In other words, it is important to know how the data was collected to answer questions in rung 2. Pearl introduces a $$\textrm{do}$$ operator to denote the doing action (see [do calculus](https://en.wikipedia.org/wiki/Do-calculus)), i.e., $$\textrm{do}(X)$$ denotes the operation "do smoking". So, we are interested in the probabilities like $$P(X\mid \textrm{do}(Y)), P(Y\mid \textrm{do}(X))$$ in rung 2. Observe that it is not ethical to force someone to smoke for a decade or so to collect data to see if smoking actually causes cancer. This was one of the major reasons why statisticians and doctors were stuck in limbo as neither could the statistics of the data help nor could the doctors collect the relevant data to resolve the issue [^causalungcancer].

* The third rung is the highest rung, the rung of imagination or the rung of counterfactuals. In this rung, we want to ask questions like "suppose Bob has been smoking and has lung cancer, what is the probability that Bob would have lung cancer had he not smoked for the past thirty years?". So, you are imagining a world that is different from what is factually true, i.e., we want to compute $$P(Y_{\neg X}\mid X,Y)$$, where $$Y_{\neg X}$$ denotes the event "would have lung cancer had he not smoked". The standard theory of probability is not equipped to handle such situations, and asking to compute $$P(Y_{\neg X}\mid X,Y)$$ might even seem ridiculous to someone who is formally trained in probability theory. However, we humans compute and imagine such situations in our mind all the time. Again, the probabilities $$P(X\mid Y), P(X\mid \textrm{do}(Y)), \cdots$$ are not sufficient to answer such questions. We won't get into the intricacies of solving such counterfactual questions here though; an interested reader can read about it in chapter 8 of Pearl's book.

<img src="{{ '/assets/css/images/rungsofcausality.webp' | relative_url }}" style="display: block; width: 300px; max-width: 100%; height: auto; margin: 1rem auto 0;">

## Causal AI
<<<<<<< HEAD
Now, I am going to expound on some of my confusions regarding the question of whether the current frontier AI models have causal inference capacity like us humans or not, i.e., to which rung of causal inference do these models belong to? From the interviews and lectures I have seen online, Judea Pearl [^JPinterview] and Elias Bareinboim [^EBlecture] (a student of Judea Pearl) believes that current AI models don't have any causal inference capacity from rung 2 and 3. I definitely I agree with the idea that any amount of data cannot answer causal questions about the data itself. Here is a simple example to see this. Suppose $$X$$ and $$Y$$ are two random variables that are each $$0$$ or $$1$$ with equal probability, and they agree $$90%$$ of the time. There are two very different ways nature could have produced this data. In world A, $$X$$ causes $$Y$$: we toss a fair coin to get $$X$$, and $$Y$$ copies $$X$$ but gets flipped with probability $$0.1$$. In world B, it is the other way around: $$Y$$ is the coin toss and $$X$$ is the noisy copy. Both worlds give exactly the same joint distribution $$P(X,Y)$$, so no amount of data can tell them apart. But they give different answers to the rung 2 question. In world A, forcing $$X=1$$ drags $$Y$$ along with it, so $$P(Y=1\mid \textrm{do}(X=1)) = 0.9$$. In world B, $$Y$$ doesn't care what we do to $$X$$, so $$P(Y=1\mid \textrm{do}(X=1)) = 0.5$$. Observe that $$P(Y=1\mid X=1) = 0.9$$ in both worlds, but it equals $$P(Y=1\mid \textrm{do}(X=1))$$ only in world A. To answer the rung 2 question, you need to know which way the arrow points, and that information is simply not in the data.  
=======
Now, I am going to expound on some of my confusions regarding the question of whether the current frontier AI models have causal inference capacity like us humans or not, i.e., to which rung of causal inference do these models belong? From the interviews and lectures I have seen online, Judea Pearl [^JPinterview] and Elias Bareinboim [^EBlecture] (a student of Judea Pearl) believe that current AI models don't have any causal inference capacity at rungs 2 and 3. I definitely agree with the idea that any amount of data cannot answer causal questions about the data itself. Here is a simple example to see this. Suppose $$X$$ and $$Y$$ are two random variables that are each $$0$$ or $$1$$ with equal probability, and they agree 90% of the time. There are two very different ways nature could have produced this data. In world A, $$X$$ causes $$Y$$: we toss a fair coin to get $$X$$, and $$Y$$ copies $$X$$ but gets flipped with probability $$0.1$$. In world B, it is the other way around: $$Y$$ is the coin toss and $$X$$ is the noisy copy. Both worlds give exactly the same joint distribution $$P(X,Y)$$, so no amount of data can tell them apart. But they give different answers to the rung 2 question. In world A, forcing $$X=1$$ drags $$Y$$ along with it, so $$P(Y=1\mid \textrm{do}(X=1)) = 0.9$$. In world B, $$Y$$ doesn't care what we do to $$X$$, so $$P(Y=1\mid \textrm{do}(X=1)) = 0.5$$. Here is a short simulation:

```python
import numpy as np
rng = np.random.default_rng(0)
N = 1_000_000
>>>>>>> 35346fff4589161e44f02672101c45a69867f75b

In the case of LLMs, the data corresponds to almost all of the literature avaliable on the iternet. In fact, for our puproses in the blog, we can safely assume that this will cover quite a larg chunk of all the literature produced by humanity. The questions we want to answer 

<<<<<<< HEAD
=======
# World A: X causes Y
xA = rng.integers(0, 2, N)
yA = noisy_copy(xA)

# World B: Y causes X
yB = rng.integers(0, 2, N)
xB = noisy_copy(yB)

# The data looks the same in both worlds
print(yA[xA == 1].mean(), yB[xB == 1].mean())   # 0.90, 0.90

# Now force X = 1 in both worlds
yA_do = noisy_copy(np.ones(N, dtype=int))  # Y still copies X
yB_do = rng.integers(0, 2, N)              # Y ignores X
print(yA_do.mean(), yB_do.mean())          # 0.90, 0.50
```


Observe that $$P(Y=1\mid X=1) = 0.9$$ in both worlds, but it equals $$P(Y=1\mid \textrm{do}(X=1))$$ only in world A. To answer the rung 2 question, you need to know which way the arrow points, and that information is simply not in the data.
>>>>>>> 35346fff4589161e44f02672101c45a69867f75b

[^gene]: Fisher was right to some extent. There is indeed a gene that increases smoking tendency: https://www.newswise.com/articles/genetic-connection-to-cigarette-smoking
[^causalungcancer]: See Chapter 5 of Pearl's book to learn about the resolution of this issue using causal diagrams. 
[^JPinterview]: [Judea Pearl interview](https://www.youtube.com/watch?v=FleTXB1fAcQ&t=4397s): In this interview Judea Pearl claims that modern LLMs are merely summarizing the information from the internet. 
[^EBlecture]: [Towards Causal AI: From Mechanism to Understanding](https://www.youtube.com/results?search_query=IPAM+UCLA). In this lecture Elias gives a few examples where he prompted a chatbot with some questions to which its response didn't show enough causal understanding. However, I wasn't able to replicate any of the examples successfully, at least with ChatGPT Astra and Claude Fable. I am quite skeptical of these examples.  