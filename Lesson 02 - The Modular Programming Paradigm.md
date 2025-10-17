# The Modular Programming Paradigm

## Modular Programming vs Structured Programming

### Structured Programming

Structured programming is a programming paradigm that emphasizes the clear, logical structure of code through the use of **control structures** such as sequence, selection, and iteration.
It aims to make programs easier to read, test, and maintain by avoiding the use of unstructured jumps like `GOTO`.

**Key Characteristics**

* Uses the three control structures:

  * **Sequence**: execute statements in order
  * **Selection**: make decisions (`if`, `else`)
  * **Iteration**: repeat actions (`for`, `while`)
* Encourages **top-down design** and clear logic flow.
* Employs **functions or procedures** primarily for organizing control flow.
* Focuses on writing correct, reliable algorithms before considering modular reuse.

**Example**

``` sql
BEGIN
    SET total TO 0
    SET count TO 0

    LOOP FOREVER
        DISPLAY "Enter a number (or 'x' to stop): "
        GET num

        IF num = 'x' THEN
            EXIT LOOP
        ENDIF

        total ← total + CONVERT num TO float
        count ← count + 1
    ENDLOOP

    average ← total / count
    DISPLAY "Average: ", average
END

```

---

### Modular Programming

Modular programming builds upon structured programming by dividing a program into **independent modules** that can be developed, tested, and reused separately.
Each module handles a specific part of the program’s functionality and interacts with others through well-defined interfaces.

**Key Characteristics**

* Emphasizes **decomposition** of large problems into smaller, manageable parts.
* Promotes **code reusability** through **subprograms**, **functions**, and **libraries**.
* Modules communicate via **parameters**, not shared global data.
* Encourages **encapsulation** to protect data and avoid side effects.

**Example**

``` sql
MODULE math_utils
    FUNCTION calculate_average(numbers)
        RETURN (SUM of numbers) / (COUNT of numbers)
    END FUNCTION
END MODULE


MAIN PROGRAM
    IMPORT calculate_average FROM math_utils

    CREATE empty LIST called data

    LOOP FOREVER
        DISPLAY "Enter a number (or 'x' to stop): "
        GET num

        IF num = 'x' THEN
            EXIT LOOP
        ENDIF

        APPEND CONVERT num TO float TO data
    ENDLOOP

    average ← calculate_average(data)
    DISPLAY "Average: ", average
END PROGRAM

```

**Similarities**

* Both focus on writing clear, logical, and maintainable code.
* Both use structured control flow (sequence, selection, iteration).
* Both discourage unstructured jumps and promote top-down design.

**Differences**

| Feature   | Structured Programming      | Modular Programming               |
| --------- | --------------------------- | --------------------------------- |
| Focus     | Logical program flow        | Reusable and maintainable modules |
| Scale     | Small to medium programs    | Large, complex systems            |
| Structure | Control flow blocks         | Functionally distinct modules     |
| Data      | Shared variables are common | Localized, encapsulated data      |
| Reuse     | Limited                     | High reusability                  |

---

## Nature, Evolution, and Key Approaches of the Modular Programming Paradigm

Modular programming evolved from structured programming as software systems grew in size and complexity.
While structured programming improved clarity, modular programming addressed scalability, team collaboration, and reuse.

**Evolutionary Stages**

1. **Structured Programming Era (1960s–70s):** Focus on control flow and algorithm design.
2. **Procedural Programming Era (1970s–80s):** Introduction of subprograms and procedures for reusability.
3. **Modular Programming Era (1980s–90s):** Emphasis on independent, interchangeable program units.
4. **Object-Oriented Programming Era (1990s–present):** Built upon modular principles with encapsulation and inheritance.

**Key Approaches**

* **Top-Down Design:** Start with the overall problem, break into subproblems (modules).
* **Stepwise Refinement:** Gradually expand each module until fully defined.
* **Encapsulation:** Hide internal details; expose only necessary interfaces.
* **Loose Coupling / High Cohesion:** Modules should interact minimally (loose coupling) and perform focused tasks (high cohesion).

---

### Iterative and Incremental Analysis and Design

An **iterative** approach revisits each stage of development repeatedly, while an **incremental** approach adds functionality in stages.

**Example Process**

1. Define basic functionality.
2. Analyze, design, and test the first module.
3. Add features step by step, testing at each stage.

This ensures continuous improvement and early detection of design flaws.

---

Here’s that same **System Development Life Cycle (SDLC) Analysis Step using Modular Approaches**, but re-imagined for the **original *Super Mario Bros.* (NES, 1985)**:

---

### Analysis Step of the System Development Life Cycle Using Modular Approaches

**Example Context:** Super Mario Bros.

---

#### 1. Problem Parsing and Decomposition

Break down the overall game into smaller, manageable parts.
Example:
The overall problem → “Create a side-scrolling platform game where Mario must rescue Princess Peach.”

Decompose into major systems:

* Player control
* Level design and scrolling
* Enemy behavior and collisions
* Power-ups and score tracking
* Game progression (lives, checkpoints, win/lose conditions)
* Audio and visual rendering

---

#### 2. Identification of Subtasks

Each decomposed part becomes a subtask handled by a specific module.
Example Modules:

* `player_input()` – Reads and interprets controller inputs (move, jump, run).
* `update_mario_state()` – Updates Mario’s position, velocity, and animation.
* `scroll_level()` – Moves the level background as Mario advances.
* `handle_collisions()` – Detects and resolves interactions with blocks, enemies, and power-ups.
* `enemy_ai()` – Updates Goomba and Koopa movement and reactions.
* `apply_powerup()` – Grants abilities when mushrooms or flowers are collected.
* `update_score_and_lives()` – Tracks player progress.
* `render_frame()` – Draws the current game state to the screen.

---

#### 3. Data Structuring

Identify the data required and organize it into structured formats.
Example:

```sql
mario = {
  "x": 120,
  "y": 160,
  "velocity_x": 1.2,
  "velocity_y": 0.0,
  "state": "small",
  "lives": 3,
  "score": 1200
}

enemy = {
  "type": "Goomba",
  "x": 400,
  "y": 160,
  "direction": -1,
  "alive": True
}

level = {
  "tiles": [...],
  "scroll_offset": 0,
  "goal_x": 5000
}
```

These data structures define how entities are represented and stored in memory.

---

#### 4. Operation Identification

Define the core functions (operations) that manipulate or use the data.
Example:

```sql
FUNCTION move_mario(x, y, velocity_x, velocity_y)
    x ← x + velocity_x
    y ← y + velocity_y
    RETURN (x, y)
END FUNCTION

FUNCTION check_collision(entity_a, entity_b)
    IF entity_a overlaps entity_b THEN
        RETURN TRUE
    ELSE
        RETURN FALSE
    ENDIF
END FUNCTION

FUNCTION collect_powerup(mario, powerup)
    IF powerup.type = "mushroom" THEN
        mario.state ← "super"
    ELSE IF powerup.type = "fireflower" THEN
        mario.state ← "fire"
    ENDIF
END FUNCTION
```

---


### Design Step of the System Development Life Cycle Using Modular Approaches

**Example Context:** *Designing the first Super Mario Bros. game system.*

---

#### 1. Top-Down Design

Start with the overall goal — *“Run a side-scrolling platform game where Mario moves, jumps, defeats enemies, and completes levels.”*

Break it into major subsystems:

```
Main Game Loop
 ├── Input Module (reads player controller input)
 ├── Game Logic Module (updates player, enemies, and physics)
 ├── Rendering Module (draws the game world)
 ├── Audio Module (handles sound effects and music)
 └── UI Module (shows score, lives, and game over screen)
```

Each of these can be further divided:

* Game Logic → Player Module, Enemy Module, Level Module, Collision Module, Power-Up Module
* Rendering → Background Renderer, Sprite Renderer, HUD Renderer

---

#### 2. Stepwise Refinement

Each module is refined into smaller, concrete tasks until it’s ready for coding.
Example refinement for the **Player Module**:

```
Player Module
 ├── Read Input
 ├── Update Position
 ├── Apply Gravity
 ├── Check Collisions
 ├── Change State (small/super/fire)
 └── Draw Sprite
```

These refinements turn high-level descriptions into actionable logic for programmers.

---

#### 3. Scope Considerations (Avoiding Global Data)

Each module has its own variables. Data sharing occurs through parameters or structured objects.

##### Bad Example — Using Global Variables When Local Scope Should Be Used

```sql
GLOBAL mario_y ← 0
GLOBAL jump_force ← -5

FUNCTION player_jump()
    USE GLOBAL mario_y
    USE GLOBAL jump_force
    mario_y ← mario_y + jump_force
END FUNCTION

FUNCTION update_physics()
    USE GLOBAL mario_y
    mario_y ← mario_y + 1   // gravity
END FUNCTION

// Main Game Loop
CALL player_jump()
CALL update_physics()
DISPLAY mario_y
```

**Why this is bad:**

* Both `player_jump()` and `update_physics()` are manipulating the same **global variable** `mario_y`.
* If another part of the program also changes `mario_y`, it becomes difficult to track where the problem came from.
* The functions can’t easily be reused in other contexts (like controlling Luigi or another player) because they depend on global data.

---

##### Good Example — Using Local Scope and Parameters

```sql
FUNCTION player_jump(mario_y, jump_force)
    mario_y ← mario_y + jump_force
    RETURN mario_y
END FUNCTION

FUNCTION update_physics(mario_y)
    mario_y ← mario_y + 1   // gravity
    RETURN mario_y
END FUNCTION

// Main Game Loop
mario_y ← 0
jump_force ← -5

mario_y ← player_jump(mario_y, jump_force)
mario_y ← update_physics(mario_y)
DISPLAY mario_y
```

**Why this is good:**

* Each function uses **local variables** passed as parameters rather than relying on global data.
* It’s easier to debug and test — each function can be called independently with known inputs and outputs.

---


#### 4. Modular Implementation

Each system (player, enemies, physics, audio) is developed and tested independently before integration.

Example:

* The **Enemy Module** can be coded and tested in isolation — e.g., a small program that just makes a Goomba walk back and forth.
* Once verified, it’s combined into the main loop with other modules.

---

#### 5. Coupling

Use **low coupling** — modules interact through clear, limited interfaces.

**Bad Example (high coupling):**
If the **Player Controller** module directly calls sound effects inside the **Audio Module**, like this:

```sql
FUNCTION player_jump()
    CALL play_sound("jump")
    SET mario_velocity_y ← -5
END FUNCTION

```

Then, if the Audio Module changes or fails, the Player Controller might break. It’s also harder to reuse or test the Player Module without sound dependencies.

**Better Example (low coupling):**
The **Audio Module** doesn’t need to know about Mario or enemies directly. It only receives event triggers like `"jump"`, `"stomp"`, or `"powerup"`.
Here’s your example rewritten as clear, correct **pseudocode** showing both the **player module** (which sends a signal) and the **audio module** (which listens and reacts):



**Player Module**

```sql
FUNCTION player_jump()
    SEND SIGNAL "jump"
    SET mario_velocity_y ← -5
END FUNCTION
```


**Audio Module**

```sql
FUNCTION on_signal_received(signal)
    IF signal = "jump" THEN
        CALL play_sound("jump")
    ENDIF
END FUNCTION
```

* The **Player Module** emits a `"jump"` signal instead of directly calling the sound system — maintaining **low coupling**.
* The **Audio Module** listens for signals and plays sounds accordingly — maintaining **high cohesion**.
* The **Main Game Loop** handles communication between modules, keeping each one independent and modular.


The main loop then tells the audio system what to play.
This keeps each system independent and easy to modify without breaking others.

---

#### 6. Cohesion

Aim for **high cohesion** — every module does one clear thing.

Examples:

* The **Physics Module** only handles gravity, acceleration, and collisions.
* The **Enemy Module** only updates and animates enemies.
* The **Rendering Module** only draws sprites and backgrounds.
* The Physics Module is **not** deciding what Mario's score is.
* The Enemy Module is **not** drawing sprites on screen.
* The Rendering Module is **not** calculating collision boxes or updating scores.

If a module starts doing too many things (e.g., both drawing and logic), it should be split.

---

#### 7. Reusable Modules and Submodules

Design parts so they can be reused in future games or levels.

Examples:

* A `collision_detection()` function could be reused for any game object that requires a collision.
* The `render_sprite()` or `play_sound()` functions could be applied to most game objects.

Reusable modules make future projects faster and more consistent.

---

#### 8. Data Dictionaries

Maintain a consistent record of all key variables and data structures.

| Name          | Type     | Description                                    |
| ------------- | -------- | ---------------------------------------------- |
| `mario.x`     | integer  | Mario’s horizontal position on screen          |
| `mario.state` | string   | `"small"`, `"super"`, or `"fire"`              |
| `enemy_list`  | array    | Stores all active enemies in the current level |
| `tile_map`    | 2D array | Represents level layout for collision checks   |
| `score`       | integer  | Player’s total points                          |
| `lives`       | integer  | Number of remaining lives                      |

This helps programmers understand and reference variables consistently.

---

#### 9. Bottom-Up Coding

While design is **top-down**, coding often proceeds **bottom-up** — starting with the smallest, testable components.

Example sequence:

1. Code and test the `render_sprite()` function.
2. Add `move_mario()` and `apply_gravity()`.
3. Integrate into a small **Player Module**.
4. Add **Enemy Module** using `render_sprite()` and `apply_gravity()` and test interactions.
5. Integrate modules into the full **Game Loop**.

By building from the bottom up, each part is reliable before the larger system depends on it.

---
