# JSGFGen Wiki

 A Java library for programmically creating JSGF grammars.

JSGF stands for:<br />
**J**ava**S**peech<br />
**G**rammar<br />
**F**ormat<br /><br />
Specifications: http://www.w3.org/TR/jsgf/

# Usage
First make sure to include the latest release .jar in your buildpath.<br />
<br />
JSGF Gen uses the ```Grammar``` class as the main container for holding a grammar's [rules](http://www.w3.org/TR/jsgf/#20071). Create a ```Grammar``` object to start:<br />
```java
Grammar g = new Grammar();
```
The ```Grammar``` class is made to hold ```Rule``` objects. To create a Rule object:<br />
```java
Rule myRule = new Rule("greet", new Token("hello world"));
```
The first argument of the ```Rule``` constructor is a ```String``` containing the [rule name](http://www.w3.org/TR/jsgf/#16587). The following arguments is any class implementing the ```Expansion``` interface. A rule expansion is defined [here] (http://www.w3.org/TR/jsgf/#20480). A full list of classes implementing the ```Expansion``` interface can be found .<br />
After creating your rule(s), add it/them to the ```Grammar``` object:<br />
```java
g.addRule(myRule);
```
Once you have added all of your rules to the grammar, retrieve the textual representation of the grammar using:
```java
String text = g.compileGrammar();
```
The ```compileGrammar``` method returns a ```String``` containing the JSGF Grammar.