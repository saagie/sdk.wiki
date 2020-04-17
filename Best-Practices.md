# Table Of Content

* [`async`/`await`](#asyncawait-)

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