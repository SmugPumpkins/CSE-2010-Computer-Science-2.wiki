# Data Structures of Modular Programming

---

## Rationale Behind Using Data Structures

Programs often need to manage large amounts of data efficiently. Using **individual variables** for every piece of data quickly becomes unmanageable, error-prone, and inefficient.
**Data structures** provide organized ways to store and manipulate collections of data.

### Reasons for Using Data Structures

* **Organization:** Data can be grouped logically (e.g., a list of enemies or a record of player stats).
* **Efficiency:** Access, sorting, and searching are faster when the correct structure is used.
* **Reusability:** Data structures can be reused across programs and functions.
* **Scalability:** They handle growing amounts of data without code repetition.
* **Modularity:** Programs become easier to maintain and debug.

---

## Arrays and Lists

### Definition

An **array** is a fixed-size collection of elements, all of the same data type, stored in contiguous memory locations.
A **list** is a dynamic collection that can grow or shrink in size and may contain elements of different data types, depending on the language.

### Key Concepts

* **Indexing:** Each element has a position (starting from 0).
* **Homogeneity:** Arrays hold a single data type; lists may be mixed.
* **Iteration:** Loops are used to access each element.

### Purpose

Arrays and lists are used to store multiple related items without creating separate variables for each.

### Differences Between Arrays and Lists

| Feature     | Array            | List                |
| ----------- | ---------------- | ------------------- |
| Size        | Fixed            | Dynamic             |
| Data Type   | Same             | Can differ          |
| Memory Use  | Continuous block | Linked or scattered |
| Flexibility | Limited          | High                |

### Uses in Game Engine Development

* **Arrays:** Storing player positions, levels, or texture coordinates for fast lookup.
* **Lists:** Managing dynamic sets of objects like bullets, enemies, or particles that appear and disappear during gameplay.

### Specific Uses in Godot

* **Array:** Godot’s `Array` is a built-in type for storing homogeneous data like positions or textures.

  ```gdscript
  var scores = [100, 200, 150]
  print(scores[1])  # Outputs 200
  ```
* **List (via Array):** Godot uses dynamic arrays, allowing resizing:

  ```gdscript
  scores.append(250)
  scores.remove_at(0)
  ```

---

## Vectors

### Definition

A **vector** is a data structure representing direction and magnitude in space, commonly used in 2D or 3D coordinates.

### Key Concepts

* **Components:** Typically `x`, `y`, and sometimes `z`.
* **Operations:** Addition, subtraction, scaling, dot product, and cross product.
* **Purpose:** Represents position, velocity, or acceleration.

### Uses in Game Engine Development

* Movement, rotation, and collision detection.
* Calculating distances, directions, and physics behaviors.

### Specific Uses in Godot

* **Vector2:** For 2D games (e.g., positions, velocity).
* **Vector3:** For 3D games.

  ```gdscript
  var velocity = Vector2(5, 0)
  position += velocity * delta
  ```

---

## Matrices

### Definition

A **matrix** is a two-dimensional array of numbers arranged in rows and columns.

### Key Concepts

* **Dimensions:** Represented as rows × columns (e.g., 3×3).
* **Operations:** Multiplication, inversion, transposition.
* **Purpose:** Used for transformations such as rotation, translation, and scaling in graphics.

### Uses in Game Engine Development

* Used in 2D and 3D graphics to handle transformations and camera projections.
* Matrices allow combining multiple transformations into one.

### Specific Uses in Godot

Godot uses transformation matrices internally through objects like `Transform2D` and `Transform3D`.

```gdscript
var transform = Transform2D()
transform.origin = Vector2(100, 200)
sprite.set_transform(transform)
```

---

## Enumerated Data (Enums)

### Definition

An **enumeration** (enum) is a data type consisting of a set of named constants representing fixed values.

### Key Concepts

* **Readability:** Replaces magic numbers with meaningful names.
* **Restriction:** Limits variables to specific predefined values.
* **Purpose:** Improves code clarity and reduces errors.

### Uses in Game Engine Development

* Representing states such as `IDLE`, `RUNNING`, `JUMPING`.
* Handling player modes, difficulty levels, or AI states.

### Specific Uses in Godot

Godot supports enums within scripts:

```gdscript
enum GameState { START, PLAYING, GAME_OVER }
var state = GameState.START
```

---

## Records

### Definition

A **record** is a data structure that groups related but possibly different types of data into a single unit.

### Key Concepts

* **Fields:** Each field holds a piece of related data (e.g., name, health, score).
* **Heterogeneous Data:** Can contain multiple types.
* **Purpose:** Represents real-world entities.

### Uses in Game Engine Development

* Storing information about characters, items, or events.
* Simplifying code that manages structured data like player stats or save files.

### Specific Uses in Godot

Records can be represented as **dictionaries** or **classes**.

```gdscript
var player = {
    "name": "Ava",
    "health": 100,
    "score": 5000
}
print(player["name"])  # Outputs Ava
```

Or using classes:

```gdscript
class_name Player
var name
var health
var score
```

---

