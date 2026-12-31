+++
title = "The big-O model of time"
hasmath = false
hascode = false

date = Date(2026, 12, 19)
tags = ["blog","theory"]

rss_title = title
rss_description = "Nothing valued is here. What is hidden here is dangerous and repulsive to us."
rss_pubdate = date
+++

> A series on blog posts on theoretical computer science as a scientific pursuit.
> Table of contents:
> 0. [Introduction](/blog/2026/tcs-as-science)
> 1. [Interpretations of the Hirsch refutation](/blog/2026/interpretation)
> 2. The big-O model of time (you are here)
> 3. [The Exponential Time Hypothesis](/blog/2026/eth)
> 4. [The empirical content of theory](/blog/2026/nphard)
> 5. [Conclusion](/blog/2026/tcs-as-science-conclusion)

In theoretical computer science we often describe the running time of algorithms using *big-O notation*.
This notation encourages us to forget about constant factors in the running time, leading to statements such as "heapsort, merge sort, and timsort each run in $O(n \log n)$ time."
The expression $O(n \log n)$ could mean $2n\log n$ but could also mean $2^{1000} n \log n$.
The hidden constants can be very high.

If you are a theoretician then you probably believe that forgetting about constant factors is nice.
It is one less piece of data to keep track of when writing, and one less criteria to optimize your analysis for.
My own papers make heavy use of big-O notation when expressing running times for exactly those reasons.

Another benefit of big-O notation is that there is a type of honesty contained in it.
Theoreticians work with hugely simplified models of computers.
In these models there are no caches, no branch predictors, no IEEE 754.
None of the features that make real hardware so interesting.
When proving theorems it is very nice not to have to think about cache behavior, because we do not know *how* to think about cache behavior.
I think that we couldn't be precise even if we wanted to: the necessary theory doesn't exist yet.
Even the most accurate theorems could only be exact up to a factor 100 at best.
When we write $O(n \log n)$, this is partly an admission of that fact: we did not attempt to construct our running time in any useful sense.

Nevertheless, big-O is bad for us.
Big-O notation leads theorists to make incorrect predictions about which algorithms are best.
It leads us to behave in strange ways, where we celebrate bullshit results as if they are a big deal.
One prominent example is dense matrix multiplication.
Strassen's algorithm runs in time $O(n^{2.807})$.
There are [celebrated algorithms](https://www.smbc-comics.com/comic/mathematicians) for matrix multiplication which are faster than Strassen's: they run in time $O(n^{2.496})$ or $O(n^{2.3728639})$ or even $O(n^{2.3728596})$.[^oai]
Despite being faster, all these algorithms are actually slower in practice.

To me this is a clear scientific failure.
Our theory predicts the newer algorithms are faster, but in practice the older algorithms are faster.
As straightforwardly wrong as any theory could ever be.

This failure is caused by an invalid assumption in our models.
In the big-O model of time, every interesting input has size $n > 2^{2^{2^{1000}}}$.[^large]
Smaller inputs are assumed to be irrelevant.
That fact keeps leading us to spend time on useless work and yet we keep using the big-O model.

Here I mean useless in the sense of not being useful for practical application.
There is no value in actually implementing these "fast" algorithms in any circumstance.
Many folks, like [Regan and Lipton](https://rjlipton.com/2010/10/23/galactic-algorithms/), argue that there are still valuable understanding gained from the research lines that consistently produce 'galactic algorithms'.
[Feierabend's wisdom](https://en.wikipedia.org/wiki/Against_Method) notwithstanding, I believe that such proclamations of value require in-depth substantiation.
Existing arguments are, in my opinion, not persuasive enough to justify the community's current level of effort expenditure on slow-but-asymptotically-fast algorithms.[^junior]

The only problem: do we have a model to replace big-O with?
What should a model of time satisfy?
Should all areas of theory standardize on a single model of time, or are different models suitable for different situations?
Even though these are not open questions in the mathematical sense, they are important research questions.

[^oai]: The corporations have touched this topic with great enthusiasm. The latest news is that the optimal exponent is $O(n^{9/4})$, but the algorithm is so non-constructive that the LLMs refuse to tell any bounds on the leading constant.

[^large]: You can pick your favorite large number here. The big-O model cares only about asymptotics, and so any finite bound $n > C$ is implied by the asymptotic assumption.

[^junior]: Recall that this is a personal blog, and these are just my opinions. But if you are a junior researcher, and if this criticism applies to your work, then I do encourage you to think about what arguments in favor of big-O you find personally persuasive. Explain why it makes sense for you to do what you do. Being able to articulate these implicit values and assumptions will help you when it is time to apply for jobs and/or grants.
