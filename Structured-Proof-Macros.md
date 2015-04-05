So, Leslie Lamport has been pushing this "structured proof" idea for a while now. But his macros are utterly inadequate, to say the least. They're not compatible with the `amsthm` package, every step must be labelled, and there's no way to "turn off" structured proofs while keeping the good, old-fashioned "sketches".

(And I'd prefer a proof's `\step` to be more like a list's `\item`!)

I use structured proofs, increasingly in my own notes, for the sake of double checking my logic. (If I can write a structured proof, I am far more confident in the proof being correct than if I wrote some hand-wavy sketch.) But they're utterly unreadable on paper...they're designed for *machines* to read and interpret.

Here's a quick-and-dirty way to get most of the functionality needed. Things left to be done are suffices lists, and probably more I'm forgetting about at the moment...

If you use this, you can "turn off" the structured proofs (i.e., turn it into a comment environment) by passing the `hide` option.

```latex
%% This is an attempt at making Leslie Lamport's structured proof macros
%% more accessible, compatible with amsmath macros, and more "free form"
%% (so a \step in a proof is more like an \item in a list).
%% 
%% Example usage:
%% 
%% \begin{sproof}
%% \step Assume $r\in{\bf Q}$ and $r^{2}=2$.
%% \step We have $r=m/n$ for $m,n\in{\bf Z}$ and $m$ coprime to $n$
%%   \begin{sproof}
%%     \pf By definition of a rational number.
%%   \end{sproof}
%% \step If $s$ divides $m$ and $s$ divides $n$, it suffices to show $s=\pm1$.
%%   \begin{sproof}
%%     \step $s\cdot\gcd(m,n)$ divides $m$
%%     \step $s\cdot\gcd(m,n)$ divides $n$
%%     \qedstep
%%   \end{sproof}
%% \qedstep
%% \end{sproof}
%%
\NeedsTeXFormat{LaTeX2e}
\ProvidesPackage{structuredProof}[2015/04/05 Structured Proof macros]

\RequirePackage{comment}

\makeatletter

\newif\ifhide@pf
\hide@pffalse
\DeclareOption{hide}{\hide@pftrue} % turn sproof environments into comments
\ProcessOptions\relax

\newcounter{sproofStep}
\newcounter{sproofSubstep}

\renewcommand\thesproofStep{$\langle$\arabic{sproofStep}$\rangle$}
\renewcommand\thesproofSubstep{\thesproofStep\arabic{sproofSubstep}.}

% stack for the sproof
\def\@push#1#2{{\let\@nil\relax\let\@elt\relax\xdef#1{#2\@elt#1}}}
\def\@pop#1#2{{\let\@nil\relax\let\@elt\relax
              \xdef#2{\expandafter\@innerhead#1}
              \xdef#1{\expandafter\@innerpop#1}}}
\def\@innerpop#1\@elt#2\@nil{#2\@nil}
\def\@head#1#2{{\let\@elt\relax\xdef#2{\expandafter\@innerhead#1}}}
\def\@innerhead#1\@elt#2\@nil{#1}
\def\newstack#1{\gdef#1{\@nil}}

\newstack\pf@conj % stack of counters

% helper functions for proof counters
\def\incPfCounter{\ifnum\value{sproofStep}>0% if in nested proof
  \@push{\pf@conj}{\arabic{sproofSubstep}}% store the substep counter in stack
\else%
\fi%
  \refstepcounter{sproofStep}%
  \setcounter{sproofSubstep}{0}%
}

\def\decPfCounter{\ifnum\value{sproofStep}>1%
  \@pop\pf@conj\pf@temp % set pf@temp to be the head, pop the stack of counters
  \setcounter{sproofSubstep}{\pf@temp}% set the substep counter to pf@temp
\else\fi%
  \addtocounter{sproofStep}{-1}
}

% indentation
\newlength{\pfindent}      
\setlength{\pfindent}{1em}
\def\incPfIndent{\ifnum\value{sproofStep}>0% if in a proof
  \advance\leftskip1em
\else\fi}

\def\decPfIndent{\ifnum\value{sproofStep}>0% if in a proof
  \advance\leftskip-1em
\else\fi}

\newlength{\old@parindent}
\setlength\old@parindent{\parindent}

\def\resetParindent{\ifnum\value{sproofStep}=1
  \setlength\parindent{\old@parindent}
\else\fi}

% proof step
\newlength\stepskipamount
\setlength\stepskipamount{2pt plus1pt minus1pt}

\def\pf@textindent#1{\indent\llap{#1\enspace}\ignorespaces}


\def\pf@hang{\hangindent20pt}
\def\step{\par\vspace\stepskipamount%
  \refstepcounter{sproofSubstep}%
  \par\pf@hang\pf@textindent\thesproofSubstep}

% keywords
% Consider Wiedijk's ``Mathematical Vernacular''?
% http://www.cs.ru.nl/~freek/notes/mv.pdf
\def\pf@keyword#1{\textsc{#1}\ignorespaces\enspace\ignorespaces}

\def\QED{\pf@keyword{Q.E.D.}}
\def\Choose{\pf@keyword{Choose}}  % choice operator
\def\Pick{\pf@keyword{Pick}}      % existential introduction
% \def\Consider{\pf@keyword{Consider}} % existential-elimination
\def\Let{\pf@keyword{Let}}        % forall-introduction
\def\Assume{\pf@keyword{Assume:}} % implies-introduction, negate-introduction,
                                  % and proof by contradiction
\def\Case{\pf@keyword{Case:}}     % or-elimination
\def\Prove{\pf@keyword{Prove:}}
\def\Suffices{\pf@keyword{Suffices:}}
\def\pf{\pf@keyword{Proof:}}
\def\pfsketch{\pf@keyword{Proof Sketch:}}

\def\qedstep{\step\QED}

% proof environment
\ifhide@pf
  \excludecomment{sproof}
\else
  \def\sproof{\ifnum\value{sproofStep}=0\medbreak\else\par\fi%
    %\setlength\parindent{0pt}%
    \incPfCounter%
    \incPfIndent%
  }
  \def\endsproof{\ifnum\value{sproofStep}=1\medbreak\else\par\fi%
    \decPfIndent%
    \decPfCounter%
    \resetParindent{}
  }
\fi
\makeatother

\endinput
```