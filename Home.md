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

I think of the abstract syntax of HOL as universal, since the abstract syntax of any finitary language is expressed as a set of constructors for each syntactic category, providing the alternative ways in which expressions of that category can be made. This is easily modelled by defining a constant of appropriate type for each of the constructors. This syntactic structure can be given meaning which corresponds to the semantics of the language.  The types off the constructors provide a lightweight account of the abstract syntax, and their definitions render the semantics, and hence the expressions of any language may be suitably represented by terms in HOL.
HOL reduces all variable binding to the binding of lambda expressions, with the particular semantic characteristics captured by an functional which maps the resulting functions to the structures intended in the relevant variable binding structure.

- Promoting and Supporting a shift to a deductive development paradigm

The project remains totally dedicated to exploiting the application of formal notations and the mechanisation of deductively sound methods in all domains to which they are applicable, and as an essential support for a genuine and reliable artificial intelligence.

- The LCF paradigm

I'm not sure to what extent the project was committed to the proof support through the LCF paradigm, it may have just been a silent presumption on my part that it was the obvious way to go.  Anyway it's still in the mix, but I have more radical ideas in mind now, which might possibly be seen as a break from strict adherence to that paradigm. Possibly the single most important feature of that paradigm is that instead of a proof being a sequence of statements leading to the desired conclusion in steps which are primitive inference steps, a proof becomes the _computation_ of a theorem by stages which also correspond to the primitive inference rules of the logic, together with mechanisms which prevent any other from computation from delivering purporting theorems.

In the project recast, proof by computation remains very much on the agenda, but I have in mind broadening the ways in which such computations can be undertaken, to allow the results of any function which has been proven to be logically sound.

## New Ideas for StarDust reconceived








