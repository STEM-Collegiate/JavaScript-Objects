# JavaScript Objects

More Generally Referred to As **Records**

---

## Records

* A **record** is a complex data type that groups related data using **key–value pairs**.
* Each key acts as an **identifier or field name**, while the value represents the associated data.
* This data structure enhances **readability, maintainability, and logical organization** of related values.
* Records are conceptually similar to **dictionaries, associative arrays, or objects**, depending on the language.

Example structure:


>**car**
>|key|value|
>|---|---|
>|color|“red”|
>|make|“Honda”|
>|model|“Accord”|
>|year|2017|

---

## JavaScript Objects

* A **JavaScript object** is a collection of **property–value pairs** that represent structured data.
* Each property is a **string or symbol**, and each value may be any valid data type, including another object.
* Objects in JavaScript are **dynamic**, allowing properties to be added, modified, or deleted at runtime.

```javascript
// Example of a simple JavaScript object
const student = {
  name: "Alice",
  age: 21,
  major: "Computer Science"
};
```

---

## Creating JavaScript Objects

* A JavaScript object can be created using **object literal notation** with curly braces `{}`.
* Properties are defined as **key–value pairs**, separated by commas.
* Keys must be **unique**, and values can be of any type including arrays and other objects.

```javascript
// Creating an object using literal notation
const car = {
  brand: "Toyota",
  model: "Camry",
  year: 2023
};
```

---

## Accessing Values of a JavaScript Object

* Properties of an object can be accessed using **dot notation** or **bracket notation**.
* Dot notation is the most readable form, but bracket notation allows access using **variable keys** or **keys with special characters**.
* Accessing an undefined property returns the value **undefined**.

```javascript
const hero = {
  strength: 12,
  dexterity: 15,
  constitution: 12,
  wisdom: 18,
  intelligence: 8,
  charisma: 10
};

console.log(hero.strength);
console.log(hero["wisdom"]);

let bestStat = "wisdom";
console.log(hero[bestStat]);
```

---

## Changing Values of a JavaScript Object

* Object property values can be changed by **reassigning them** using the same access method.
* JavaScript allows **dynamic updates** to object properties at runtime.
* If a property exists, its value is replaced; if not, a new property may be added.

```javascript
// car object
const car = {
  brand: "Toyota",
  model: "Camry",
  year: 2023
};

// modify an existing property
car.year = 2017;

// creating a new property dynamically
car.color = "red";
```

---

## Object Methods (Functions Inside Objects)

* Functions can be stored as **properties** of objects and are then called **methods**.
* Methods allow an object to **perform actions** related to its stored data.
* They can access the object’s own properties using the **this** keyword.

```javascript
const calculator = {
  // property syntax
  add: function(a, b) {
    return a + b;
  }, // notice the comma on this line

  // shorthand syntax
  subtract(a, b) {
    return a - b;
  }
};

// Output: 5
console.log(calculator.add(2, 3));

// Output: 4
console.log(calculator.subtract(5, 1));
```


```javascript
const hero = {
  HP: 50,
  status: "alive",

  applyDamage(dmg) {
    this.HP -= dmg;
    if (this.HP <= 0) {
      this.status = "dead";
    }
    return this.status;
  }
};

console.log(hero.applyDamage(25));
console.log(hero.applyDamage(51));
```

---

## Common Uses for JavaScript Objects

* Objects are widely used to represent **structured data** in web applications.
* They store and organize related information, such as **user profiles, configurations, or settings**.

```javascript
const settings = {
  theme: "dark",
  notifications: true,
  language: "en"
};
```

---

## JavaScript Objects Best Practices

* Use **const** to declare objects that should not be reassigned, ensuring safer code management.
* Property names should **not start with a number** and must follow valid JavaScript identifier rules when using dot notation.
* Always use **consistent naming conventions**, such as *camelCase*, for readability and maintainability.
* Avoid using **reserved keywords** as property names to prevent unexpected behavior.
* When accessing properties with **spaces or special characters**, use **bracket notation** instead of dot notation.

```javascript
const goodExample = {
  teacherName: "Mr. Forsyth",
  course: "Computer Science 25",
  purpose: "Teaching",
  "favourite hobby": "Board Games"
};

let badExample = {
  2ndPeriodTeacher: "Mr. Forsyth",
  COURSE: "Computer Science 25",
  function: "Teaching",
  favourite hobby: "Board Games"
};
```

