
The following table lists available syntax features and the current status of their implementation in the parser.


👌 on master, stable

⚒ on master, potentially buggy

⌛ not implemented or not on master branch



| Feature                              | Syntax Example               | Status |
| ------------------------------------ | ---------------------------- | ------ |
|                                      |                              |        |
| **Function Declarations**            | `func name() { ... }`        | 👌     |
| (Anonymous) Functions as Expessions  | `func () { ... }`            | ⌛     |
|                                      |                              |        |
| **Variable Declarations**            | `let`, `const`               | 👌     |
|                                      |                              |        |
| **Class Declarations**               | `class`                      | 👌     |
| Class Instance Variable Declarations |                              | 👌     |
| Class Instance Method Declarations   |                              | 👌     |
| Static Class Variable Declarations   | `static let`, `static const` | ⚒      |
| Static Class Method Declarations     | `static func`                | ⌛      |
| Class Access Modifiers               | `private`, `protected`       | ⌛      |
| Operator Overload Declarations       |                              | ⌛      |
|                                      |                              |        |
| **CONTROL FLOW**                     |                              |        |
| Conditionals                         | `if`, `else if`, `else`      | ⚒      |
| For Loops                            | `for`                        | ⌛      |
| Switch Statements                    | `switch ... case`            | ⌛      |
|                                      |                              |        |
| **EXPRESSIONS**                      |                              |        |
| Binary Operations                    |                              | ⚒      |
| Unary Operations                     |                              | ⚒      |
| Function Calls                       |                              | ⌛      |
| Property Access                      |                              | ⚒      |
|                                      |                              |        |
| **LITERALS**                         |                              |        |
| String Literals                      |                              | ⚒      |
| Numeric Literals                     |                              | ⚒      |
| Array Literals                       |                              | ⌛      |
|                                      |                              |        |
| **PACKAGES**                         |                              |        |
| Basic Import Statements              |                              | ⚒      |
| Basic Export Statements              |                              | ⚒      |
|                                      |                              |        |
| **TYPES**                            |                              |        |
| Array Type Expressions               | `Int[]`, `String[]`, …       | ⌛      |
| Type Aliases                         |                              | ⌛      |
|                                      |                              |        |
| **POLYMORPHISM**                     |                              | ⌛      |
|                                      |                              |        |