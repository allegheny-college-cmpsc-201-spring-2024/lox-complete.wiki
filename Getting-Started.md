![CMPSC 201 - Course Banner](https://github.com/allegheny-college-cmpsc-201-spring-2024/lox/assets/1552764/0d19b10c-887f-4d84-b490-df79bebca386)

# `CMPSC 201`: Programming Languages 

This wiki describes the toolchain necessary to run the implementation of the Lox programming language interpreter collected for use with the Spring 2024 iteration of [Allegheny College's CMPSC 201: Programming Languages course](https://github.com/allegheny-college-cmpsc-201-spring-2024/). It is taken from Robert Nystrom's book [_Crafting Interpreters_](https://craftinginterpreters.com/contents.html).

## Dependencies

This repository contains the Java interpreter implementation of the Lox programming language, or `jlox`. To compile and run the code supplied, this repository uses:

* [Java JDK/JRE](https://www.oracle.com/java/technologies/downloads/)
* [Apache Maven](https://maven.apache.org/)
* [Microsoft VSCode](https://code.visualstudio.com/)

However, instead of downloading and installing each component piecemeal, VSCode's Marketplace features plugins that accommodate both the Java runtime and Maven integration. For those favoring individual installation, use the links above. For folks with VSCode installed:

* Download the appropriate Java resources from the [VSCode "Java in Visual Studio Code" guide](https://code.visualstudio.com/docs/languages/java)
* The [VSCode Extension Pack for Java](https://code.visualstudio.com/docs/java/java-build) which features the Maven build platform