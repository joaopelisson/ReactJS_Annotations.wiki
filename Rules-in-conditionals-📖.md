When we are going to do some validation, we should always make it easier to understand.

Avoiding negations in conditionals is one of them, of course there will be cases that don't harm the code, but always keep that in mind! 🧠

See the example below:

```js
// bad code ❌

const isUserOlderThan18Years = true;
const isUserLivesOnBrazil = true;

if(!isUserOlderThan18Years && !isUserLivesOnBrazil) {...};

//Now let's see how we can simplify the rewriting of this same conditional without using negation! 

// good code ✅

const isUserYoungerThan18Years = true;
const doesUserLivesOutsideBrazil = true;

if(isUserYoungerThan18Years && doesUserLivesOutsideBrazil) {...};


```

Early return VS else

```js
//Early return example

function isUserOlderThan18Years(user){ 
   // ❌
   if(!user){
      return { error: true };
   } else {
     return user.age >= 18;
   }
}

//Shall we simplify now?

function isUserOlderThan18Years(user){ 
   // ✅
   if(!user){
      return { error: true };
   }
    
   return user.age >= 18;
   
}

//that is, try to use the else only when the early return is not explicit in the code!

```

Another point we should consider is to avoid nested conditionals! (avoid doing if inside if, if you have that possibility, do one below the other)

```js
//examples bad codes about ❌

user.age >= 18 ? user.age === 18 ? {...} :  {...} : {...} 

if (user.age > 18) {  
  if(...){...}
} 


```