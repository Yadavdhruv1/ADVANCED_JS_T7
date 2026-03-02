# JavaScript `this` Keyword – Class 1 Notes

## 1. What is `this` in JavaScript?

`this` is a special keyword in JavaScript that refers to an **object**.

The most important rule:

> `this` depends on **how a function is called**, not where it is written.

Example:

```javascript
const person = {
  name: "Dhruv",
  greet: function() {
    console.log(this.name);
  }
};

person.greet();
```

Output:

```
Dhruv
```

Here:

```
this = person
```

---

# 2. Runtime Binding

The value of `this` is **not decided when writing the code**.

It is decided **when the function runs**.

This is called **runtime binding**.

Example:

```javascript
function show() {
  console.log(this);
}

show();
```

The value of `this` depends on **how the function is executed**.

---

# 3. Four Main Situations for `this`

1. Global context  
2. Inside a regular function  
3. Inside an object method  
4. Inside a function within a method  

---

# 4. Global Context

Global context means **outside any function or object**.

Example:

```javascript
console.log(this);
```

### Browser

```
this = window
```

Output example:

```
Window { ... }
```

### Node.js

```
this = {}
```

Node.js returns an **empty object**.

---

# 5. `this` Inside a Normal Function

Example:

```javascript
function show() {
  console.log(this);
}

show();
```

The behavior depends on **strict mode**.

---

# 6. Non-Strict Mode

If strict mode is **not enabled**:

### Browser

```
this = window
```

Example:

```javascript
function show() {
  console.log(this);
}

show();
```

Output:

```
Window {...}
```

### Node.js

```
this = global
```

Node.js global object is called **global**.

Example output:

```
global {...}
```

---

# 7. Strict Mode

Strict mode is enabled using:

```javascript
"use strict";
```

Example:

```javascript
"use strict";

function show() {
  console.log(this);
}

show();
```

Output:

```
undefined
```

Rule:

| Mode | this value |
|-----|-----|
| Non-strict | global object |
| Strict | undefined |

---

# 8. Why Strict Mode Exists

Without strict mode, JavaScript can accidentally modify the global object.

Example:

```javascript
function setName() {
  this.name = "Dhruv";
}

setName();
```

Without strict mode:

```
window.name = "Dhruv"
```

This pollutes the global object.

Strict mode prevents this.

Instead:

```
this = undefined
```

---

# 9. `this` Inside an Object Method

A **method** is a function inside an object.

Example:

```javascript
const user = {
  name: "Dhruv",
  greet: function() {
    console.log(this.name);
  }
};

user.greet();
```

Output:

```
Dhruv
```

Here:

```
this = user
```

Rule:

> Inside object methods, `this` refers to the **object that calls the method**.

---

# 10. Function Inside a Method

Example:

```javascript
const user = {
  name: "Dhruv",
  greet: function() {

    function sayHi() {
      console.log(this);
    }

    sayHi();
  }
};

user.greet();
```

### Non-Strict Mode (Browser)

Output:

```
window
```

Because `sayHi()` is called as a **normal function**.

```
this = window
```

### Strict Mode

```
undefined
```

---

# 11. Browser Behavior Summary

| Situation | this |
|---|---|
| Global context | window |
| Normal function (non strict) | window |
| Normal function (strict) | undefined |
| Object method | object |
| Function inside method (non strict) | window |
| Function inside method (strict) | undefined |

---

# 12. Node.js Behavior Summary

| Situation | this |
|---|---|
| Global context | {} |
| Normal function (non strict) | global |
| Normal function (strict) | undefined |
| Object method | object |
| Function inside method (non strict) | global |
| Function inside method (strict) | undefined |

---

# 13. Arrow Functions

Arrow functions behave differently.

Key rule:

> Arrow functions **do not have their own `this`**.

They inherit `this` from the **surrounding scope**.

This is called **lexical `this`**.

---

# 14. Arrow Function Example

```javascript
const user = {
  name: "Dhruv",
  greet: () => {
    console.log(this.name);
  }
};

user.greet();
```

Output:

```
undefined
```

Because arrow functions do **not bind `this` to the object**.

Instead they inherit it from the **global scope**.

---

# 15. Correct Way to Write Object Methods

Correct:

```javascript
const user = {
  name: "Dhruv",
  greet: function() {
    console.log(this.name);
  }
};
```

Wrong:

```javascript
const user = {
  name: "Dhruv",
  greet: () => {
    console.log(this.name);
  }
};
```

---

# 16. Arrow Functions in Nested Functions

Arrow functions are useful inside methods.

Example:

```javascript
const user = {
  name: "Dhruv",

  greet: function() {

    const sayHi = () => {
      console.log(this.name);
    };

    sayHi();
  }
};

user.greet();
```

Output:

```
Dhruv
```

Because the arrow function inherits `this` from `greet()`.

```
this = user
```

---

# 17. Interview Golden Rule

> `this` depends on **how the function is called**, not where it is written.

Example:

```javascript
const user = {
  name: "Dhruv",
  greet: function() {
    console.log(this.name);
  }
};

const greetFunction = user.greet;

greetFunction();
```

Output:

```
undefined
```

Because the function is called as a **normal function**, not as a method.

---

# 18. Key Takeaways

1. `this` is determined at **runtime**.
2. It depends on **how the function is called**.
3. Strict mode makes `this` **undefined** in normal functions.
4. Arrow functions use **lexical `this`**.
5. Always use **regular functions for object methods**.

---

# 19. Simple Mental Model

```
Normal function → Who called me?
Arrow function → Who is my parent?
```