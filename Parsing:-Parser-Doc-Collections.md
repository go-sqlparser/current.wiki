

- [Parsing SQL](https://tomassetti.me/parsing-sql/)

- [Let's build a SQL parser in Go!](https://marianogappa.github.io/software/2019/06/05/lets-build-a-sql-parser-in-go/)


### History on Parsers
https://goccmack.github.io/posts/2020-05-31_gogll/

The signature achievement of Computer Science is the theory of Computation (see \[Sipser 2013\] for a comprehensive introduction), comprising: automata and languages; computability theory; and complexity theory.

The quest for practical parsing algorithms for context-free languages led to the landmark 1965 paper by Knuth \[Knuth 1965\] on LR(k) languages.

De Remer invented LALR parsing in 1969 \[De Remer 1969\] and published an algorithm to generate the lookahead sets in 1982 \[De Remer 1982\].

David Pager's beautiful paper on his _Practical General Method for Generating LR(k) Parsers_ (PGM) appeared in 1977 \[Pager 1977\].

These two techniques, LALR and PGM, reduced the size of LR(1) parsing tables sufficiently to make LR parsing practical on the hardware of the time. Together with LL(1), LALR and LR(1) have remained the primary workhorses of parser writers.

Much work was done in the following years to find practical parsing algorithms for more general context-free languages. An excellent source for parsing up to and including generalised LR is by Grune and Jacobs \[Grune 2008\].

In the mean time most parser writers either hand crafted an LL(1) parser or used tools such as [ANTLR](https://www.antlr.org/) (LL(1)/LL(\*)), [Yacc](https://en.wikipedia.org/wiki/Yacc) (LALR) or [gocc](https://github.com/goccmack/gocc) (LR(1)) to generate parsers.

In 2010 Scott and Johnstone published a practical algorithm for generalised LL (GLL) recognition \[Scott 2010\], which could handle all context free grammars. Their 2012 paper \[Scott 2012\] describes GLL parse-tree generation, which is necessary for a functional parser. In a 2019 paper with Van Binsbergen \[Scott 2019\] they described a variant of the GLL algorithm that represents the parse forest as a set of binary subtrees.

For many years I have disliked the ad hoc conflict resolution required to parse practical languages with a single token look-ahead, be it by LL(1) or LR(1). In 2019 I implemented a GLL parser generator for the \[Scott 2019\] technique. This compiler generator, which also generates a linear-time FSA lexer for the tokens of the same grammar, is available as open source ([gogll](https://github.com/goccmack/gogll)). Since 2020 gogll generates code for both Go and Rust.