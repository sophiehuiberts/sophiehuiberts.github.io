+++
title = "The empirical content of theory"
hasmath = false
hascode = false

date = Date(2026, 12, 30)
tags = ["blog","theory"]

rss_title = title
rss_description = "What does progress look like?"
rss_pubdate = date
+++

> A series on blog posts on theoretical computer science as a scientific pursuit.
> Table of contents:
> 0. [Introduction](/blog/2026/tcs-as-science)
> 1. [Interpretations of the Hirsch refutation](/blog/2026/interpretation)
> 2. [The big-O model of time](/blog/2026/bigo)
> 3. [The Exponential Time Hypothesis](/blog/2026/eth)
> 4. The empirical content of theory (you are here)
> 5. [Conclusion](/blog/2026/tcs-as-science-conclusion)


Frequently, we prove theorems where we do not directly state their real-world implications but certainly the shape of our theorems do suggest something.
For example, sometimes the best upper bounds we can prove depend on some input parameter.
When the parameter is larger, the bound is weaker.
When the parameter is smaller, the bound is stronger.
This scenario occurs frequently, in areas like fixed-parameter tractability and smoothed analysis

There is a tempting implicit inference to take from such bounds: if the parameter is very small or large then this tells us something about the quantity that is being bounded.
[This need not be true.](https://sophie.huiberts.me/blog/2026/beyond-worst-case/)

Let us consider a silly example to illustrate the problem.
We ask ourselves: how much water does a human need to drink in a day?

### First bound
There are around $10^{80}$ protons in the universe.
Each water molecule requires 10 protons, so there can be no more than $10^{79}$ molecules of *unique* water.
The weight of that unique water would be around $3 \cdot 10^{53}$ kilograms.
Since humans continue to survive, they drink no more than $2 \cdot 10^{53}$ kilograms of unique water per day.

Given the measured assumptions, this upper bound is mathematically rigorous.
But it is also worthless for multiple reasons, some more obvious than others:
1. The answer is wrong by about 53 orders of magnitude.
2. The mechanism used in the proof is not the relevant mechanism in real life.
3. The bound suggests incorrect relations.

The first is obvious: we know that the real answer is around 2 liters, so our bound is a factor $10^{53}$ too high.

The second is more interesting: the principles that govern real-world water drinking do not appear in our mathematical analysis, and the principles used in our analysis have no bearing on real-world water drinking.
Although we asked for an upper bound and we proved an upper bound, does not mean that we learned anything.
In this case that is obvious because we know the true answer, but this water drinking story is a metaphor for algorithms research and there we mostly do not know the true answer beforehand.

The third point is a wrong *implied* relation.
Our bound scales linearly with the amount of matter in the observable universe, which an inattentive reader may interpret as implying that "if there was more matter in the observable universe, then humans would drink more."
Again, a ridiculous inference but one which is only ridiculous because we already know it to be false.

### Second bound
The solar system contains around $2 \cdot 10^{30}$ kg worth of mass.
This includes all the matter within one light-day from earth.
Therefore, a human drinks at most $2 \cdot 10^{30}$ kg of unique water per day.

This new bound is a lot stronger than the old one, and it was able to be so much stronger because we developed a new proof technique of sorts.
This is big theoretical progress: we went from an (inter-)galactic bound to a solar-system-sized bound.

However: all the same problems that applied to the first bound, also apply to the second bound.
In real terms, the second bound taught us nothing new about actual humans drinking actual water.
Just like the first one didn't.

### Changing mechanisms

Sometimes running time bounds progress linearly, but the mechanism used in the proof changes.
An example is in smoothed analysis of the simplex method.
1. In 2001, Spielman and Teng proved upper bounds by showing that nearby objective vectors are likely optimized by the same basic feasible solution.
2. In 2005, Deshpande and Spielman proved upper bounds by showing that a certain polygon has large exterior angles.
3. In 2009, Vershynin proved upper bounds by showing that a dual polygon has bounded perimeter and long edges.
4. In 2023, Lee, Zhang and myself proved upper bounds by showing that a dual polygon has large facet-vertex distance.
5. In 2025, Bach and myself proved upper bounds by showing that a different primal polygon has large facet-vertex distance.
The progress here is not through more accurate analysis of a single mechanism: each of these papers demonstrates a wholly new mechanism by which the simplex method's smoothed complexity is bounded.

Mathematically speaking, all these papers build on each other: the later papers could not have happened without the earlier ones.
But scientifically speaking, they each propose different structures that they claim are the relevant object to look at.
So does that mean they disagree with eachother in a way?
I don't know.
But certainly, if you looked at one of these papers and tried to extract a sentence of the form "the simplex method is fast because of X" then you would give very different explanations.

### Conclusion

Today we saw two upper bounds for two different problems: human water drinking, and smoothed analysis of the simplex method.
To me, these two examples show the same problems:
1. you can prove upper bounds on quantities even by using the wrong causal mechanism, and
2. making quantitative progress towards the correct answer does not imply that you make qualititative progress towards the correct answer.

Question for you, the reader: does this matter?
Does this interfere with our ability to assess what progress looks like?
