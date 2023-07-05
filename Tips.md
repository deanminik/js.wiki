Welcome to the js wiki!


DOM Document object Model practically HTML itself

## addEventListener
```
variable.onclick = () =>{
    console.log('...')
}

variable.addEventListener('click', function (){
  console.log('...')
})

variable.addEventListener('keyup', function (){
  console.log('...')
})
```

**event or e**

```
document.addEventListener('keydown', function(event){
  if(event.key == 'q'){
    console.log('you pressed q')
  }
})
```

## audio tags <audio></audio> 

```
variable.getElementById('punch').play()
```


## Error message in console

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
### Random value from an array

![image](https://user-images.githubusercontent.com/43184649/236114128-ede88ed9-1795-43b9-8404-fdd2eba8069c.png)

this (Math.random() * 4) will select from index 0 to 3

```
const randomNumber = [100, 200, 300, 400][Math.floor(Math.random() * 4)]
```

### Arrays

#### Loops

##### map

map is a kind of loop that returns an array 

```
myArray.map(forEachElementDoSomething => {console.log('...')})
```

##### forEach

```
const array1 = ['🍌', '🍎', '🍊', '🍐']

array1.forEach(element => console.log(element)); //output '🍌', '🍎', '🍊', '🍐'

```
##### for
For loops -> when you KNOW how many times you want to loop 

```
  for(EachElement in objectOrArray){
    // console.log(stat)
  }
```

##### While
While loops -> when you are NOT SURE how many times you want to loop

```
let num = 0
while (num < 5) {
  console.log("looping")
  num++
}
```

##### Return an array of another array or object 

console.log(Object.keys(character.powerstats)) //output 

![image](https://user-images.githubusercontent.com/43184649/236043544-0284e369-2a5e-4c20-91b3-1a11192de4c6.png)

![image](https://user-images.githubusercontent.com/43184649/236044511-42c411f3-cb00-46ef-8c66-7e732c9bac86.png)

##### Creating my own push array method 
```
Array.prototype.myPush = function(item) {
  this[this.length] = item 
  return this
}

const fruits = ['🍌', '🍓', '🍪', '🍐', '🍎']
fruits.myPush('🥝')
fruits.myPush('🍪')
fruits.myPush('🍓')
fruits.myPush('🍊')
console.log(fruits)
```

## Asynchronous Programming

**Metaphoric example**

![image](https://user-images.githubusercontent.com/43184649/236110030-01616521-9100-4941-a679-e7629c5f00a9.png)

### Promises 

![image](https://user-images.githubusercontent.com/43184649/236112267-2e970bdb-8795-46e6-8601-75c108bf1868.png)

![image](https://user-images.githubusercontent.com/43184649/236113042-03b57fbd-eaa7-40e7-bf40-2c89d8030d3d.png)


### API

```
fetch('https://dog.ceo/api/breeds/image/random')
  .then(response => response.json())
  .then(json => console.log(json))
```
output 
message : "https://images.dog.ceo/breeds/terrier-bedlington/n02093647_2027.jpg"
status : "success"

### Fetch 

Fetch is a promise 

![image](https://user-images.githubusercontent.com/43184649/236115624-a1bb3705-f585-47c1-bb3e-a9d9884a5190.png)


To find data from somewhere.

Asynchronous programming. So it doesn't matter the order, this returns the result when it finishes.

![Screenshot_2023-05-02_14-46-49](https://user-images.githubusercontent.com/43184649/235782284-168b4f93-72ea-4c3c-8b97-7cff17bbcdc0.jpeg)

Fetch returns a javascript promise

:arrow_right: **fetch('https://dog.ceo/api/breeds/image/random')**

Once we have the data back, then I turn that data into JSON 

:arrow_right: **.then(response => response.json())**

and finally, we do whatever we want with that JSON data

:arrow_right: **.then(json => console.log(json))**

 
![image](https://user-images.githubusercontent.com/43184649/235785792-b4904578-84ef-44a7-8828-4babe5828631.png)

#### Async & Await 

If you will go to consume something from the internet the %99 you will use a synchronous method

```
const getDog = asyn () => {
  
}
```

**This is without Async & Await**

```
fetch('https://dog.ceo/api/breeds/image/random')
  .then(response => response.json())
  .then(json => console.log(json))

```

**This is with Async & Await best option and clean**

```
const getDog = async () => {
  const url = 'https://dog.ceo/api/breeds/image/random'
  const response = await fetch(url)
  const data = await response.json()
  console.log(data)
}
```

![image](https://user-images.githubusercontent.com/43184649/236122066-5cbfb94a-1b58-43ec-a53c-0c0e1c74ef58.png)

If you want to replace the previous example with  Async & Await :

![image](https://user-images.githubusercontent.com/43184649/236126067-61fbafa9-eb34-4aaa-ae64-fe4d89bba6b9.png)

use this:

![image](https://user-images.githubusercontent.com/43184649/236126278-be0e643e-ebd5-43ab-a515-f340c8468881.png)

**Another example of working with values**

![image](https://user-images.githubusercontent.com/43184649/236130731-bf755ecd-71b5-4ccd-a9fb-2466d1749cfe.png)

Why we called the function in that way and not with a console.log at the beginning? The reason is that we are
calling a function that is a **promise** with an **Async task**

![image](https://user-images.githubusercontent.com/43184649/236131071-e9e8f05d-e72f-45f2-84bf-dc883fb2ca96.png)

So to extract the value there are 2 ways: 

Adding a **await**

![image](https://user-images.githubusercontent.com/43184649/236131310-ef19dab2-f07b-48b5-8f10-21b9c8eaa249.png)

or 

![image](https://user-images.githubusercontent.com/43184649/236131370-a4b8f4d1-42d8-4a8e-b46a-652b5ecacf16.png)

##### How to activate many awaits->Promises at the same time?

Normally the awaits->Promises are activated only if the first awaits has been activated 

![image](https://github.com/deanminik/js/assets/43184649/3ee3bdd8-0657-4696-bca3-db4a0ffd5558)

Follow this code to activate the Promises at the same time 
![image](https://github.com/deanminik/js/assets/43184649/bfd2dfe9-c2e9-4603-8d3d-ec1e99c2026b)

Now we have a collection of Promises 
Important: if you get an error from just one promise of my collection, then the entire resp Promise will return an error 



