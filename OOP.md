![image](https://user-images.githubusercontent.com/43184649/236387241-184bd88e-6545-4efa-8fbe-7d24bcd53b32.png)

Example:

![Screenshot_2023-05-07_18-02-34](https://user-images.githubusercontent.com/43184649/236724365-6850c886-9da4-4e8a-9ac4-774d8e2df81d.png)

```
class Bank{
  constructor(balance){
    this.balance = balance
  }
  withdraw(amount){
    if(this.balance - amount <= 0){
      console.log('you do not have enough money')
      return // do not continue with the next code
    }
    this.balance -= amount
    console.log('withdraw: ' + `${amount}` )
        console.log({balance: this.balance})
  }
  deposit(amount){
    this.balance += amount
    console.log('deposited: ' + `${amount}` )
    console.log({balance: this.balance})
  } 
}

const obj1 = new Bank(100)

console.log(obj1.balance)

obj1.deposit(100)
obj1.withdraw(10)
obj1.withdraw(1000)
```

![image](https://user-images.githubusercontent.com/43184649/236724317-2c1c5254-352d-478f-8c91-0f707d4e678b.png)

