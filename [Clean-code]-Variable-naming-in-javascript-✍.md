# Ways to apply clean code with javascript 🚀

###  Variable naming ✍


_Example of dirty code before naming concept is applied_

_**Remember, clean code has nothing to do with code size or variable size!**_ 
```js
const users = ['João', 'Pedro', 'JP']

const filtered = users.filter(u => {
   return u.startWith('J')
}); // ❌ dirty code

//applying clean code.. 

const usersStartingWithLetterJ = users.filter(user => {
 return user.startsWith('J'); 
}); // ✔ clean code
```
### What should be avoided ⚠

#### Avoid generic names, example:
- data
- response
- list
- args
- params

_Generic names are when they talk about the data structure but don't talk about the data I have in it._

_example:_
```js
function getUsers() {
  const data = getUsersFromDatabase();
  return data;
} // ❌ dirty code

//applying clean code..

function getUsers() {
  const users = getUsersFromDatabase();
  return users;
} // ✔ clean code
```
