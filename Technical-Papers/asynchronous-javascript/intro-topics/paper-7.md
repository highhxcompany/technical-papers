# Inversion of Control (IoC) in JavaScript Callbacks

## 1. What is Inversion of Control?

Inversion of Control (IoC) means transferring control of a particular operation from our code to another function, library, or framework.

Normally, we decide when to execute a function. With callbacks, we pass a function to another function and allow it to decide when to execute it.

This is commonly explained using the phrase: **“Don't call us; we'll call you.”**

## 2. Normal function execution

```javascript
function sayHello() {
    console.log("Hello!");
}

sayHello();
```

Output:

```text
Hello!
```

Here, we directly call `sayHello()`. We control when the function executes.

## 3. Inversion of Control using callbacks

```javascript
function greet(name, callback) {
    console.log("Hello, " + name);
    callback();
}

function sayBye() {
    console.log("Goodbye!");
}

greet("Manish", sayBye);
```

Output:

```text
Hello, Manish
Goodbye!
```

### Step-by-step explanation

1. We define the `greet()` function, which accepts a name and a callback.
2. We define the `sayBye()` function.
3. We pass `sayBye` as an argument without parentheses.
4. The `greet()` function prints the greeting.
5. The `greet()` function decides when to execute `callback()`.
6. The callback executes `sayBye()`.

Here, the control of executing `sayBye()` is transferred to `greet()`. This is Inversion of Control.

## 4. Function reference vs function call

```javascript
greet("Manish", sayBye);   // Passes the function reference
```

```javascript
greet("Manish", sayBye()); // Executes immediately and passes its return value
```

The second example is incorrect for this callback because `sayBye()` returns `undefined`, and `greet()` will attempt to call it as a function.

## 5. Real-world example: setTimeout()

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Hello after 2 seconds");
}, 2000);

console.log("End");
```

Output:

```text
Start
End
Hello after 2 seconds
```

We provide a callback to `setTimeout()`. The runtime manages the timer and schedules the callback for execution after at least approximately two seconds, when the event loop can execute it.

We do not directly execute the callback. The runtime controls its execution.

## 6. Synchronous and asynchronous callbacks

IoC does not necessarily mean asynchronous execution.

### Synchronous callback

```javascript
[1, 2, 3].forEach((number) => {
    console.log(number);
});
```

`forEach()` controls when and how many times the callback executes. It executes synchronously for this array.

### Asynchronous callback

```javascript
setTimeout(() => {
    console.log("Task completed");
}, 1000);
```

The runtime schedules the callback to execute later.

Both examples demonstrate IoC.

## 7. Event listeners

```javascript
const button = document.querySelector("button");

button.addEventListener("click", () => {
    console.log("Button clicked");
});
```

Assuming the page contains a button, the browser executes the callback whenever a click event is dispatched to it. We register the function, but the browser controls its execution.

## 8. Why is IoC useful?

- **Reusability:** The same function can accept different callbacks.
- **Flexibility:** We can customize behavior without changing the receiving function.
- **Separation of concerns:** One function handles the operation while another handles the custom behavior.
- **Event-driven programming:** Functions can respond to events.
- **Asynchronous programming:** Code can respond to operations that finish later.

## 9. What are the problems with IoC in callbacks?

When we pass a callback to another function or third-party library, we depend on that function to execute it correctly.

It might:

- Execute the callback too early or too late.
- Execute the callback multiple times unexpectedly.
- Never execute the callback.
- Pass incorrect arguments.
- Handle errors incorrectly.

Example:

```javascript
function processPayment(callback) {
    callback();
    callback(); // Unexpected duplicate execution
}

processPayment(() => {
    console.log("Payment completed");
});
```

The message prints twice. If the callback performs a real side effect, duplicate execution could cause problems. This example only prints a message; it does not process a real payment.

## 10. How do Promises help?

Promises provide a standardized way to handle asynchronous results.

```javascript
const task = new Promise((resolve) => {
    resolve("Success");
    resolve("Another success");
});

task.then((result) => {
    console.log(result);
});
```

Output:

```text
Success
```

A Promise settles only once. Subsequent attempts to resolve or reject it do not change its settled outcome.

Promises help provide predictable callback scheduling, error propagation, and chaining. However, they do not eliminate IoC completely or guarantee that an external operation will finish. A Promise can remain pending indefinitely.

## 11. IoC vs callback hell

| Inversion of Control | Callback hell |
|---|---|
| Delegating control of execution | Excessively nested callbacks |
| Can occur with a single callback | Usually occurs with multiple nested callbacks |
| A general programming principle | A code readability and maintenance problem |
| Not inherently a problem | Often makes code difficult to maintain |

## 12. Simple real-life analogy

Imagine ordering food at a restaurant and giving the waiter your phone number.

Instead of repeatedly checking whether your food is ready, you allow the waiter to call you when it is ready.

- You provide the callback (your contact details).
- The waiter controls when to contact you.
- You respond when contacted.

Similarly, in JavaScript, we provide a callback and another function or system decides when to execute it.
