# The ANTLR Mega Tutorial
https://tomassetti.me/antlr-mega-tutorial/

Written by Gabriele Tomassetti  
in [ANTLR](https://tomassetti.me/category/language-engineering/antlr/), [Language Engineering](https://tomassetti.me/category/language-engineering/), [Parsing](https://tomassetti.me/category/language-engineering/parsing/)  

[](https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Ftomassetti.me%2Fantlr-mega-tutorial%2F)
Parsers are powerful tools and using ANTLR you could write all sort of parsers, usable from many different languages.

In this complete tutorial we are going to:

* **explain the basics**: what a parser is, what it can be used for
* see **how to setup ANTLR** to be used from JavaScript, Python, Java and C\#
* discuss **how to test** your parser
* present the most **advanced and useful features** present in ANTLR: you will learn all you need to parse all possible languages
* show **tons of examples**

Maybe you have read some tutorial that was too complicated or so incomplete that seemed to assume that you already knew how to use a parser. This is not that kind of tutorial. We just expect you to know how to code and how to use a text editor or an IDE. That's it.

At the end of this tutorial:

* you will be able to write a parser to recognize different formats and languages
* you will be able to create all the rules you need to build a lexer and a parser
* you will know how to deal with the common problems you will encounter
* you will understand errors and you will know how to avoid them by testing your grammar.

In other words, we will start from the very beginning and when we reach the end you will have learned all you could possibly need to learn about ANTLR to be productive.

![ANTLR Mega Tutorial Giant List of Content](https://mk0tuzolorusfnc7thxk.kinstacdn.com/wp-content/uploads/2017/02/ANTLR-Mega-Tutorial_Finale_Second-1030x901.png)  
ANTLR Mega Tutorial Giant List of Content

## What is ANTLR?

ANTLR is a parser generator, a tool that helps you to create parsers. **A parser takes a piece of text and transforms it in an organized structure**, a _parse tree_, also known as a _Abstract Syntax Tree (AST)_. You can think of the AST as a story describing the content of the code, or also as its logical representation, created by putting together the various pieces.

![An abstract syntax tree for the Euclidean algorithm](https://mk0tuzolorusfnc7thxk.kinstacdn.com/wp-content/uploads/2017/01/798px-Abstract_syntax_tree_for_Euclidean_algorithm.svg_.png)  
Graphical representation of an AST for the Euclidean algorithm

What you need to do to get a parse tree:

1. define a lexer and parser grammar
2. invoke ANTLR: it will generate a lexer and a parser in your target language (e.g., Java, Python, C\#, JavaScript)
3. use the generated lexer and parser: you invoke them passing the code to recognize and they return to you a parse tree

So you need to start by defining a lexer and parser grammar for the thing that you are analyzing. Usually the "thing" is a language, but it could also be a data format, a diagram, or any kind of structure that is represented with text.

Notice that technically what you get from ANTLR is a _parse tree _rather than an _AST_. The difference is that a parse tree is exactly what comes out of the parser, while the AST is a more refined version of the parse tree. You create the AST by manipulating the parse tree, in order to get something that is easier to use by subsequent parts of your program. These changes are sometimes necessary because a parse tree might be organized in a way that make parsing easier or better performing. However, you might prefer something more user friendly in the rest of the program.

The distinction in moot in our examples shown here, given they are quite simple, so we use the terms interchangeably here. However, it is something to keep in mind while reading other documents.

## Are not Regular Expressions Enough?

If you are the typical programmer, you may ask yourself _why can't I use a regular expression_? A regular expression is quite useful, such as when you want to find a number in a string of text, but it also has many limitations.

The most obvious is the lack of recursion: you cannot find a (regular) expression inside another one, unless you code it by hand for each level. Something that quickly became unmaintainable. But the larger problem is that it is not really scalable: if you are going to put together even just a few regular expressions, you are going to create a fragile mess that would be hard to maintain.
> 
> It is not that easy to use regular expressions

Have you ever tried parsing HTML with a regular expression? It is a terrible idea, for one you risk summoning [Cthulhu](https://stackoverflow.com/questions/1732348/regex-match-open-tags-except-xhtml-self-contained-tags/), but more importantly **it does not really work**. You do not believe me? Let's see, you want to find the elements of a table, so you try a regular expression like this one: `<table>(.*?)</table>`. Brilliant! You did it! Except somebody adds attributes to their table, such as `style` or `id`. It does not matter, you do this: `<table.*?>(.*?)</table>`. Still, you actually cared about the data inside the table. So you now need to parse `tr` and `td`, but they are full of tags.

Therefore you need to eliminate that, too. And somebody dares even to use comments like `<!--- my comment &gtl--->`. Comments can be used everywhere, and that is not easy to treat with your regular expression. Is it?

So you forbid the internet to use comments in HTML: _problem solved_.

Or alternatively you use ANTLR, whatever seems simpler to you.

## ANTLR vs Writing Your Own Parser by Hand

Okay, you are convinced, you need a parser, but why to use a parser generator like ANTLR instead of building your own?
> 
> The main advantage of ANTLR is productivity

If you actually have to work with a parser all the time, because your language, or format, is evolving, you need to be able to keep the pace. This is something you cannot do if you have to deal with the details of implementing a parser. Since you are not parsing for parsing's sake, you must have the chance to concentrate on accomplishing your goals. And ANTLR makes it much easier to do that, rapidly and cleanly.

As second thing, once you defined your grammars you can ask ANTLR to generate multiple parsers in different languages. For example, you can get a parser in C\# and one in JavaScript to parse the same language in a desktop application and in a web application.

Some people argue that writing a parser by hand you can make it faster and you can produce better error messages. There is some truth in this, but in my experience parsers generated by ANTLR are always fast enough. You can tweak them and improve both performance and error handling by working on your grammar, if you really need to. And you can do that once you are happy with your grammar.

## Table of Contents

Two small notes:

* in the [companion repository of this tutorial](https://github.com/gabriele-tomassetti/antlr-mega-tutorial) you are going to find all the code with testing, even where we don't see it in the article
* the examples will be in different languages, but the knowledge would be generally applicable to any language

### Setup

1. [Setup ANTLR](https://tomassetti.me/antlr-mega-tutorial/#chapter11)
2. [Javascript Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter16)
3. [Python Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter17)
4. [Java Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter18)
5. [C\# Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter19)

### Beginner

1. [Lexers and Parsers](https://tomassetti.me/antlr-mega-tutorial/#chapter23)
2. [Creating a Grammar](https://tomassetti.me/antlr-mega-tutorial/#chapter24)
3. [Designing a Data Format](https://tomassetti.me/antlr-mega-tutorial/#chapter-27)
4. [Lexer Rules](https://tomassetti.me/antlr-mega-tutorial/#chapter28)
5. [Parser Rules](https://tomassetti.me/antlr-mega-tutorial/#chapter29)
6. [Mistakes and Adjustments](https://tomassetti.me/antlr-mega-tutorial/#chapter30)

### Mid-Level

1. [Setting Up the Chat Project in Javascript](https://tomassetti.me/antlr-mega-tutorial/#chapter34)
2. [Antlr.js](https://tomassetti.me/antlr-mega-tutorial/#chapter35)
3. [HtmlChatListener.js](https://tomassetti.me/antlr-mega-tutorial/#chapter36)
4. [Working with a Listener](https://tomassetti.me/antlr-mega-tutorial/#chapter37)
5. [Solving Ambiguities with Semantic Predicates](https://tomassetti.me/antlr-mega-tutorial/#chapter38)
6. [Continuing the Chat in Python](https://tomassetti.me/antlr-mega-tutorial/#chapter39)
7. [The Python Way of Working with a Listener](https://tomassetti.me/antlr-mega-tutorial/#chapter40)
8. [Testing with Python](https://tomassetti.me/antlr-mega-tutorial/#chapter41)
9. [Parsing Markup](https://tomassetti.me/antlr-mega-tutorial/#chapter42)
10. [Lexical Modes](https://tomassetti.me/antlr-mega-tutorial/#chapter43)
11. [Parser Grammars](https://tomassetti.me/antlr-mega-tutorial/#chapter44)

### Advanced

1. [The Markup Project in Java](https://tomassetti.me/antlr-mega-tutorial/#chapter47)
2. [The Main App.java](https://tomassetti.me/antlr-mega-tutorial/#chapter48)
3. [Transforming Code with ANTLR](https://tomassetti.me/antlr-mega-tutorial/#chapter49)
4. [Joy and Pain of Transforming Code](https://tomassetti.me/antlr-mega-tutorial/#chapter50)
5. [Advanced Testing](https://tomassetti.me/antlr-mega-tutorial/#chapter51)
6. [Dealing with Expressions](https://tomassetti.me/antlr-mega-tutorial/#chapter52)
7. [Parsing Spreadsheets](https://tomassetti.me/antlr-mega-tutorial/#chapter53)
8. [The Spreadsheet Project in C\#](https://tomassetti.me/antlr-mega-tutorial/#chapter54)
9. [Excel is Doomed](https://tomassetti.me/antlr-mega-tutorial/#chapter55)
10. [Testing Everything](https://tomassetti.me/antlr-mega-tutorial/#chapter56)

### Final Remarks

1. [Tips and Tricks](https://tomassetti.me/antlr-mega-tutorial/#chapter58)
2. [Conclusions](https://tomassetti.me/antlr-mega-tutorial/#chapter63)

## Table of contents

* [What is ANTLR?](https://tomassetti.me/antlr-mega-tutorial/#chapter0)
* [Are not Regular Expressions Enough?](https://tomassetti.me/antlr-mega-tutorial/#chapter1)
* [ANTLR vs Writing Your Own Parser by Hand](https://tomassetti.me/antlr-mega-tutorial/#chapter2)
* [Table of Contents](https://tomassetti.me/antlr-mega-tutorial/#chapter3)
* [Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter4)
* [Beginner](https://tomassetti.me/antlr-mega-tutorial/#chapter5)
* [Mid-Level](https://tomassetti.me/antlr-mega-tutorial/#chapter6)
* [Advanced](https://tomassetti.me/antlr-mega-tutorial/#chapter7)
* [Final Remarks](https://tomassetti.me/antlr-mega-tutorial/#chapter8)
* [Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter9)
* [The ANTLR Mega Tutorial as a PDF](https://tomassetti.me/antlr-mega-tutorial/#chapter10)
* [1\. Setup ANTLR](https://tomassetti.me/antlr-mega-tutorial/#chapter11)
* [Instructions](https://tomassetti.me/antlr-mega-tutorial/#chapter12)
* [Executing the instructions on Linux/Mac OS](https://tomassetti.me/antlr-mega-tutorial/#chapter13)
* [Executing the instructions on Windows](https://tomassetti.me/antlr-mega-tutorial/#chapter14)
* [Typical Workflow](https://tomassetti.me/antlr-mega-tutorial/#chapter15)
* [2\. JavaScript Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter16)
* [3\. Python Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter17)
* [4\. Java Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter18)
* [5\. C\# Setup](https://tomassetti.me/antlr-mega-tutorial/#chapter19)
* [Alternatives If You Are Not Using Visual Studio Code](https://tomassetti.me/antlr-mega-tutorial/#chapter20)
* [Picking the Right Runtime](https://tomassetti.me/antlr-mega-tutorial/#chapter21)
* [Beginner](https://tomassetti.me/antlr-mega-tutorial/#chapter22)
* [6\. Lexers and Parsers](https://tomassetti.me/antlr-mega-tutorial/#chapter23)
* [7\. Creating a Grammar](https://tomassetti.me/antlr-mega-tutorial/#chapter24)
* [Top-down approach](https://tomassetti.me/antlr-mega-tutorial/#chapter25)
* [Bottom-up approach](https://tomassetti.me/antlr-mega-tutorial/#chapter26)
* [8\. Designing a Data Format](https://tomassetti.me/antlr-mega-tutorial/#chapter27)
* [9\. Lexer Rules](https://tomassetti.me/antlr-mega-tutorial/#chapter28)
* [10\. Parser Rules](https://tomassetti.me/antlr-mega-tutorial/#chapter29)
* [11\. Mistakes and Adjustments](https://tomassetti.me/antlr-mega-tutorial/#chapter30)
* [Mid-Level](https://tomassetti.me/antlr-mega-tutorial/#chapter31)
* [12\. Setting Up the Chat Project with JavaScript](https://tomassetti.me/antlr-mega-tutorial/#chapter32)
* [13\. Antlr.js](https://tomassetti.me/antlr-mega-tutorial/#chapter33)
* [14\. HtmlChatListener.js](https://tomassetti.me/antlr-mega-tutorial/#chapter34)
* [15\. Working with a Listener](https://tomassetti.me/antlr-mega-tutorial/#chapter35)
* [16\. Solving Ambiguities with Semantic Predicates](https://tomassetti.me/antlr-mega-tutorial/#chapter36)
* [17\. Continuing the Chat in Python](https://tomassetti.me/antlr-mega-tutorial/#chapter37)
* [18\. The Python Way of Working with a Listener](https://tomassetti.me/antlr-mega-tutorial/#chapter38)
* [19\. Testing with Python](https://tomassetti.me/antlr-mega-tutorial/#chapter39)
* [20\. Parsing Markup](https://tomassetti.me/antlr-mega-tutorial/#chapter40)
* [21\. Lexical Modes](https://tomassetti.me/antlr-mega-tutorial/#chapter41)
* [22\. Parser Grammars](https://tomassetti.me/antlr-mega-tutorial/#chapter42)
* [Advanced](https://tomassetti.me/antlr-mega-tutorial/#chapter43)
* [23\. The Markup Project in Java](https://tomassetti.me/antlr-mega-tutorial/#chapter44)
* [24\. The Main App.java](https://tomassetti.me/antlr-mega-tutorial/#chapter45)
* [25\. Transforming Code with ANTLR](https://tomassetti.me/antlr-mega-tutorial/#chapter46)
* [26\. Joy and Pain of Transforming Code](https://tomassetti.me/antlr-mega-tutorial/#chapter47)
* [27\. Advanced Testing](https://tomassetti.me/antlr-mega-tutorial/#chapter48)
* [28\. Dealing with Expressions](https://tomassetti.me/antlr-mega-tutorial/#chapter49)
* [29\. Parsing Spreadsheets](https://tomassetti.me/antlr-mega-tutorial/#chapter50)
* [30\. The Spreadsheet Project in C\#](https://tomassetti.me/antlr-mega-tutorial/#chapter51)
* [31\. Excel is Doomed](https://tomassetti.me/antlr-mega-tutorial/#chapter52)
* [32\. Testing Everything](https://tomassetti.me/antlr-mega-tutorial/#chapter53)
* [Final Remarks](https://tomassetti.me/antlr-mega-tutorial/#chapter54)
* [33\. Tips and Tricks](https://tomassetti.me/antlr-mega-tutorial/#chapter55)
* [Catchall Rule](https://tomassetti.me/antlr-mega-tutorial/#chapter56)
* [Channels](https://tomassetti.me/antlr-mega-tutorial/#chapter57)
* [Rule Element Labels](https://tomassetti.me/antlr-mega-tutorial/#chapter58)
* [Problematic Tokens](https://tomassetti.me/antlr-mega-tutorial/#chapter59)
* [34\. Conclusions](https://tomassetti.me/antlr-mega-tutorial/#chapter60)
* [The ANTLR Mega Tutorial as a PDF](https://tomassetti.me/antlr-mega-tutorial/#chapter61)
