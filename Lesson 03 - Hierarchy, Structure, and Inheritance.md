# Hierarchy, Structure, and Inheritance

# Hierarchy and Inheritance

In programming, **hierarchy** refers to how elements such as classes, modules, or objects are organized in levels, where higher levels can influence or pass traits to lower ones. **Inheritance** is the mechanism that allows child elements to inherit properties and behaviors from parent elements.

### Parent and Child Relationships

In object-oriented programming (OOP), classes are often arranged in parent–child relationships:

* A **parent class** (also called a base or superclass) defines general traits or methods.
* A **child class** (also called a subclass) inherits these traits but can modify or add new ones.


**Inheritance Example**

``` sql
CLASS Animal
    PROPERTY name
    PROPERTY age

    METHOD describe
        DISPLAY name + " is " + age + " years old."
    END METHOD

    METHOD move
        DISPLAY name + " moves around."
    END METHOD
END CLASS


CLASS Dog INHERITS FROM Animal
    METHOD fetch
        DISPLAY name + " fetches the ball."
    END METHOD
END CLASS


CREATE d AS NEW Dog
SET d.name ← "Rex"
SET d.age ← 3

CALL d.describe      // Inherited from Animal
CALL d.move          // Inherited from Animal
CALL d.fetch         // Defined in Dog
```

* `Dog` automatically inherits **properties** (`name`, `age`) and **methods** (`describe`, `move`) from `Animal`.
* You don’t need to rewrite those behaviors in `Dog`; you can just **add new abilities** (like `fetch`).
* This demonstrates how inheritance **simplifies code** by promoting reuse and reducing duplication.


**Real-World Analogy**

Inheritance is similar to family traits:

* A parent might pass down eye color or height to their child.
* The child might still have unique features that make them different.

In software, this means a subclass gets all the functionality of its parent class but can specialize or expand on it.

---

# Structure Diagrams

A **structure diagram** visually shows the relationships and hierarchy between components of a program. It’s a key tool in **modular and structured programming**.

### Purpose

Structure diagrams help programmers:

* Plan how different modules interact.
* Understand program hierarchy.
* Identify how control and data flow between components.

### Example


Here’s your example reworked to illustrate **inheritance in a video game context** — specifically how **scenes and scripts in Godot** often share functionality by inheriting from parent modules or base classes.

---

### Example – Inheritance in a Video Game (Godot)

Imagine a simple **2D platformer game** where multiple game objects share common behaviors:

```
Game Object System
│
└── BaseEntity (Parent Class)
    ├── Properties: position, velocity, sprite, health
    ├── Methods: move(), take_damage(), play_animation(), die(), attack()
    │
    ├── Player (inherits from BaseEntity)
    │   ├── Additional Properties: level, score
    │   └── Additional Methods: jump(), use_item()
    │
    └── Enemy (inherits from BaseEntity)
        ├── Additional Properties: patrol_range, damage, xp
        └── Additional Methods: chase_player()
```





Inheritance allows every object (Player, Enemy, Item) to:

* **Reuse shared properties and methods** from `BaseEntity`.
* **Add or override** behaviors as needed.
* **Simplify maintenance** — if you update movement logic in `BaseEntity`, it automatically applies to all derived objects.



Each level shows how parts of the system depend on or are contained within others.

---

# Warnier/Orr Diagrams

A **Warnier/Orr Diagram** is another way to represent hierarchy, focusing on data and control flow. It emphasizes **structure** and **modularity** using indentation and nesting.

### Features

* Shows **sequence**, **selection**, and **repetition** clearly.
* Represents the **logical structure** of a program.

### Example

A simplified Warnier/Orr diagram for processing student grades:

```
Process Grades
 ├── Input Student Data
 ├── For each Student
 │     ├── Calculate Average
 │     └── Assign Grade
 └── Output Grade Report
```

These diagrams were key tools before modern UML and remain useful for understanding structured programming logic.

---

# Hierarchy in Godot

Godot Engine organizes everything into a **scene tree**, a hierarchical structure of **nodes**.

* Each **scene** is a collection of nodes.
* Each **node** can have **child nodes**, creating a tree-like structure.

Example hierarchy in a Godot 2D game:

```
Player (KinematicBody2D)
├── Sprite
├── CollisionShape2D
└── Camera2D
```

### Parent–Child Relationships in Godot

* **Parent nodes** manage or influence their **children**.
* **Child nodes** inherit transformations and properties (like position, rotation, visibility) from their parent.
* Removing a parent node removes all its children.

This structure lets developers design modular, reusable game objects.

---

# Scene Structure

In Godot, a **scene** is a reusable building block that can represent a character, object, or entire level. Each scene can be saved, edited, and reused in other scenes.

For example:

* A “Player” scene might contain all nodes that define the player character.
* A “Level” scene might include multiple enemy and object scenes as instances.

This makes it easy to build large projects using smaller, reusable pieces.

---

# Nodes and Child Nodes

Nodes in Godot gain functionality by adding **child nodes**. Each node serves a specific purpose:

* A `Sprite` node adds an image.
* A `CollisionShape2D` adds physics interaction.
* A `Script` attached to a node adds custom behavior.

Example:

```
Enemy (Node2D)
├── Sprite
├── CollisionShape2D
└── AnimationPlayer
```

Here:

* The parent `Enemy` node defines position and movement.
* The `Sprite` displays the image.
* The `CollisionShape2D` defines physical boundaries.
* The `AnimationPlayer` controls animations.

This modular structure aligns with hierarchical programming principles: each node builds upon its parent, inheriting traits and expanding functionality.
