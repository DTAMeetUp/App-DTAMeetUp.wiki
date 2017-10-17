## Naming ##
### Variables and keywords ###
Use `UpperCamelCase` for classes, interfaces, enums, etc. and `lowerCamelCase` for
variables and methods names.

Class attributes aren't decorated in any way. Don't prefix or suffix with
underscores or m, etc. (TO DISCUSS)

### Files ###
All activities' names end with `Activity[.java]`.
For a given `FooBarActivity.java`, the associated xml file is named `activity_foo_bar.xml`.



## Miscelleanous ##
### Language ###

English eveywhere. Including comments.

### Protections ###

Use ```private``` for any attribute.
For constructors, methods, use the most restrictive protection when possible.
You can put private and change it later on if needed.
For methods called by buttons, the signature is always ```protected void [name](View view)``` 

### Brackets ###

Always a space between closing bracket and opening brace.
No space between class name and bracket, neither between method name and bracket :
```java
public MyObject() {
    public MyObject() {
```
A space between keyword (like if) and bracket.
```java
if (someCondition) {
    doSomething();
} else {
    while (someOtherCondition) {
        doSomethingElse();
    }
}
```
### Braces ###

Use K&R-style braces. Braces go on the same line everywhere :
```java
public MyObject() {
    public MyObject() {
        if (someCondition) {
            doSomething();
        } else {
            while (someOtherCondition) {
                doSomethingElse();
            }
        }
    }
}
```
Braces can be omitted for single-statement if's and the like, as long as it is
still legible.

### Tabs ###

Use tabs in Android Studio (with setting of 4 spaces per tab).

### Lines ###

Do not have trailing whitespace in your lines.

Lines should be 80 characters or less, as a soft limit. (TO DISCUSS)