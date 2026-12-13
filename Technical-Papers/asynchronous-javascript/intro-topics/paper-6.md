# Callback Hell in JavaScript

## 1. What is Callback Hell?

- Multiple callbacks nested inside one another.
- Common when asynchronous operations depend on previous results.
- Also called the **Pyramid of Doom**.

## 2. Example

```javascript
getUser(function(user) {
    getOrders(user.id, function(orders) {
        getOrderDetails(orders[0].id, function(details) {
            getDeliveryStatus(details.id, function(status) {
                console.log(status);
            });
        });
    });
});
```

**Execution flow:** User → Orders → Order details → Delivery status.

## 3. Problems

- Difficult to read, debug and maintain.
- Deep nesting and complicated error handling.

## 4. Solution: Promises

```javascript
getUser()
    .then(user => getOrders(user.id))
    .then(orders => getOrderDetails(orders[0].id))
    .then(details => getDeliveryStatus(details.id))
    .then(status => console.log(status))
    .catch(error => console.log(error));
```

Promises flatten the chain and allow centralized error handling.

## 5. Solution: Async/Await

```javascript
async function showDeliveryStatus() {
    try {
        const user = await getUser();
        const orders = await getOrders(user.id);
        const details = await getOrderDetails(orders[0].id);
        const status = await getDeliveryStatus(details.id);
        console.log(status);
    } catch (error) {
        console.log(error);
    }
}
showDeliveryStatus();
```

Async/await makes asynchronous code look sequential without blocking the entire JavaScript thread. Both solutions assume Promise-returning APIs.

## 6. Comparison

| Callbacks | Promises | Async/Await |
|---|---|---|
| Nested functions | Chaining | Sequential style |
| Manual error handling | .catch() | try...catch |
| Can become difficult to read | Cleaner | Easy to read |

## Connection with Inversion of Control

IoC means handing control of callback execution to another function. Callback hell means excessive callback nesting. They are different concepts. Promises provide a standardized way to handle asynchronous results, but do not eliminate IoC entirely.
