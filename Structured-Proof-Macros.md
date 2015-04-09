So, Leslie Lamport has been pushing this "structured proof" idea for a while now. But his macros are utterly inadequate, to say the least. They're not compatible with the `amsthm` package, every step must be labelled, and there's no way to "turn off" structured proofs while keeping the good, old-fashioned "sketches".

(And I'd prefer a proof's `\step` to be more like a list's `\item`!)

I use structured proofs, increasingly in my own notes, for the sake of double checking my logic. (If I can write a structured proof, I am far more confident in the proof being correct than if I wrote some hand-wavy sketch.) But they're utterly unreadable on paper...they're designed for *machines* to read and interpret.

Here's a quick-and-dirty way to get most of the functionality needed. Things left to be done are suffices lists, and probably more I'm forgetting about at the moment...

If you use this, you can "turn off" the structured proofs (i.e., turn it into a comment environment) by passing the `hide` option.

**Update:** You can now download [sproof.sty](https://gist.githubusercontent.com/pqnelson/6d43b3c94264b94c994c/raw/21f470df974058a61bea58595051b2bdb99fbb60/sproof.sty) to place in `~/texmf/tex/latex/` for your own personal use.