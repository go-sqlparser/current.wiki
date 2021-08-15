# Tool showing grammatical structure of Java code
https://theantlrguy.atlassian.net/wiki/spaces/ANTLR3/pages/2687336/Tool+showing+grammatical+structure+of+Java+code

Created by [TerenceP](https://theantlrguy.atlassian.net/wiki/people/557058:b4733a69-06fd-4cd9-80aa-926f25a5f1d8?ref=confluence&src=profilecard)  
Last updated: [Dec 05, 2008](https://theantlrguy.atlassian.net/wiki/pages/diffpagesbyversion.action?pageId=2687336&selectedPageVersions=10&selectedPageVersions=11)

A simple tool showing how a java source file is parsed, using the [Java grammar](http://openjdk.java.net/projects/compiler-grammar/antlrworks/Java.g) from [Openjdk javac compiler project with ANTLR-based Java grammar ](http://openjdk.java.net/projects/compiler-grammar). Here's a screenshot:

![](https://theantlrguy.atlassian.net/wiki/download/thumbnails/2687336/screenshot.png?version=1&modificationDate=1228501710000&cacheVersion=1&api=v2)

You can grab the source or runnable jar from the attachments on this page.

The tool is based on a very simple idea: embedding code in the grammar to create a node for every rule invocation. The result is a parse tree. As the parser parses a Java file, the tree is built as each rule is invoked.

Take the package declaration rule for example:

```
packageDeclaration
    :   'package' qualifiedName
        ';'
    ;
```

Tree construction code is embedded into this rule like this:

```
packageDeclaration returns [parent]
@init{
    parent = create a parent node called "package Declaration"
}
    :   'package'      { add "package" as a child to parent }
         qualifiedName { add return node from qualifiedName as a child }
        ';'
    ;
```

In fact, the code is general enough to be applied to every rule. So it's pretty easy to make such changes with an [ANTLR grammar for ANTLR grammars](http://www.antlr.org/grammar/ANTLR/ANTLRv3.g). This tool uses ANTLRv3.g to instrument the Java.g grammar in order to build parse trees. ANTLR has a [built-in facility to build parse trees](http://www.antlr.org/wiki/pages/viewpage.action?pageId=1760), but this tool demonstrates how to inject code into structured text files (another grammar in this case).

You should be able to run the file directly, or if not, save a copy of the tree.jar, then run

    java -jar tree.jar
