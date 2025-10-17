# Algorithms Associated of Modular Programming

## Traversing

**Definition:**
Traversing is the process of visiting each element in a data structure (such as an array, list, or tree) exactly once to perform a specific operation like displaying, modifying, or analyzing data.

**Concepts and Purpose:**

* Traversal algorithms ensure that every data element is accessed in a systematic order.
* The purpose is to process or inspect all elements for computation or analysis.
* Traversing is fundamental to understanding and manipulating data structures.

**Pseudocode Example:**

```sql
FOR each element in array
    DISPLAY element
END FOR
```

---

## Searching

**Definition:**
Searching is the process of finding the position or existence of a specific value (called the key) within a data structure.

**Concepts and Purpose:**

* Searching algorithms aim to quickly locate desired data.
* Common types include **linear search** and **binary search**.
* Searching is essential for data retrieval in databases, applications, and games.

**Pseudocode Example:**

```sql
FOR each element in list
    IF element = target THEN
        RETURN position
    END IF
END FOR
RETURN not found
```

---

## Sorting

**Definition:**
Sorting arranges elements of a data structure into a specific order, typically ascending or descending.

**Concepts and Purpose:**

* Sorting improves data efficiency for searching and analysis.
* Common algorithms include **Bubble Sort**, **Selection Sort**, and **Insertion Sort**.
* Sorted data structures are essential for ranking systems and efficient lookups.

**Pseudocode Example (Bubble Sort):**

```sql
FOR i = 0 TO length - 1
    FOR j = 0 TO length - i - 1
        IF array[j] > array[j+1] THEN
            SWAP array[j], array[j+1]
        END IF
    END FOR
END FOR
```

---

## Merging

**Definition:**
Merging combines two or more sorted lists into one sorted list.

**Concepts and Purpose:**

* Merging preserves the order of data while combining datasets.
* Used in file handling, databases, and **Merge Sort** algorithms.
* Ensures efficient organization of large data sets.

**Pseudocode Example:**

```sql
WHILE both lists not empty
    IF list1[0] < list2[0] THEN
        ADD list1[0] to merged_list
        REMOVE list1[0]
    ELSE
        ADD list2[0] to merged_list
        REMOVE list2[0]
    END IF
END WHILE
ADD remaining elements
```

---

# Preparing Modular Algorithms

## Subprograms

**Definition:**
Subprograms are reusable blocks of code that perform specific tasks. They can be called from the main program or other subprograms.

**Concepts and General Use:**

* Promote modularity and reusability.
* Reduce redundancy by allowing repeated tasks to be defined once.
* Improve readability and maintenance.

**Use in Game Engines and Development:**

* Subprograms are used for tasks like movement control, physics updates, and UI management.
* Enable separation between game logic and rendering functions.

**Specific Use in Godot:**

* Defined using the `func` keyword in GDScript.
* Example:

```gdscript
func move_player(speed):
    position.x += speed
```

---

## Procedures and Functions

**Definition:**

* **Procedure:** A subprogram that performs actions but does not return a value.
* **Function:** A subprogram that performs computations and returns a value.

**Concepts and Differentiation:**

* Functions return results; procedures do not.
* Both support modularization and encapsulation.

**General Use in Development:**

* Used to structure game logic, reduce code repetition, and improve debugging.

**Use in Game Engines:**

* Functions handle repeated calculations such as score updates or physics checks.
* Procedures control actions like spawning enemies or updating scenes.

**Specific Use in Godot:**

```gdscript
# Function example
func calculate_score(points):
    return points * 10

# Procedure example
func play_sound():
    $AudioStreamPlayer.play()
```

---

## Stub Programming

**Definition:**
Stub programming uses placeholder subprograms to represent incomplete sections of code during development.

**Concepts:**

* Stubs simulate unfinished modules so the rest of the program can be tested.
* Help isolate bugs and support incremental development.

**General Use in Game Development:**

* Useful during testing phases when certain features (e.g., multiplayer or AI) are not yet implemented.
* Allows game systems to compile and run partially.

**Specific Use in Godot:**

```gdscript
func get_player_score():
    # Stub: to be completed later
    return 0
```

---

## Prototyping

**Definition:**
Prototyping is creating an early version of a system or algorithm to test ideas before full implementation.

**Concepts:**

* Encourages experimentation and iterative design.
* Identifies design issues early in development.

**General Use in Game Engines:**

* Used to rapidly test mechanics, physics, and level design.
* Provides a working model for feedback and iteration.

**Specific Use in Godot:**

* Developers can use simple placeholder scenes and scripts to test gameplay features.
* Example:

```gdscript
func test_jump():
    velocity.y = -400  # Temporary prototype jump mechanic
```

---

## Libraries

**Definition:**
Libraries are collections of pre-written code modules that provide specific functionality.

**Concepts:**

* Enable developers to reuse tested and optimized code.
* Promote modular design and faster development.

**General Use in Game Engines:**

* Game developers use libraries for rendering, physics, AI, and UI.
* Reduces time and complexity in creating standard features.

**Specific Use in Godot:**

* Godot uses built-in and community libraries (plugins) for AI, animation, or networking.
* Example of importing a library:

```gdscript
extends Node
const MathUtils = preload("res://scripts/math_utils.gd")
```

---
