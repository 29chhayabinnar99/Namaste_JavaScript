Javascript is a synchronous and sinlge threaded language
Everything in js happen inside "Execution context"
Execution Context has two phases:

1. Memory Creation Phase (also called Variable Environment)

- Variables are stored with undefined
- Functions are stored with their full definitions

2. Code Execution Phase (Thread of Execution)

- Code runs line by line
- Values are assigned
- Functions are invoked

# WHat is Hoisting?

JavaScript automatically moves variables and function declarations to the top of their scope in memory before code execution.

Variables declared with var → hoisted as undefined
veriables declared with let / const -> it will give reference error
Functions → hoisted with their full code
Function Expression -> veriable is hoisted as undefined

| Feature       | var               | let                   | const                           |
| ------------- | ----------------- | --------------------- | ------------------------------- |
| Scope         | Function / Global | Block `{}`            | Block `{}`                      |
| Hoisting      | Yes, undefined    | Yes, TDZ              | Yes, TDZ                        |
| Reassignment  | ✅ Allowed        | ✅ Allowed            | ❌ Not allowed (except objects) |
| Redeclaration | ✅ Allowed        | ❌ Not allowed        | ❌ Not allowed                  |
| Use Case      | Old style, avoid  | Variables that change | Constants / fixed values        |

# What is undefined in js?

a variable exists, but it has not been assigned a value yet
let x;
console.log(x); // undefined

# null

“nothing” or “empty on purpose.”
let user = null;
console.log(user); // null
what is the output console.log(typeof null);?

- Answer: "object"
- Follow-up: Why? → historical bug in JS

null == undefined // true ✅ (special case)
In JavaScript’s abstract equality (==), there is a special rule where null and undefined are considered equal to each other and no other values

# Scope

- where you can access veriable or function in your code
- lexical scope -Lexical scope depends on where function is defined, NOT where it is called

let x = 5;
function test() {
console.log(x);
}
function run() {
let x = 10;
test();
}
run();
o/p - 5
test is defined in the global scope, so it captures the global x. Even though it is called inside run, it does not use run’s x because JavaScript uses lexical scoping

# tdz

TDZ means the time when a let or const variable has been hoisted into memory, but has not yet been initialized.

type of veriable
