# StarDust Reconceived

My StarDust enterprise is at present being completely reconceived and has fallen into great chaos. So I am rewriting just this top level of the wiki to give a hint of what is hopefully in store.

The first minor point to mention is that the multi-repo organisation I now recognise to be wholly unnecessary and needlessly complicated, so I'm stripping down to a single repo, StarDust, which I may eventually rename if I can think of a better name.

The more important point is that since recently returning to a frame of mind more inclined to seek action rather than philosophical insight, I have thought harder about what to do and how to do it (without really getting my feet much firmer on the ground), and have had some interesting ideas on the engineering front.

The result is that I have in my mind very different characterisations of the nature of the project, which I will try to sketch in this introductory page.  I should perhaps say, that it's still in important ways the same project, but the strategy and presentation are very different.  Probably not a bad idea to say a few things about what has not changed, so here are some fundamental features of StarDust which carry forward untouched.

## Some features of StarDust retained

- In the footsteps of Leibniz

This remains a closely allied with the ambitions of Leibniz in relation to his Universal Characteristic and Calculus Ratiocinator, and my casting of a close relative to the Cambridge HOL logic in both roles remains in place.  Some of the following bullets fill in some detail.

- Cosmically Distributed Shared Repository of Declarative Knowledge

This is still a central feature of the aspiration.

- HOL as _universal_ _abstract_ fundamental representation

I think of the abstract syntax of HOL as universal, since the abstract syntax of any finitary language is expressed as a set of constructors for each syntactic category, providing the alternative ways in which expressions of that category can be made. This is easily modelled by defining a constant of appropriate type for each of the constructors. This syntactic structure can be given meaning which corresponds to the semantics of the language.  The types of the constructors provide a lightweight account of the abstract syntax, and definition can be given to the constants which render the semantics of the relevant language, and hence the expressions of any finitary language may be suitably represented by terms in HOL.
HOL reduces all variable binding to the binding in lambda expressions, with the particular semantic characteristics of the bindings captured by a functional which maps the functions denoted by the lambda expressions to the values expected for the relevant variable binding structure.

- Promoting and Supporting a shift to a deductive development paradigm

The project remains totally dedicated to exploiting the application of formal notations and the mechanisation of deductively sound methods in all domains to which they are applicable, and as an essential support for a genuine and reliable artificial intelligence.

- The LCF paradigm

I'm not sure to what extent the project was committed to proof support through the LCF paradigm, it may have just been a silent presumption on my part that it was the obvious way to go.  Anyway it's still in the mix, but I have more radical ideas in mind now, which might possibly be seen as a break from strict adherence to that paradigm. Possibly the single most important feature of that paradigm is that instead of a proof being a sequence of statements leading to the desired conclusion in steps which are primitive inference steps, a proof becomes the _computation_ of a theorem by stages which also correspond to the primitive inference rules of the logic, together with mechanisms (the metalanguage type system) which prevent any other computation from delivering theorems.

In the project recast, proof by computation remains very much on the agenda, but I have in mind broadening the ways in which such computations can be undertaken, to allow the results of any function which has been proven to be logically sound. It is likely that rather than a distinct metalanguage HOL will serve as both object and metalanguage (to support reasoning about proof algorithms).

## Alpha-Zero-like AI

This is not actually new, but was probably never mentioned in the original StarDust, but the way to achieve AI in this kind of technology is using techniques similar to those used in DeepMinds Alpha-Zero, rather than, say, the techniques which have delivered `large language models' (LLMs).

The key features of relevance are:

- These are `perfect information spaces'.  You have definite rules and you can in principle use the British Museum Algorithm to solve them, but in practice will only get good if you get some good heuristics to shrink the search space down.
There are special features in the theorem proving case which complicate the application of this method.
In the case of Chess and Go we have just one game we are playing, so the rules are fixed and the context is just the play of the game so far.
For theorem proving you really have a different game for each theoretical context in which you are working (i.e. each "theory" as that term is used in mathematical logic).
This probably means that the neural nets which are likely used to build heuristics may have to be stratified.
Research is in progress on this kind of structure, see [AlphaZero Methods for Theorem Proving](AlphaZero-Methods-for-Theorem-Proving)






## Singular Engineering

At this moment, I have a number of ideas which I would like to fit together into a coherent strategy for a revamped StarDust but have not yet accomplished that end.
The most radical of these which has only very recently achieved a prominent place in my mind is the idea of "The Singularity" familiar in science fiction (Verner Vinge), and now a piece of AI folklore.

In thinking through the idea in the context of StarDust I have chosen a refined and more definite conception of 'a singularity' which is at present playing an important role in my strategic thinking.  The particular conception of singularity upon which that refinement is based is that of a system potentially having the capability to redesign itself, or an improved version of itself, progressing to the point at which that happens and enables a virtuous and rapidly accelerating cycle of redesign achieving otherwise inconceivably augmented capabilities of the relevant kind.
In the folklore the idea that this becomes out of control features, which I don't regard as inevitable, but clearly is a risk.

In this `refined' conception of singularity we are not limited to the one, possibly cataclysmic event, but might benefit from more that one singularity, as I will illustrate below.
This lead me on to think of deliberately targeting singularities as a development strategy, and to the concept of `Singular Engineering', an idea which is really quite a long way off the wall, but might possibly prove productive.
It is in the context of this singular thinking that I have been reconsidering the central features of StarDust and how they might be realised.

I'll say a little more about the notion of singularity before introducing the other principle elements in the StarDust ideological mix.







 










