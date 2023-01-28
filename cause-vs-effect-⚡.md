```js

/*
 In this example, let's give the context where a form is being submitted (loading), and I want to disable the button and change the text

 Example 01 | ❌ 
 Note that although evaluating the naming is correct, we can improve this code by thinking about cause and effect.
*/
const isButtonDisabled = true;

return (
  <button disabled={isButtonDisabled}>
     <span></span>
      {isButtonDisabled ? 'Loading...'  : 'Submit' }
  </button>
);
```

```js
// Example 02 | ✔
const isFormSubmitting = true;
return (
  <button disabled={isFormSubmitting}>
     <span></span>
      {isFormSubmitting ? 'Loading...'  : 'Submit' }
  </button>
);
```
### Notice how clearer it is to read the same code:

_"I will disable the button when the form is being submitted"._

_"I will show the loading text when the form is being submitted"._

#### Always seeking to name your variables by the cause and never by the effect it will have! ⚡
