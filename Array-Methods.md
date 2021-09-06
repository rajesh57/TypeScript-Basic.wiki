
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

```js

 const filterItems = listItems.filter((listItems) => {
 return listItems.price <= 100;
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