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

## IF

```
const weatherScore = (weather) => {

    let score
  
    weather == 'rainy' ? score = 1: score = 0
    weather == 'sunny' ? score = -1: score = 0
  
  
  return score
}

console.log(weatherScore('sunny')) //output -1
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

API

```
fetch('https://dog.ceo/api/breeds/image/random')
  .then(response => response.json())
  .then(json => console.log(json))
```
output 
message : "https://images.dog.ceo/breeds/terrier-bedlington/n02093647_2027.jpg"
status : "success"
