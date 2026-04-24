# NarraPrev

## Project

### Goals

* Developping a sensible procedure for detecting narratives in naturally-occurring spoken conversations.
* Using that to estimate the prevalence of the narrative genre vs other genres.

### Theoretical Frame

Hypothesis is that narratives should not be the most prevalent speech genre. If true, it supports the idea that narrativity drives lexical richness and cultural evolution not simply because of its prevalence but because it is a particularly special type of discursive activity. The larger idea being these different projects is that narrativity is ultimately a pre/proto-linguistic human activity (rather than a linguistic epiphenomenon) that stems from the co-opting of different pre-existing neural structures in order to support the development of social cognition which in turns drives and co-evolves with language and larger narrative cognition and so on and so on.

### Data

The [Santa Barbara Corpus of Spoken American English](https://linguistics.ucsb.edu/research/santa-barbara-corpus-spoken-american-english) is a good starting point. It consists of naturally-occurring interactions recorded from people all over the US. It's small enough that a gold standard can be made for narrative. Good to develop and validate procedures so that they can be applied to larger data that may not be as well curated as this one.

It's structured in 60 interactions that I refer to as "chats" or "documents".

### A 1st Naive Procedure

I wrote a pipeline implementing a simple naive procedure so that it's easier explore things. It relies on 3 simple intuitions which form somewhat reasonable and measurable criteria that could discriminate narratives vs other genres.

1. Narratives are often characterized by a higher prevalence of the past tense.
    -  I implement this by computing the ratio of past tense use in a given chat.
2. Narratives often display a greater lexical richness (on of the points of my paper).
    - Here I used the Type-Token Ratio to estimate richness. Since there are often more than 2 speakers in a chat, I can't simply do a ratio. So what I do is I compute the entropy of the distribution of TTR across speakers. This implies that for example if everyone has the same lexical richness, then entropy is low, but if one person has a very high TTR and the others have a similarly low TTR, then entropy is high. Indeed, the one who is telling the story should have a significantly higher TTR compared to other speakers. Or maybe everyone is telling a story?
3. Narratives in speech are characterized by highly asymmetric turn-taking. The storyteller speaks a lot more often and longer than the others. 
    - Here I compute talking time per speaker and take the entropy of that distribution for the same reasons as before.

This gives me 3 dependent variables that I can try to use to do some unsupervised clustering to see what this looks like when I force it to classify text in 2 or 3 possible clusters. That's where I've stopped for now. I've done some spectral clustering and need to look at how it compares with the chats.

Later, a gold standard per chat should be made by simply looking quickly at the description and content of chats and choosing what kind of discursive genre they mostly are. Once that is done, logistic regression could be used for supervised learning.


#### Caveats
- I only look at chat-level metrics, but it would be natural to expect that different discursive genres may appear in one chat.
- My past tense ratio is applied chat-wise with speakers combined. It could also be operationalized per-speaker like the other metrics. I just thought that for now that may not be as relevant as it is for the others.
- There are other approaches to be considered in what narratives look like in speech and what they contain.


## To Do
- [ ] Compare the result of spectral clustering with the description of the chats
- [ ] Write a gold standard of the chats (which genre they mostly are)
- [ ] Read some more stuff about narratives (Labov etc)
- [ ] Have a think