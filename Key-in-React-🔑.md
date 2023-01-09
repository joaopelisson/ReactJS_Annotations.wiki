

### Why does it have to be unique ? 🤔 

- ℹ _We have to take into account that your application and component is rendered in three moments in React_

    1. When a state changes
    2. When ownership changes
    3. When a parent component re-renders


#### 📌 Knowing this, the Key in React helps to identify what is new and what is not

---

#### ⚠ At some point you will think or wonder why not use the array index as key
_and although it seems valid, it's not a good idea, and I'll explain why:_

ℹ If I change the position of an Item in the array, it will continue to have the same index, look at the simplified example below

```js
//Note that both arrays have different positions for numbers, but indices do not.
const arrayMock         = [1, 2, 3, 4, 5];
const arrayMockChanged  = [1, 2, 5, 4, 3];
```
and react in this case, will understand that there was no change, because the indexes remain the same!

#### That is, for keys, always use values ​​that are faithful to the information ✔