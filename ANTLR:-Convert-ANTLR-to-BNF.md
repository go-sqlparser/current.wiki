## Are there tools to convert between ANTLR and other forms of BNF?
https://stackoverflow.com/questions/4868884/are-there-tools-to-convert-between-antlr-and-other-forms-of-bnf


# Grammar Syntax

|                               | BNF                           | ISO EBNF                      | ABNF                          | ANTLR                         |
|:-----------------------------:|:-----------------------------:|:-----------------------------:|:-----------------------------:|:-----------------------------:|
| rule definition               | `<name> ::= ...`              | `name = ... ;`                | `name = ...`                  | `name : ... ;`                |
| terminal items                | `...`                         | `'...'` or `"..."`            | integer or `"..."`            | `'...'`                       |
| non-terminal items            | `<...>`                       | `...`                         | `...` or `<...>`              | `...`                         |
| concatenation                 | (space)                       | `,`                           | (space)                       | (space)                       |
| choice                        | `|`                           | `|`                           | `/`                           | `|`                           |
| optional                      | requires choice syntax[^1]    | `[...]`                       | `*1...` or `[...]`            | `...?`                        |
| 0 or more repititions         | requires choice syntax[^2]    | `{...}`                       | `*...`                        | `...*`                        |
| 1 or more repititions         | requires choice syntax[^3]    | `{...}-`                      | `1*...`                       | `...+`                        |
| n repititions                 |                               | `n*...`                       | `n*n...`                      |                               |
| n to m repititions            |                               |                               | `n*m...`                      |                               |
| grouping                      |                               | `(...)`                       | `(...)`                       | `(...)`                       |
| comment                       |                               | `(*...*)`                     | `;...`                        | `// ...` or `/* ... */`       |


[^1]: `optionalb ::= a b c d | a c d`

[^2]: `list ::= | listitem list`

[^3]: `list ::= listitem | listitem list`

Apr 24 '12 

[](https://stackoverflow.com/users/183823/travis)

[![](https://www.gravatar.com/avatar/7e734178c34abfc2c481e797a491dd2b?s=64&d=identicon&r=PG)](https://stackoverflow.com/users/183823/travis)

[Travis](https://stackoverflow.com/users/183823/travis)


I wrote a translator for this purpose. [Universal-transpiler][1] is able to convert ANTLR grammars into [PEG.js][2], [nearley][3], [ABNF][4], [XBNF][5], and several other grammar notations. It is not yet able to translate ANTLR into W3C-BNF, but I will try to add this feature in a future version.

This translator is only compatible with a small subset of the ANTLR language, but I hope it will still be useful.


  [1]: https://jarble.github.io/transpiler/javascript/js_transpiler/test_parser.html#%7B%22inputText%22%3A%22add_or_subtract%3A%20number%20(%5C%22%2B%5C%22%7C%5C%22-%5C%22)%20number%3B%5Cnmultiply_or_divide%3A%20number%20(%5C%22*%5C%22%7C%5C%22*%5C%22)%20number%3B%22%2C%22inputLang%22%3A%22antlr%22%2C%22outputLang%22%3A%22marpa%22%7D
  [2]: https://jarble.github.io/transpiler/javascript/js_transpiler/test_parser.html#%7B%22inputText%22%3A%22add_or_subtract%3A%20number%20(%5C%22%2B%5C%22%7C%5C%22-%5C%22)%20number%3B%5Cnmultiply_or_divide%3A%20number%20(%5C%22*%5C%22%7C%5C%22*%5C%22)%20number%3B%22%2C%22inputLang%22%3A%22antlr%22%2C%22outputLang%22%3A%22peg.js%22%7D
  [3]: https://jarble.github.io/transpiler/javascript/js_transpiler/test_parser.html#%7B%22inputText%22%3A%22add_or_subtract%3A%20number%20(%5C%22%2B%5C%22%7C%5C%22-%5C%22)%20number%3B%5Cnmultiply_or_divide%3A%20number%20(%5C%22*%5C%22%7C%5C%22*%5C%22)%20number%3B%22%2C%22inputLang%22%3A%22antlr%22%2C%22outputLang%22%3A%22nearley%22%7D
  [4]: https://jarble.github.io/transpiler/javascript/js_transpiler/test_parser.html#%7B%22inputText%22%3A%22add_or_subtract%3A%20number%20(%5C%22%2B%5C%22%7C%5C%22-%5C%22)%20number%3B%5Cnmultiply_or_divide%3A%20number%20(%5C%22*%5C%22%7C%5C%22*%5C%22)%20number%3B%22%2C%22inputLang%22%3A%22antlr%22%2C%22outputLang%22%3A%22abnf%22%7D
  [5]: https://jarble.github.io/transpiler/javascript/js_transpiler/test_parser.html#%7B%22inputText%22%3A%22add_or_subtract%3A%20number%20(%5C%22%2B%5C%22%7C%5C%22-%5C%22)%20number%3B%5Cnmultiply_or_divide%3A%20number%20(%5C%22*%5C%22%7C%5C%22*%5C%22)%20number%3B%22%2C%22inputLang%22%3A%22antlr%22%2C%22outputLang%22%3A%22xbnf%22%7D

Jan 3 '19

[](https://stackoverflow.com/users/975097/anderson-green)

[![](https://www.gravatar.com/avatar/dbbc1b2bc18739858cfa3b7ddcba7362?s=64&d=identicon&r=PG)](https://stackoverflow.com/users/975097/anderson-green)

[Anderson Green](https://stackoverflow.com/users/975097/anderson-green)

> _Jakob wrote:_
> 
> The ANTLR grammar syntax only seems to be described by examples.

ANTLR (v3) is written "in its own words" (as Terence Parr himself put it) in this grammar:

http://www.antlr.org/grammar/ANTLR/ANTLRv3.g
> 
> _Jakob wrote:_
> 
> but you should be able to convert at least the common subset - has anyone done yet automatically?

Not that I know of. And if it does exist, I've never seen this tool being discussed on the ANTLR mailing list that I read on a regular basis.

Also note that many BNF-variants allow for left-recursive rules, something that an LL-parser generator like ANTLR cannot cope with. The left recursive rules can of course be re-factored out by the tool, but that could be rather tricky, and will probably result in a far less "readable" grammar than one would get than doing this manually.

As to converting ANTLR grammars into BNF-like form would be easier I guess, although only with the most trivial grammars. As soon as various types of predicates are put into an ANTLR grammar, the conversion might again become tricky.

Feb 2 '11

[](https://stackoverflow.com/users/50476/bart-kiers)

[![](https://www.gravatar.com/avatar/6326af218d1a113fd9a8fd9668b2d7c8?s=64&d=identicon&r=PG)](https://stackoverflow.com/users/50476/bart-kiers)

[Bart Kiers](https://stackoverflow.com/users/50476/bart-kiers)
