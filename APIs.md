https://rapidapi.com/

This web app provides excellent APIs, the documentation is easy to understand 

Select the category 

![image](https://user-images.githubusercontent.com/43184649/236322461-4c7b35c5-f9b4-4f2d-acdb-596218192aee.png)

There is a plan to consume the service so be aware

![image](https://user-images.githubusercontent.com/43184649/236322760-8e03ec2d-e0f9-42d5-a073-d4af7855d4c7.png)

So select the free one 

![image](https://user-images.githubusercontent.com/43184649/236323288-ac773b37-acf5-43cf-b2c0-41af3003b53b.png)

You can select the language to work 

![image](https://user-images.githubusercontent.com/43184649/236323024-3fdb7165-3500-41d9-80b9-34927d8d9391.png)

In this weather API you can test it by adding the lat and log of the area you are looking for 

![image](https://user-images.githubusercontent.com/43184649/236325968-c5f8c701-10ca-4078-bb76-42290096d318.png)


## Error with fetch provided

Sometimes when you want a js fetch code provided like this 

![image](https://user-images.githubusercontent.com/43184649/236330596-24ba614e-ef1a-4ad2-9d37-b9396c20c734.png)

This can generate an error like this: 

![image](https://user-images.githubusercontent.com/43184649/236330795-e215f929-da07-4923-be15-b1728efc8fbd.png)

The reason is **await** needs to work with **async** so the recommendation is to create a function like this: 

![image](https://user-images.githubusercontent.com/43184649/236333271-eecde546-2cf2-4808-861b-be96705f9cff.png)

Another suggestion is to change the function Text into json() to be able to access to the specific data easily. Thas for this API, remember every API is different 

![image](https://user-images.githubusercontent.com/43184649/236334624-e460f5ea-3516-41f1-aef3-3f9ac011ff0c.png)
 
```
const url = 'https://weatherapi-com.p.rapidapi.com/current.json?q=cartago%20costa%20rica';
const options = {
  method: 'GET',
  headers: {
    'X-RapidAPI-Key': 'c9cab0867dmsh371fc99a2707436p10de1fjsn3ca7812a559c',
    'X-RapidAPI-Host': 'weatherapi-com.p.rapidapi.com'
  }
};

const test = async () => {
  try {
    const response = await fetch(url, options);
    const result = await response.json();
    console.log(result);
  } catch (error) {
    console.error(error);
  }
}

test()
```
