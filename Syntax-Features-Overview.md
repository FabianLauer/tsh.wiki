
The following table lists available syntax features and the current status of their implementation in the parser.


👌 on master, stable

⚒ on master, potentially buggy

⌛ not implemented or not on master branch



| Feature                              | Syntax Example               | Status |
| ------------------------------------ | ---------------------------- | ------ |
|                                      |                              |        |
| **Function Declarations**            | `func name() { ... }`        | 👌     |
| (Anonymous) Functions as Expessions  | `func () { ... }`            | ⚒     |
|                                      |                              |        |
| **Variable Declarations**            | `let`, `const`               | 👌     |
|                                      |                              |        |
| **Class Declarations**               | `class`                      | 👌     |
| Class Instance Variable Declarations |                              | 👌     |
| Class Instance Method Declarations   |                              | 👌     |
| Init Methods                         |                              | ⌛      |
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
| Binary Operations                    | `a + b`, `2 * 3`, `a = b`    | ⚒      |
| Unary Operations                     | `a++`                        | ⚒      |
| Function Calls                       | `fn()`, `fn(a, b, c)`, ...   | ⚒      |
| Property Access                      | `a.b.c`                      | ⚒      |
| Expression Lists                     | `a, b`, `1, 2, 3`, ...       | ⚒      |
|                                      |                              |        |
| **LITERALS**                         |                              |        |
| String Literals                      | `""`, `"text"`, ...          | ⚒      |
| Numeric Literals                     | `1`, `2`, ...                | ⚒      |
| Array Literals                       | `[1, 2, 3]`, `[ ]`, ...      | ⌛      |
|                                      |                              |        |
| **PACKAGES**                         |                              |        |
| Basic Import Statements              | `import "./file"`            | ⚒      |
| Basic Export Statements              | `export varName`             | ⚒      |
|                                      |                              |        |
| **TYPES**                            |                              |        |
| Array Type Expressions               | `Int[]`, `String[]`, …       | ⌛      |
| Type Aliases                         |                              | ⌛      |
|                                      |                              |        |
| **POLYMORPHISM**                     |                              | ⌛      |
|                                      |                              |        |