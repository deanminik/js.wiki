Welcome to the js wiki!

## Print in console

```
thrown 'this is an error message printed in the console of your browser'
```

## Do not run this code 

```
 if(myNumber <= 1){
    return
//code without and below this conditional won't run... 
  }
```

## Methods

### Random
```
const randomSelectFromArray = (fruits) => {
  const randomNumber = Math.floor(Math.random() * fruits.length)
  return fruits[randomNumber]
  
}
fruits = ['🍌', '🍎', '🍊', '🍐']

console.log(randomSelectFromArray(fruits)) //output maybe 🍐

```

### Arrays

#### Loops

##### forEach

```
const array1 = ['🍌', '🍎', '🍊', '🍐']

array1.forEach(element => console.log(element)); //output '🍌', '🍎', '🍊', '🍐'

```