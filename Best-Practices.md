# Table Of Content

* [`async`/`await`](#asyncawait-)
* [`var`, `let` and `const`](#var-let-and-const-)

# `async`/`await` [🔼](#table-of-content)

`async`/`await` are syntactic sugar for `Promise` to avoid `.then()` chaining hell. Use them most of the time to make your code more readable.

**Chaining Hell**
```js
function getUser() {
  return fetchUser()
    .then((user) => removePassword(user))
    .then((securedUser) => {
	  if (isNotOK(securedUser)) {
        return doingThings(securedUser);
      }

      return securedUser;
    })
    .catch((err) => {
	  // ERROR HERE
    });

getUser().then((user) => console.log(user));
```

**With `async`/`await`**
```js
async function getUser() {
  try {
    const user = await fetchUser();
    const securedUser = await removePassword(user);
  
    if (isNotOK(securedUser)) {
      return doingThings(securedUser);
    }

    return securedUser;
  } catch (err) {
    // ERROR HERE
  }
}

const user = await getUser();
console.log(user);
```

# `var`, `let` and `const` [🔼](#table-of-content)

Prefer the following order when you think of how to declare a variable:

## A `const` can't be reassigned.

```js
const url = "http://my-url.com";

// 🙈 Oups, forgot the 's'
url = "https://my-url.com"; // 💥 TypeError: invalid assignment to const `url'
```

## A `let` can be reassigned.


```js
let url = "http://my-url.com";

// 🙈 Oups, forgot the 's'
url = "https://my-url.com"; // ✔️ Works.
```

## A `var` is the weakest way to declare a variable, it is too permissive.

```js
var url = "http://my-url.com";

// 🙈 Oups, forgot the 's'
url = "https://my-url.com"; // ✔️ Works.
```

## Script to better understand how they works

For each declaration, we `console.log` the variable so we can see that `var` is dangerous the way it handles values.

```js
console.log(aVar); // ✔️ undefined (which is correct and should not be, because we didn't declare it, that's why var is dangerous).
var aVar = "a value";

console.log(aConst); // 💥 ReferenceError: can't access lexical declaration `b' before initialization
const aConst = "a value";

console.log(aLet); // 💥 ReferenceError: can't access lexical declaration `c' before initialization
let aLet = "a value";
```