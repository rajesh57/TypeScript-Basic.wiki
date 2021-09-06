
#### Array 

--------------------------------------------------------------------------------------------------------


#### Example
```js
  const listItems = [
{name: 'Bike', price : 100},
{name: 'TV', price : 200},
{name: 'Album', price : 10},
{name: 'Book', price : 5},
{name: 'Phone', price : 500},
{name: 'Computer', price : 1000},
{name: 'Keyboard', price : 25},
{name: 'Bike', price : 750},
];

```

#### Filter

Filter elements in the array. It will rerurn new array with filtered items

for this example it will return 100 and less than elements

We can retuns true or false.

```js

 const filterItems = listItems.filter((listItem) => {
   return listItem.price <= 100;
});

```
output:
   
```js
[
  {
    "name": "Bike",
    "price": 100
  },
  {
    "name": "Album",
    "price": 10
  },
  {
    "name": "Book",
    "price": 5
  },
  {
    "name": "Keyboard",
    "price": 25
  }
]

```
--------------------------------------------------------------------------------------------------------

#### Map

Its take a array convert in to new array

```js

 const itemsName = listItems.map((listItem)=> {
   return listItem.name;
});

```

output:
   
```js
[
  "Bike",
  "TV",
  "Album",
  "Book",
  "Phone",
  "Computer",
  "Keyboard",
  "Bike"
]

```
--------------------------------------------------------------------------------------------------------

#### Find

Find a single element or object in the array 
We can return TRUE or FALSE

```js

 const findName = listItems.find((listItem)=> {
  return listItem.name === 'TV';
});

```

output:
   
```js
{
  "name": "TV",
  "price": 200
}
```
--------------------------------------------------------------------------------------------------------

#### forEach

Get a single element in the array (like a for loop)

```js

listItems.forEach((listItems) => {
  console.log("listItems==",listItem.name);
});

});

```

output:
   
```js
  Bike
  TV
  Album
  Book
  Phone
  Computer
  Keyboard
  Bike
```
--------------------------------------------------------------------------------------------------------
#### some

Check one the element in the array match the condtion returns true it returns final value is true

```js

const  hasExpenseItem = listItems.every((listItem) => {
  return listItem.price <= 100  // output is true: - two items in the array less than 100
  return listItem.price <= 0    // output is false: - no items is <= 0 
 });
});

```



--------------------------------------------------------------------------------------------------------
#### every

Check all the element in the array match the condtion returns true it returns final value is true

```js

const  hasExpenseItem = listItems.every((listItem) => {
  return listItem.price <= 100  // output is false: checking every elements in the array 100 or less then 100 
  return listItem.price <= 1000  // output is true:  all items is less than 1000.
 });
});

```

--------------------------------------------------------------------------------------------------------
#### reduce

Method executes a reducer function (that you provide) on each element of the array, resulting in a single output value.

Ex:1 

```js

const totalVal = listItems.reduce((accumulator, item)=> {
return item.price + accumulator;
}, 0) // initial value

```

output:
   
```js

  2590

```

Ex:2

```js

const users = [
    {
        firstName: 'Bob',
        lastName: 'Doe',
        age: 37,
    }, {
        firstName: 'Rita',
        lastName: 'Smith',
        age: 21,
    }, {
        firstName: 'Rick',
        lastName: 'Fish',
        age: 28,
    }, {
        firstName: 'Betty',
        lastName: 'Bird',
        age: 44,
    }, {
        firstName: 'Joe',
        lastName: 'Grover',
        age: 22,
    }, {
        firstName: 'Jill',
        lastName: 'Pill',
        age: 19,
    }, {
        firstName: 'Sam',
        lastName: 'Smith',
        age: 22,
    }
];

const isInTwenties = user => user.age >= 20 && user.age < 30;

const makeFullName = user => `${user.firstName} ${user.lastName}`;

const isAtLeastTenChars = fullName => fullName.length >= 10;

const twentySomethingsLongFullNames = users.reduce(
  //  First argument is our reducer/callback function: 
  (accumulator, user) => {
      const fullName = makeFullName(user);
      if (isInTwenties(user) && isAtLeastTenChars(fullName)) {
          accumulator.push(fullName);
      }
      //  Always return the accumulator (for the next iteration)
      return accumulator
  },
  //  The 2nd argument (optional) is the initial value:
  []
);

```

output:
   
```js

[
  "Rita Smith",
  "Joe Grover"
]

```
Refer: https://medium.com/@dave_lunny/reduce-your-fears-about-array-reduce-629b334ab945

--------------------------------------------------------------------------------------------------------
