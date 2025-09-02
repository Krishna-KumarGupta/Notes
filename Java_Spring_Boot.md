# 🚀 Java OOPs Notes (Programming Pathshala DSA)

## 🧑‍💻 OOPS - Part 1

### 📍 Objects & Classes
```
public static void main(String[] args){
    Person p = new Person(10, "Ben");
}
```

- **Person** → A **class** (blueprint).  
- **p** → A reference variable (like a pointer).  
- **Object** → Actually created in **Heap memory (runtime)**.  

---

### 🏗️ Constructors
- Create & initialize new objects in memory.  
- An **instance** = snapshot of a class.  
- **Constructor types**:
  - Multiple constructors → *Overloading*.  
  - Can also be **private** → useful in Singleton pattern.  

---

### 🔒 `final` Keyword with Objects
```
final Person p = new Person(10, "Ben");
p.setAge(20);   // ✅ Allowed
p = new Person(20, "John"); // ❌ Not Allowed
```

- `final` applies to the **reference**, not the object’s fields.  
- Fields remain changeable *unless* they’re also declared `final`.  

👉 **Reason**  
- ✅ **Allowed** → Same object, only updating its fields.  
- ❌ **Not Allowed** → The reference variable `p` cannot point to a new object.

---

### ⚡ Static vs Non-Static
- `static` → Belongs to a **class** (shared across objects).  
- Non-static → Belongs to each **object instance**.  
- `static` initialized at **class loading time**.  
- `static` methods can be called without any object.  

```
class Test {
    static int count = 0;
    int number;

    static void show(){
        System.out.println(count);  // ✅ Works
        System.out.println(number); // ❌ Error
    }
}
```

👉 **Reason**  
- ✅ Works → `count` is class-level, independent of objects.  
- ❌ Fails → `number` belongs to an object, but no object may exist yet!  

---

### 🐶 Polymorphism
```
Dog d = new Dog();
Animal a = new Dog();   // ✅ Parent ref → Child object
```

- Parent reference can store child object → **generic code**.  
- Reverse assignment is **not safe**.

```
Cat c1 = c;   // ✅ Same type
Cat c1 = a;   // ❌ Compile error
```

👉 **Reason**  
- ✅ Works → Safe assignment (types match).  
- ❌ Fails → `a` could point to Dog, Cat, or anything → unsafe.  

---

### 🎭 Type Casting
```
Animal a = new Dog();
Dog d1 = (Dog) a;    // ✅ Safe at runtime

Animal b = new Cat();
Dog d2 = (Dog) b;    // ❌ Runtime error
```

👉 **Reason**  
- ✅ Works → Reference `a` actually points to `Dog`.  
- ❌ Fails → If object is `Cat`, Java cannot treat it as `Dog`.  

💡 Use `instanceof`:
```
if(a instanceof Dog){
   Dog d = (Dog) a;   // ✅ Safe
}
```

---

### 🔎 `instanceof` Operator
- Checks whether a reference is an instance of a class before casting.  
- Saves you from **ClassCastException** 🚨.  

---

### 👨‍💼 Inheritance Method Access
```
Member m = new Admin();
m.memberMethod();      // ✅ Allowed
m.adminOnlyMethod();   // ❌ Not Allowed
```

👉 **Reason**  
- ✅ Allowed → Compiler checks `Member` type (has `memberMethod`).  
- ❌ Fails → `Admin`’s special method isn’t declared in `Member`.  

---

---

## 🧑‍🏫 OOPS - Part 2

### 🏛️ Object Class
- All classes inherit from Java’s **`Object`** class by default.  

---

### 🔁 Inheritance
- Inheritance = *a form of polymorphism*.  
- But parent references can **only access methods defined in the parent class**.  

---

### 🧩 `super` Keyword
- Calls parent **methods** or **constructors**.  
- Helps in **constructor chaining**.  

```
public void init(){
    super.init();  // Calls parent class init()
}
```

---

### 🌀 Constructor Chaining
- A constructor calls another (same/parent class).  
- Code reusability in initialization.  

---

### 🧭 Abstraction
- **Abstract class** → Cannot be instantiated.  
- Abstraction = *Hiding details, exposing essentials*.  

---

### 🧱 Composition
- **Composition** = One class contains objects of another.  
- Best practice:  
  💡 **Prefer Composition over Inheritance** (flexibility, less coupling).  

---


## ⚖️ Allowed vs Not Allowed — Cheatsheet

### 📖 Quick Table

## ⚖️ Allowed vs Not Allowed — Quick Table

| Concept                | ✅ Allowed (Example)                         | ❌ Not Allowed (Example)                | Reason                                                                 |
|------------------------|---------------------------------------------|-----------------------------------------|------------------------------------------------------------------------|
| `final` reference      | Modify fields: `p.setAge(20);`              | Reassign: `p = new Person(...);`        | `final` locks the reference target, not the object’s internal fields.  |
| Polymorphism           | `Animal a = new Dog();`                      | `Cat c = a;`                            | Parent reference can hold any child; child ref cannot assume parent.   |
| Safe downcast          | `Dog d = (Dog) a; // a is Dog`               | `Dog d = (Dog) a; // a is Cat`          | Runtime type must match; otherwise throws ClassCastException.          |
| Static access          | `static` → access `static` fields/methods    | `static` → access instance fields       | Static context has no instance; instance members need an object.       |
| Inheritance methods    | `Member m = new Admin(); m.memberMethod();`  | `m.adminOnlyMethod();`                  | Visible methods are defined by the reference type at compile time.     |


---

## 🎯 Final Recap
- 🧑 **Object** → Exists in heap memory  
- 🏗️ **Constructor** → Initializes objects  
- 🔒 **`final`** → Reference is locked, fields mutable unless also `final`  
- ⚡ **Static** → Belongs to class, shared across instances  
- 🐶 **Polymorphism** → Parent reference → Child object ✅  
- 🎭 **Casting** → Checked at runtime, use `instanceof`  
- 🏛️ **Object** → Root of all classes  
- 🧩 **super** → Access parent methods/constructors  
- 🧭 **Abstraction** → Hide internal details  
- 🧱 **Composition** > Inheritance  
