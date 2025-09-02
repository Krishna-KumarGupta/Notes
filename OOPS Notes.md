## 📋 Table of Contents
1. [Classes, Objects & Constructors](#classes-objects--constructors)  
2. [Polymorphism](#polymorphism)  
3. [Inheritance](#inheritance)  
4. [Packages](#packages)  
5. [Access Modifiers](#access-modifiers)  
6. [Encapsulation](#encapsulation)  
7. [Abstraction](#abstraction)  
8. [Constructor Chaining & `super` Keyword](#constructor-chaining--super-keyword)  
9. [Interfaces](#interfaces)  
10. [static & final Keywords](#static--final-keywords)

---

## Classes, Objects & Constructors

> **How to create an object of a class?**  
```java
ClassName obj = new ClassName();
```

> **What does `new` do?**  
Allocates memory on the heap and stores object data.

> **What is `ClassName()` here?**  
A special function called a **constructor**.

---

### 🔧 Types of Constructors

1. **Default (Non-Parameterized) Constructor**  
   ```java
   ClassName() {
       // no parameters
   }
   ```
   - No arguments  
   - Assigns defaults

2. **Parameterized Constructor**  
   ```java
   ClassName(String name, char section) {
       this.name = name;
       this.section = section;
   }
   ```
   - Takes arguments  
   - Assigns specific values

---

#### ⚡ Constructor Properties
- Same name as class  
- No return type (not even `void`)  
- Auto-called on object creation  
- Not inherited (but `super()` can invoke parent)  
- Cannot be `final`, `static`, `abstract`, or `synchronized`  
- Runs only once per object

---

### 🔁 Copy Constructor Example
```java
class Student {
    String name;
    int age;

    Student(String name, int age) {
        this.name = name;
        this.age = age;
    }

    // Copy constructor
    Student(Student other) {
        this.name = other.name;
        this.age = other.age;
    }

    void display() {
        System.out.println(name + " - " + age);
    }
}

public class Main {
    public static void main(String[] args) {
        Student s1 = new Student("Krishna", 20);
        Student s2 = new Student(s1);  // copy constructor

        s1.display();  // Krishna - 20
        s2.display();  // Krishna - 20
    }
}
```

---

### 🔹 `this` Keyword
Use `this.` to refer to the current object when field names clash.

---

### ⚙️ Naming Conventions
- **Classes:** PascalCase (e.g., `Student`)  
- **Methods/Variables:** camelCase (e.g., `display()`, `marks`)

---

## Polymorphism

> **Polymorphism** = many forms — same operation, different behaviors.

### 🧠 Types
1. **Compile Time (Static)** → Method Overloading  
2. **Runtime (Dynamic)** → Method Overriding

---

### ⏱️ Compile-Time Polymorphism (Method Overloading)
> Same name, but:  
✅ different parameter types  
✅ different number of parameters  
❌ changing return type only is **not allowed**

```java
class Student {
    void setDetails(String name) { System.out.println("Name: " + name); }
    void setDetails(String name, int age) { System.out.println("Name: " + name + ", Age: " + age); }
    void setDetails(int age) { System.out.println("Age: " + age); }
}
```

### ⏳ Runtime Polymorphism (Method Overriding)
> Subclass provides its own implementation.

```java
class Animal {
    void sound() { System.out.println("Animal makes sound"); }
}

class Dog extends Animal {
    @Override
    void sound() { System.out.println("Dog barks"); }
}
```

---

## Inheritance

> Inheriting properties and behavior from a parent class.

```java
class Shape {
    String color;
}
class Triangle extends Shape {
    // inherits color
}
```  

### 🖇️ Types of Inheritance in Java
1. **Single** – one parent  
2. **Multilevel** – chain (grandparent → parent → child)  
3. **Hierarchical** – one parent, many children  
4. **Hybrid** *(via interfaces)* – mix of types  
5. **Multiple** *(via interfaces)* – implement many

---

#### Example: Multilevel
```java
class Animal { void sound() { System.out.println("Animal sound"); } }
class Dog extends Animal { void bark() { System.out.println("Dog barks"); } }
class Puppy extends Dog { void weep() { System.out.println("Puppy weeps"); } }
```

---

## Packages

> **Package** = folder of related classes/interfaces.

**Why use packages?**  
- Avoid name conflicts  
- Modular code  
- Access protection  
- Group similar features

```java
// bank/Account.java
package bank;
public class Account { /*...*/ }

// Usage
import bank.Account;
```

---

## Access Modifiers

| Modifier    | Visibility                          |
|-------------|-------------------------------------|
| `public`    | anywhere                            |
| `protected` | same package & subclasses           |
| *default*   | same package only                   |
| `private`   | within the same class only          |

```java
public class MyClass {
    private int secret;   // only here
    protected int family; // package & subclasses
    int pack;            // package only
    public int open;     // everywhere
}
```

---

## Encapsulation

> Wrapping data (fields) & methods into one class; hide internals.

**How?**  
- Make fields `private`  
- Provide `public` getters/setters

```java
class Student {
    private String name;
    public void setName(String n) { name = n; }
    public String getName() { return name; }
}
```

---

## Abstraction

> Show **what** an object does, hide **how** it does it.

### Ways to Achieve
- `abstract class` (may have concrete + abstract methods)  
- `interface` (all abstract by default; can have defaults since Java 8)

```java
abstract class Animal {
    abstract void sound();
    void sleep() { System.out.println("Sleeping..."); }
}
interface Vehicle {
    void start();
}
```
---

### 🔽 Subclass Constructor Calls Superclass First

```java
class Animal {
    Animal(String name) { System.out.println("Animal: " + name); }
}
class Dog extends Animal {
    Dog() {
        super("Dog");  // calls Animal(String)
        System.out.println("Dog constructor");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog();
    }
}
```

**Output:**
```java
Animal: Dog
Dog constructor
```

---

### 🔼 `super` in Methods/Fields  
Use `super.` to access parent’s members.

```java
class A {
    int x = 10;
    void show() { 
        System.out.println("A"); 
    }
}
class B extends A {
    int x = 20;
    void show() {
        System.out.println(super.x);   // 10
        super.show();                  // calls A.show()
    }
}

public class Main {
    public static void main(String[] args) {
        B obj = new B();
        obj.show();
    }
}
```

**Output:**
```java
10
A
```

---

## Interfaces

> Define methods without implementations.

- Fields are `public static final`  
- Methods are `public abstract` by default  
- A class must implement **all** methods

```java
interface A { void methodA(); }
interface B { void methodB(); }

class C implements A, B {
    public void methodA() { /*...*/ }
    public void methodB() { /*...*/ }
}
```

---

## static & final Keywords

### `static`
> Belongs to class, not instance.

```java
class Student {
    String name;
    static String school;  // shared by all
    public static void changeSchool() { school = "New"; }
}
```

| Feature        | static                       | non-static                |
|----------------|------------------------------|---------------------------|
| Belongs to     | Class                        | Instance                  |
| Accessed via   | ClassName.member()           | instance.member()         |
| Memory         | one per class                | one per object            |

---

### `final`
> Prevents modification.

- `final` variable = constant  
- `final` method = cannot be overridden  
- `final` class = cannot be inherited

```java
final class A {}            // cannot extend
final int x = 10;           // cannot reassign
class B {
    final void show() { }
}
```

