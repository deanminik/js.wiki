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

## API

```
fetch('https://dog.ceo/api/breeds/image/random')
  .then(response => response.json())
  .then(json => console.log(json))
```
output 
message : "https://images.dog.ceo/breeds/terrier-bedlington/n02093647_2027.jpg"
status : "success"

### fecth 

To find data from somewhere.

Asynchronous programming. So it doesn't the order, this returns the result when it finishes.
![image](https://user-images.githubusercontent.com/43184649/235781905-ad2fb97b-9085-42c5-8cc3-659c934307a0.png)

![Screenshot_2023-05-02_14-46-49](https://user-images.githubusercontent.com/43184649/235782284-168b4f93-72ea-4c3c-8b97-7cff17bbcdc0.jpeg)

 

