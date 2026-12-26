+++
title = "The Exponential Time Hypothesis"
hasmath = false
hascode = false

date = Date(2026, 12, 26)
tags = ["blog","theory"]

rss_title = title
rss_description = "Nothing valued is here. What is hidden here is dangerous and repulsive to us."
rss_pubdate = date
+++

> This december I write a series on blog posts on theoretical computer science as a scientific pursuit.
> Planned table of contents:
> 0. [Introduction](/blog/2026/tcs-as-science)
> 1. [Interpretations of the Hirsch refutation](/blog/2026/interpretation)
> 2. [The big-O model of time](/blog/2026/bigo)
> 3. The Exponential Time Hypothesis (you are here)
> 4. NP-hardness and the empirical content of theory
> 5. Conclusion

This is a series about theoretical computer scientists' judgements and perspectives.
And there has never been a better time to see those in action than the past months.
The refutations of the Exponential Time Hypothesis have provided some especially clear examples.

Erica Klarreich wrote [a good article about the impact of ETH's refutation](https://www.quantamagazine.org/disproof-of-a-flagship-hypothesis-leaves-computer-scientists-reeling-20261221/) and this blog post will dissect some of the statements therein.
I do not mean to single out Klarreich or the people she interviewed, it is just convenient that her article provides a nice written record to cite.
For most of the sentences I quote, I have previously heard nearly identical sentiments from other colleagues during conversations or talks.

## Quote 1

> An AI model showed that 3SAT [..] is easier than anticipated.

In almost every normal conversation outside the halls of pure mathematicians, this statement is false.
The disproof of ETH has no bearing on the easiness or hardness of SAT.
Klarreich writes as much, stating that "researchers have come up with powerful programs that efficiently solve most SAT puzzles that arise in the real world".
SAT is solveable on the computer and it is solveable efficiently.
This was true in September 2026, and nothing about that changed in October 2026.

How bad are the new SAT algorithms?
Ruhollah Majdoddin [takes full responsibility](https://arxiv.org/abs/2610.41622) for the estimate that Anthropic's running time bound does not beat the previous best known up to at least $2^{2.2 \cdot 10^{12}}$ variables.
For reference, [Wikipedia says](https://en.wikipedia.org/wiki/Eddington_number) that the observable universe is estimated to contain as few as $10^{80}$ protons.

Klarreich brings us far enough into the mathematical word as to use "easy" in the TCS jargon way, making it so that "easy" now means "deterministic $2^{O(n \log \log n / \sqrt{\log n})}$ instead of $O(1.328^n)$ above $n > 2^{10^{12}}$".
This definition of "easy" is completely unrelated to the everyday concept of "solveable in practice".
That is an impressive bit of science communication, teaching the public about developments in fine-grained complexity theory, but to me it also painfully showcases our alienation from real-world conceptions of easy and hard.

## Quote 2

> The exponential time hypothesis [..] said roughly that there is no way to solve 3SAT that’s significantly faster than just trying every possible solution.

This are Klarreich's words, but you can hear similar statements in people's talks even today.
It is a claim that has always bugged me.
Even in the big-O model of time, [a bound like $O(1.328^n)$](https://arxiv.org/abs/1804.07901) would be a 'substantial improvement' over the $O(2^n)$ time that trying every solution would take.
But somehow, it is not uncommon for *fine-grained* complexity theorists to take those two exponentials as morally equivalent.

## Quote 3

> Probably, Lokshtanov said, some of the new techniques will eventually also find their way into practical SAT solvers.

This is a statement about the real world, and one which I am not sure Lokshtanov has the expertise necessary to make.
I [asked on the Atmosphere](https://mu.social/profile/sophie.huiberts.me/post/3n5dda5q5b22c) and I didn't find anyone who agreed with him.
I had a fancy LLM read the ETH refutation pdfs and it described all key ideas as practically useless.
Then I made the LLM implement something anyway and indeed that didn't help for SAT.

This is not an error uniquely attributable to Lokshtanov.
Yes, he is commenting on a subject (solver development) outside his expertise (complexity theory).
But it is also a failure of Quanta that they were willing to print a statement like this without running it by an actual expert on the matter.

The problem is even broader: such unearned claims of real-world applicability are pervasive in TCS (and math more broadly).
We are too loosey-goosey about our modeling assumptions and our relation to practice.
It is super common for grant applications and paper introductions to suggest usefulness of our research without there being the appropriate ground-work done by the authors to support their claims.
This is not malice, it is a community-wide blind spot (that I have certainly been guilty in the past, and likely will be guilty of in the future).

## Conclusion

As with every post in this series, I am not here to yuck anyone's yum.
Anything goes, let a hundred flowers blooms, scientific pluralism and all that.
But I do want you to read this and observe that there discursive moves happening here.
Words are redefined in ways highly specific to the sub-discipline, and which would be dubious to anyone outside.
It is a fun exercise to reflect on how we individually want to relate to that.
