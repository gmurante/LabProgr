# Makefiles for Managing Large C Projects

---

## 🎯 Learning Objectives

By the end of this session, you will be able to:

1. ✓ Understand what Make is and why it's essential for large projects
2. ✓ Write simple Makefiles to compile C programs
3. ✓ Use variables and pattern rules for maintainable Makefiles
4. ✓ Implement automatic dependency tracking
5. ✓ Create clean and organized build systems
6. ✓ Apply best practices for scientific computing projects

---

## 🤔 Motivation: The Compilation Problem

### Think About This Scenario

Imagine you're working on your N-body simulation project with these files:

```
nbody/
├── main.c
├── gravity.c
├── integrator.c
├── output.c
├── input.c
├── gravity.h
├── integrator.h
├── output.h
└── input.h
```

**Question:** How do you currently compile this project?

<details>
<summary>💭 Common approach (problematic!)</summary>

```bash
gcc -c main.c
gcc -c gravity.c
gcc -c integrator.c
gcc -c output.c
gcc -c input.c
gcc -o nbody main.o gravity.o integrator.o output.o input.o -lm
```

**Problems with this approach:**
- Type this every time? 😰
- What if you only changed `gravity.c`? Recompile everything? ⏰
- Easy to forget files or flags
- Hard to share with teammates
- Doesn't scale to 50+ files
</details>

**Or maybe you do this?**

```bash
gcc -o nbody main.c gravity.c integrator.c output.c input.c -lm
```

**Question:** What's the problem with compiling everything together every time?

<details>
<summary>💡 Think about it</summary>

- **Time:** Large projects take minutes to compile
- **Efficiency:** If you only changed one function, why recompile everything?
- **Dependencies:** What if `gravity.h` changes? Which files need recompilation?

For a 10-file project, this might be tolerable. For a 1000-file project? Unworkable!
</details>

---

## 📚 What is Make?

**Make** is a build automation tool that:
- Tracks dependencies between files
- Only recompiles what's necessary
- Automates repetitive compilation tasks
- Documents the build process
- Works across different systems

**Key concept:** Make uses **timestamps** to determine what needs rebuilding.

**Analogy:** Think of Make like a smart chef:
- Recipe (Makefile) tells how to prepare each dish
- Chef checks what ingredients (files) changed
- Only re-prepares dishes affected by changed ingredients
- Serves the final meal (executable)

---

## 🎓 Step 1: Your First Simple Makefile

Let's start with the simplest possible program:

### The C Program

Create `hello.c`:
```c
#include <stdio.h>

int main() {
    printf("Hello, Make!\n");
    return 0;
}
```

### Manual Compilation (The Old Way)

```bash
gcc -o hello hello.c
```

### Your First Makefile

Create a file named `Makefile` (exactly that name, capital M):

```makefile
hello: hello.c
	gcc -o hello hello.c
```

**Important:** The indentation MUST be a TAB character, not spaces!

**Run it:**
```bash
make
```

**Output:**
```
gcc -o hello hello.c
```

Now run `./hello` to see your program work!

---

### Understanding the Syntax

```makefile
target: dependencies
	command
```

**Breaking it down:**
- **target**: What we want to build (`hello` - the executable)
- **dependencies**: What files `hello` depends on (`hello.c`)
- **command**: How to build the target (starts with TAB!)

**Question:** What happens if you run `make` again without changing anything?

Try it! You'll see:
```
make: 'hello' is up to date.
```

**Why?** Make checked timestamps:
- `hello` was created after `hello.c` was last modified
- No need to rebuild!

---

### Practice Checkpoint 🎯

**Experiment 1:** Touch the source file
```bash
touch hello.c
make
```

What happens? Why?

**Experiment 2:** Delete the executable
```bash
rm hello
make
```

What happens? Why?

**Experiment 3:** Run make multiple times
```bash
make
make
make
```

Notice the difference in output?

---

## 🎓 Step 2: Multiple Files

Now let's work with a more realistic project structure.

### The Multi-File Program

**main.c:**
```c
#include <stdio.h>
#include "math_ops.h"

int main() {
    printf("5 + 3 = %d\n", add(5, 3));
    printf("5 * 3 = %d\n", multiply(5, 3));
    return 0;
}
```

**math_ops.h:**
```c
#ifndef MATH_OPS_H
#define MATH_OPS_H

int add(int a, int b);
int multiply(int a, int b);

#endif
```

**math_ops.c:**
```c
#include "math_ops.h"

int add(int a, int b) {
    return a + b;
}

int multiply(int a, int b) {
    return a * b;
}
```

### Makefile Version 1: Explicit Everything

```makefile
calculator: main.o math_ops.o
	gcc -o calculator main.o math_ops.o

main.o: main.c math_ops.h
	gcc -c main.c

math_ops.o: math_ops.c math_ops.h
	gcc -c math_ops.c
```

**Try it:**
```bash
make
```

**Output:**
```
gcc -c main.c
gcc -c math_ops.c
gcc -o calculator main.o math_ops.o
```

**Notice:** Make built things in the correct order automatically!

---

### Understanding Dependencies

```
calculator depends on main.o and math_ops.o
    ↓
main.o depends on main.c and math_ops.h
    ↓
math_ops.o depends on math_ops.c and math_ops.h
```

**Question:** What happens if you modify only `math_ops.c` and run `make` again?

<details>
<summary>💡 Predict before trying!</summary>

```bash
touch math_ops.c
make
```

Output:
```
gcc -c math_ops.c
gcc -o calculator main.o math_ops.o
```

Only `math_ops.o` was recompiled! Then the final linking happened. But `main.o` wasn't touched because `main.c` and `math_ops.h` didn't change.
</details>

**Question:** What if you modify `math_ops.h`?

<details>
<summary>💡 Think about dependencies</summary>

Both `main.c` and `math_ops.c` include `math_ops.h`, so:
```bash
touch math_ops.h
make
```

Output:
```
gcc -c main.c
gcc -c math_ops.c
gcc -o calculator main.o math_ops.o
```

Everything that depends on the header gets rebuilt!
</details>

---

### Adding the Clean Rule

It's conventional to add a `clean` rule to remove generated files:

```makefile
calculator: main.o math_ops.o
	gcc -o calculator main.o math_ops.o

main.o: main.c math_ops.h
	gcc -c main.c

math_ops.o: math_ops.c math_ops.h
	gcc -c math_ops.c

clean:
	rm -f calculator main.o math_ops.o
```

**Try it:**
```bash
make clean
```

**Question:** Why doesn't `clean` have any dependencies?

<details>
<summary>💡 Think about it</summary>

`clean` isn't a file we're building - it's an action! It's called a **phony target** because it doesn't create a file named "clean". We'll make this explicit later.
</details>

---

### Practice Checkpoint 🎯

**Challenge 1:** Add a `subtract` function
1. Add declaration to `math_ops.h`
2. Add implementation to `math_ops.c`
3. Use it in `main.c`
4. Run `make` - what gets recompiled?

**Challenge 2:** Experiment with timestamps
1. Run `make clean` then `make`
2. Touch only `main.c` - what rebuilds?
3. Touch only `math_ops.h` - what rebuilds?
4. Touch only `calculator` - what happens?

---

## 🎓 Step 3: Variables and Reusability

Our Makefile has repetition. Let's fix that with variables!

### Makefile Version 2: Using Variables

```makefile
# Compiler
CC = gcc

# Compiler flags
CFLAGS = -Wall -Wextra -O2

# Linker flags
LDFLAGS = -lm

# Target executable
TARGET = calculator

# Object files
OBJS = main.o math_ops.o

# Build rules
$(TARGET): $(OBJS)
	$(CC) -o $(TARGET) $(OBJS) $(LDFLAGS)

main.o: main.c math_ops.h
	$(CC) $(CFLAGS) -c main.c

math_ops.o: math_ops.c math_ops.h
	$(CC) $(CFLAGS) -c math_ops.c

clean:
	rm -f $(TARGET) $(OBJS)
```

**Variable syntax:**
- **Define:** `NAME = value`
- **Use:** `$(NAME)` or `${NAME}`

**Try it:**
```bash
make clean
make
```

**Benefits:**
- Change compiler once: `CC = clang`
- Change flags once: `CFLAGS = -Wall -Wextra -O3 -g`
- Easy to modify and maintain

---

### Understanding Compiler Flags

Let's discuss what those flags mean:

```makefile
CFLAGS = -Wall -Wextra -O2
```

- **`-Wall`**: Enable all common warnings
- **`-Wextra`**: Enable extra warnings
- **`-O2`**: Optimization level 2 (balance speed/compilation time)

**For debugging:**
```makefile
CFLAGS = -Wall -Wextra -g
```
- **`-g`**: Include debugging symbols

**For maximum performance:**
```makefile
CFLAGS = -Wall -Wextra -O3 -march=native
```
- **`-O3`**: Aggressive optimization
- **`-march=native`**: Optimize for your CPU

**Question:** Why separate `CFLAGS` (compilation) from `LDFLAGS` (linking)?

<details>
<summary>💡 Think about the build process</summary>

Compilation happens per-file (`.c` → `.o`), while linking combines everything (`.o` → executable). Some flags only apply to one stage:
- `-c`: Compilation only (no linking)
- `-l`: Libraries (linking only)
- `-Wall`: Warnings (compilation)
</details>

---

## 🎓 Step 4: Pattern Rules (Game Changer!)

Notice we're repeating the compilation pattern for every `.c` file? Let's automate!

### Makefile Version 3: Pattern Rules

```makefile
# Compiler and flags
CC = gcc
CFLAGS = -Wall -Wextra -O2
LDFLAGS = -lm

# Files
TARGET = calculator
OBJS = main.o math_ops.o

# Build executable
$(TARGET): $(OBJS)
	$(CC) -o $(TARGET) $(OBJS) $(LDFLAGS)

# Pattern rule: how to build any .o file from a .c file
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@

# Dependencies
main.o: math_ops.h
math_ops.o: math_ops.h

clean:
	rm -f $(TARGET) $(OBJS)
```

**New syntax:**
- **`%.o: %.c`**: Pattern rule (% matches any string)
- **`$<`**: First dependency (the `.c` file)
- **`$@`**: Target name (the `.o` file)

**This means:** "To build **any** `.o` file, compile the corresponding `.c` file"

---

### Understanding Automatic Variables

```makefile
%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@
```

**Automatic variables:**
- **`$@`**: Target name (`main.o`)
- **`$<`**: First prerequisite (`main.c`)
- **`$^`**: All prerequisites
- **`$?`**: Prerequisites newer than target

**Example:** If building `main.o`:
- `$@` expands to `main.o`
- `$<` expands to `main.c`

So the command becomes:
```bash
gcc -Wall -Wextra -O2 -c main.c -o main.o
```

**Question:** Why list header dependencies separately now?

<details>
<summary>💡 Think about it</summary>

The pattern rule says `.o` depends on `.c`. But we also need to rebuild when headers change! So we add:
```makefile
main.o: math_ops.h
```

This adds an additional dependency without needing a new command.
</details>

---

### Practice Checkpoint 🎯

**Challenge:** Add a new file `stats.c` with functions for mean and standard deviation.

1. Create `stats.h` and `stats.c`
2. Update the `OBJS` variable in the Makefile
3. Add header dependencies if needed
4. That's it! The pattern rule handles compilation automatically

**Question:** How many lines did you need to change in the Makefile?

---

## 🎓 Step 5: Automatic Dependency Generation

Manually listing header dependencies is error-prone. Let's automate!

### The Problem

If you forget to list a header dependency:
```makefile
main.o: math_ops.h  # Listed
math_ops.o: math_ops.h  # Listed
# But what if main.c also includes <stdio.h>?
# What if you add a new include?
```

### Makefile Version 4: Automatic Dependencies

```makefile
# Compiler and flags
CC = gcc
CFLAGS = -Wall -Wextra -O2
LDFLAGS = -lm

# Files
TARGET = calculator
SRCS = main.c math_ops.c
OBJS = $(SRCS:.c=.o)
DEPS = $(SRCS:.c=.d)

# Build executable
$(TARGET): $(OBJS)
	$(CC) -o $(TARGET) $(OBJS) $(LDFLAGS)

# Pattern rule for object files (with dependency generation)
%.o: %.c
	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

# Include dependency files (ignore if they don't exist yet)
-include $(DEPS)

# Clean
clean:
	rm -f $(TARGET) $(OBJS) $(DEPS)

.PHONY: clean
```

**New features:**
- **`-MMD`**: Generate dependency file (`.d`) while compiling
- **`-MP`**: Add phony targets for headers (prevents errors if header deleted)
- **`-include $(DEPS)`**: Include generated dependency files
- **`.PHONY: clean`**: Declare clean as phony target

---

### Understanding Dependency Files

When you compile with `-MMD -MP`, GCC creates `.d` files:

**main.d:**
```makefile
main.o: main.c math_ops.h
math_ops.h:
```

These files are automatically included in the Makefile, so Make knows to rebuild when headers change!

**Try it:**
```bash
make clean
make
ls *.d  # See the dependency files
cat main.d  # Look inside
```

Now modify a header:
```bash
touch math_ops.h
make  # Automatically rebuilds affected files!
```

---

### Understanding Variable Substitution

```makefile
SRCS = main.c math_ops.c
OBJS = $(SRCS:.c=.o)
```

This means: Take `SRCS`, replace `.c` with `.o`
- Result: `OBJS = main.o math_ops.o`

Similarly:
```makefile
DEPS = $(SRCS:.c=.d)
```
- Result: `DEPS = main.d math_ops.d`

**Question:** What happens if you add a new source file?

<details>
<summary>💡 Think about it</summary>

Just add it to `SRCS`:
```makefile
SRCS = main.c math_ops.c stats.c
```

Everything else (OBJS, DEPS) updates automatically! This is the power of variables.
</details>

---

## 🎓 Step 6: Project Structure with Directories

Real projects organize code into directories:

```
project/
├── src/
│   ├── main.c
│   ├── gravity.c
│   └── integrator.c
├── include/
│   ├── gravity.h
│   └── integrator.h
├── obj/        (created by make)
└── bin/        (created by make)
```

### Makefile Version 5: Directory Structure

```makefile
# Compiler and flags
CC = gcc
CFLAGS = -Wall -Wextra -O2 -Iinclude
LDFLAGS = -lm

# Directories
SRC_DIR = src
INC_DIR = include
OBJ_DIR = obj
BIN_DIR = bin

# Files
TARGET = $(BIN_DIR)/nbody
SRCS = $(wildcard $(SRC_DIR)/*.c)
OBJS = $(SRCS:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o)
DEPS = $(OBJS:.o=.d)

# Create directories if they don't exist
$(shell mkdir -p $(OBJ_DIR) $(BIN_DIR))

# Build executable
$(TARGET): $(OBJS)
	$(CC) -o $(TARGET) $(OBJS) $(LDFLAGS)

# Pattern rule for object files
$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

# Include dependencies
-include $(DEPS)

# Clean
clean:
	rm -rf $(OBJ_DIR) $(BIN_DIR)

.PHONY: clean
```

**New features:**
- **`-Iinclude`**: Tell compiler where to find headers
- **`wildcard`**: Automatically find all `.c` files
- **`$(shell ...)`**: Run shell command (create directories)
- **Directory-aware pattern rules**

---

### Understanding Wildcards

```makefile
SRCS = $(wildcard $(SRC_DIR)/*.c)
```

This automatically finds all `.c` files in `src/`:
- `src/main.c`
- `src/gravity.c`
- `src/integrator.c`

**Benefit:** Add new source files? Just put them in `src/` - Makefile handles it!

**Path transformation:**
```makefile
OBJS = $(SRCS:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o)
```

Transforms:
- `src/main.c` → `obj/main.o`
- `src/gravity.c` → `obj/gravity.o`

---

### Practice Checkpoint 🎯

**Challenge:** Reorganize your calculator project:
1. Create `src/`, `include/`, `obj/`, `bin/` directories
2. Move source files to `src/`
3. Move headers to `include/`
4. Update Makefile to use directory structure
5. Test with `make clean` and `make`

**Question:** What's the advantage of separating object files from source files?

---

## 🎓 Step 7: Multiple Targets and Configurations

### Debug vs Release Builds

```makefile
# Compiler
CC = gcc

# Directories
SRC_DIR = src
INC_DIR = include
OBJ_DIR = obj
BIN_DIR = bin

# Base flags
CFLAGS_COMMON = -Wall -Wextra -Iinclude
LDFLAGS = -lm

# Debug flags
CFLAGS_DEBUG = $(CFLAGS_COMMON) -g -O0 -DDEBUG
# Release flags
CFLAGS_RELEASE = $(CFLAGS_COMMON) -O3 -DNDEBUG

# Default to release
CFLAGS = $(CFLAGS_RELEASE)

# Files
TARGET = $(BIN_DIR)/nbody
SRCS = $(wildcard $(SRC_DIR)/*.c)
OBJS = $(SRCS:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o)
DEPS = $(OBJS:.o=.d)

# Default target
all: $(TARGET)

# Debug build
debug: CFLAGS = $(CFLAGS_DEBUG)
debug: clean $(TARGET)

# Release build (default)
release: CFLAGS = $(CFLAGS_RELEASE)
release: $(TARGET)

# Create directories
$(shell mkdir -p $(OBJ_DIR) $(BIN_DIR))

# Build executable
$(TARGET): $(OBJS)
	$(CC) -o $(TARGET) $(OBJS) $(LDFLAGS)

# Pattern rule
$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

# Include dependencies
-include $(DEPS)

# Clean
clean:
	rm -rf $(OBJ_DIR) $(BIN_DIR)

# Phony targets
.PHONY: all debug release clean
```

**Usage:**
```bash
make            # Build release version
make debug      # Build debug version
make release    # Explicitly build release
make clean      # Remove all generated files
```

---

### Understanding Build Configurations

**Debug build (`-g -O0 -DDEBUG`):**
- `-g`: Include debugging symbols (for gdb)
- `-O0`: No optimization (easier to debug)
- `-DDEBUG`: Define DEBUG macro (can use `#ifdef DEBUG` in code)

**Release build (`-O3 -DNDEBUG`):**
- `-O3`: Maximum optimization
- `-DNDEBUG`: Define NDEBUG (disables assert statements)

**Question:** When would you use each configuration?

<details>
<summary>💡 Think about development workflow</summary>

**Use debug during development:**
- Easier to trace bugs with gdb
- Assert statements active
- Clearer stack traces

**Use release for production/benchmarks:**
- Faster execution
- Smaller binary
- Asserts disabled (no runtime checks)
</details>

---

## 🎓 Step 8: Advanced Features

### Adding Installation Target

```makefile
# Installation directory
PREFIX = /usr/local
BINDIR = $(PREFIX)/bin

# ... (previous makefile content) ...

# Install
install: $(TARGET)
	mkdir -p $(BINDIR)
	cp $(TARGET) $(BINDIR)/
	chmod 755 $(BINDIR)/$(notdir $(TARGET))

# Uninstall
uninstall:
	rm -f $(BINDIR)/$(notdir $(TARGET))

.PHONY: all debug release clean install uninstall
```

**Usage:**
```bash
make install          # Install to /usr/local/bin
make PREFIX=$HOME install  # Install to ~/bin
make uninstall        # Remove installed program
```

---

### Adding Run and Test Targets

```makefile
# Test data
TEST_INPUT = data/test_input.dat

# ... (previous makefile content) ...

# Run the program
run: $(TARGET)
	$(TARGET) $(TEST_INPUT)

# Run with specific arguments
run-debug: debug
	gdb --args $(TARGET) $(TEST_INPUT)

# Run tests
test: $(TARGET)
	./tests/run_tests.sh $(TARGET)

.PHONY: all debug release clean install uninstall run run-debug test
```

**Usage:**
```bash
make run          # Compile and run
make run-debug    # Compile debug version and run in gdb
make test         # Run test suite
```

---

### Verbose vs Quiet Output

```makefile
# Verbosity control
V ?= 0

ifeq ($(V),0)
    Q = @
    ECHO = @echo
else
    Q =
    ECHO = @true
endif

# ... (rest of makefile) ...

# Pattern rule with quiet output
$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(ECHO) "  CC      $@"
	$(Q)$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

# Linking with quiet output
$(TARGET): $(OBJS)
	$(ECHO) "  LD      $@"
	$(Q)$(CC) -o $(TARGET) $(OBJS) $(LDFLAGS)
```

**Usage:**
```bash
make        # Quiet output
make V=1    # Verbose output (see full commands)
```

**Output (quiet):**
```
  CC      obj/main.o
  CC      obj/gravity.o
  LD      bin/nbody
```

**Output (verbose):**
```
gcc -Wall -Wextra -O2 -Iinclude -MMD -MP -c src/main.c -o obj/main.o
gcc -Wall -Wextra -O2 -Iinclude -MMD -MP -c src/gravity.c -o obj/gravity.o
gcc -o bin/nbody obj/main.o obj/gravity.o -lm
```

---

## 🎓 Step 9: Complete Real-World Example

### N-Body Simulation Makefile

```makefile
# ============================================================================
# Makefile for N-Body Simulation Project
# ============================================================================

# Compiler settings
CC = gcc
CFLAGS_COMMON = -Wall -Wextra -std=c11 -Iinclude
CFLAGS_DEBUG = $(CFLAGS_COMMON) -g -O0 -DDEBUG -fsanitize=address
CFLAGS_RELEASE = $(CFLAGS_COMMON) -O3 -march=native -DNDEBUG
LDFLAGS = -lm
LDFLAGS_DEBUG = $(LDFLAGS) -fsanitize=address

# Directories
SRC_DIR = src
INC_DIR = include
OBJ_DIR = obj
BIN_DIR = bin
DATA_DIR = data
DOC_DIR = docs

# Files
TARGET = $(BIN_DIR)/nbody
SRCS = $(wildcard $(SRC_DIR)/*.c)
OBJS = $(SRCS:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o)
DEPS = $(OBJS:.o=.d)

# Default configuration
CFLAGS = $(CFLAGS_RELEASE)

# Installation
PREFIX = /usr/local
BINDIR = $(PREFIX)/bin

# Verbosity
V ?= 0
ifeq ($(V),0)
    Q = @
    ECHO = @echo
else
    Q =
    ECHO = @true
endif

# ============================================================================
# Targets
# ============================================================================

# Default target
all: $(TARGET)

# Debug build with address sanitizer
debug: CFLAGS = $(CFLAGS_DEBUG)
debug: LDFLAGS = $(LDFLAGS_DEBUG)
debug: clean $(TARGET)
	$(ECHO) "Debug build complete with address sanitizer enabled"

# Release build with optimizations
release: CFLAGS = $(CFLAGS_RELEASE)
release: $(TARGET)
	$(ECHO) "Release build complete"

# Create directories
$(shell mkdir -p $(OBJ_DIR) $(BIN_DIR))

# Link executable
$(TARGET): $(OBJS)
	$(ECHO) "  LD      $@"
	$(Q)$(CC) -o $(TARGET) $(OBJS) $(LDFLAGS)

# Compile source files
$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(ECHO) "  CC      $@"
	$(Q)$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

# Include dependencies
-include $(DEPS)

# ============================================================================
# Utility targets
# ============================================================================

# Run the simulation
run: $(TARGET)
	$(TARGET) $(DATA_DIR)/input.dat 1000 0.01

# Run in debugger
run-gdb: debug
	gdb --args $(TARGET) $(DATA_DIR)/input.dat 1000 0.01

# Run with valgrind (memory leak detection)
run-valgrind: $(TARGET)
	valgrind --leak-check=full --show-leak-kinds=all $(TARGET) $(DATA_DIR)/input.dat 100 0.01

# Profile with gprof
profile: CFLAGS = $(CFLAGS_RELEASE) -pg
profile: LDFLAGS = $(LDFLAGS) -pg
profile: clean $(TARGET)
	$(TARGET) $(DATA_DIR)/input.dat 1000 0.01
	gprof $(TARGET) gmon.out > profile.txt
	$(ECHO) "Profile saved to profile.txt"

# Generate documentation
docs:
	doxygen Doxyfile

# Check code style
style:
	clang-format -i $(SRCS) $(INC_DIR)/*.h
	$(ECHO) "Code formatted"

# Static analysis
analyze:
	clang-tidy $(SRCS) -- $(CFLAGS)

# Install
install: $(TARGET)
	$(ECHO) "Installing to $(BINDIR)"
	$(Q)mkdir -p $(BINDIR)
	$(Q)cp $(TARGET) $(BINDIR)/
	$(Q)chmod 755 $(BINDIR)/$(notdir $(TARGET))

# Uninstall
uninstall:
	$(ECHO) "Removing from $(BINDIR)"
	$(Q)rm -f $(BINDIR)/$(notdir $(TARGET))

# Clean build artifacts
clean:
	$(ECHO) "Cleaning build artifacts"
	$(Q)rm -rf $(OBJ_DIR) $(BIN_DIR)
	$(Q)rm -f gmon.out profile.txt

# Clean everything including docs
distclean: clean
	$(ECHO) "Cleaning everything"
	$(Q)rm -rf $(DOC_DIR)/html $(DOC_DIR)/latex

# Show help
help:
	@echo "Available targets:"
	@echo "  all          - Build release version (default)"
	@echo "  debug        - Build debug version with sanitizers"
	@echo "  release      - Build optimized release version"
	@echo "  run          - Build and run with default parameters"
	@echo "  run-gdb      - Build debug and run in gdb"
	@echo "  run-valgrind - Run with valgrind memory checker"
	@echo "  profile      - Build with profiling and generate profile.txt"
	@echo "  docs         - Generate documentation"
	@echo "  style        - Format code with clang-format"
	@echo "  analyze      - Run static analysis with clang-tidy"
	@echo "  install      - Install to $(BINDIR)"
	@echo "  uninstall    - Remove from $(BINDIR)"
	@echo "  clean        - Remove build artifacts"
	@echo "  distclean    - Remove everything including docs"
	@echo "  help         - Show this help message"
	@echo ""
	@echo "Options:"
	@echo "  V=1          - Verbose output (show full commands)"
	@echo "  PREFIX=path  - Change installation prefix (default: /usr/local)"

# Phony targets
.PHONY: all debug release run run-gdb run-valgrind profile docs style analyze
.PHONY: install uninstall clean distclean help
```

---

## 📊 Understanding This Complete Makefile

### Section Breakdown

**1. Configuration Section**
```makefile
CC = gcc
CFLAGS_COMMON = -Wall -Wextra -std=c11 -Iinclude
```
- Central place to configure compiler and flags
- Easy to switch to clang or add new flags

**2. Directory Structure**
```makefile
SRC_DIR = src
INC_DIR = include
OBJ_DIR = obj
BIN_DIR = bin
```
- Organized project layout
- Separates source, build artifacts, and output

**3. File Lists**
```makefile
SRCS = $(wildcard $(SRC_DIR)/*.c)
OBJS = $(SRCS:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o)
```
- Automatically discovers source files
- Transforms paths for build artifacts

**4. Build Configurations**
- Debug: with symbols, sanitizers, no optimization
- Release: optimized, no debug info
- Profile: with profiling instrumentation

**5. Utility Targets**
- Development: run, run-gdb, run-valgrind
- Quality: style, analyze
- Distribution: install, clean, docs

---

## 🎓 Step 10: OpenMP and Parallel Builds

### Adding OpenMP Support

For parallel computation in your simulation:

```makefile
# Compiler settings
CC = gcc
CFLAGS_COMMON = -Wall -Wextra -std=c11 -Iinclude -fopenmp
LDFLAGS = -lm -fopenmp

# Optional: specify number of threads for parallel make
MAKEFLAGS += -j$(shell nproc)

# ... rest of makefile ...
```

**Usage:**
```bash
make -j4        # Use 4 parallel jobs
make -j         # Use all available cores
```

**Question:** What gets parallelized?

<details>
<summary>💡 Think about the build process</summary>

**Make parallelization:**
- Multiple source files compile simultaneously
- Each `.c` → `.o` compilation is independent
- Significant speedup for large projects

**OpenMP in your code:**
- The `-fopenmp` flag enables OpenMP in your C code
- Your simulation loops can run in parallel at runtime
- Controlled by `#pragma omp parallel for` in your code
</details>

---

### Example with OpenMP

**gravity.c:**
```c
#include "gravity.h"
#include <omp.h>

void compute_forces(Particle *particles, int n) {
    #pragma omp parallel for
    for (int i = 0; i < n; i++) {
        // Compute forces on particle i
        // This loop runs in parallel!
    }
}
```

**Makefile automatically includes `-fopenmp` flag:**
```bash
make
# Compiles with OpenMP support
```

---

## 🎓 Step 11: Conditional Compilation

### Platform-Specific Settings

```makefile
# Detect operating system
UNAME_S := $(shell uname -s)

# Platform-specific flags
ifeq ($(UNAME_S),Linux)
    CFLAGS_COMMON += -D_GNU_SOURCE
    LDFLAGS += -lrt
endif

ifeq ($(UNAME_S),Darwin)  # macOS
    CFLAGS_COMMON += -D_DARWIN_C_SOURCE
    # macOS doesn't need -lrt
endif

# Detect compiler
ifeq ($(CC),gcc)
    CFLAGS_RELEASE += -flto  # Link-Time Optimization
endif

ifeq ($(CC),clang)
    CFLAGS_COMMON += -Weverything
endif
```

**Usage:**
```bash
make              # Uses default compiler (gcc)
make CC=clang     # Uses clang instead
```

---

### Conditional Features

```makefile
# Optional features (can be enabled at build time)
USE_MPI ?= 0
USE_CUDA ?= 0

ifeq ($(USE_MPI),1)
    CC = mpicc
    CFLAGS_COMMON += -DUSE_MPI
endif

ifeq ($(USE_CUDA),1)
    NVCC = nvcc
    CFLAGS_COMMON += -DUSE_CUDA
    LDFLAGS += -lcudart
    # Add CUDA source files
    CUDA_SRCS = $(wildcard $(SRC_DIR)/*.cu)
    CUDA_OBJS = $(CUDA_SRCS:$(SRC_DIR)/%.cu=$(OBJ_DIR)/%.o)
    OBJS += $(CUDA_OBJS)
endif
```

**Usage:**
```bash
make                    # Standard build
make USE_MPI=1         # Build with MPI support
make USE_CUDA=1        # Build with CUDA support
make USE_MPI=1 USE_CUDA=1  # Both!
```

---

## 🎓 Step 12: Library Creation

### Building Static Libraries

```makefile
# Library name
LIB_NAME = libnbody
STATIC_LIB = $(BIN_DIR)/$(LIB_NAME).a
SHARED_LIB = $(BIN_DIR)/$(LIB_NAME).so

# Separate library sources from main
LIB_SRCS = $(filter-out $(SRC_DIR)/main.c, $(SRCS))
LIB_OBJS = $(LIB_SRCS:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o)

# Build static library
$(STATIC_LIB): $(LIB_OBJS)
	$(ECHO) "  AR      $@"
	$(Q)ar rcs $@ $^

# Build shared library
$(SHARED_LIB): CFLAGS += -fPIC
$(SHARED_LIB): $(LIB_OBJS)
	$(ECHO) "  LD      $@"
	$(Q)$(CC) -shared -o $@ $^ $(LDFLAGS)

# Build executable using library
$(TARGET): $(OBJ_DIR)/main.o $(STATIC_LIB)
	$(ECHO) "  LD      $@"
	$(Q)$(CC) -o $(TARGET) $(OBJ_DIR)/main.o -L$(BIN_DIR) -lnbody $(LDFLAGS)

# New targets
lib-static: $(STATIC_LIB)
lib-shared: $(SHARED_LIB)
lib: lib-static lib-shared

.PHONY: lib lib-static lib-shared
```

**Usage:**
```bash
make lib-static    # Build libnbody.a
make lib-shared    # Build libnbody.so
make lib           # Build both
```

---

### Understanding Libraries

**Static library (`.a`):**
- Archived object files
- Linked directly into executable
- No runtime dependency
- Larger executable size

**Shared library (`.so`):**
- Loaded at runtime
- Multiple programs can share one copy
- Smaller executable
- Requires library to be installed

**Question:** When would you use each type?

<details>
<summary>💡 Think about distribution</summary>

**Static library:**
- Simpler distribution (single executable)
- No version conflicts
- Slightly faster (no runtime linking)
- Use for: standalone programs, HPC clusters

**Shared library:**
- Saves memory (shared between programs)
- Updates don't require recompiling programs
- Smaller disk usage
- Use for: system libraries, frameworks
</details>

---

## 🎓 Step 13: Testing Framework

### Integrated Testing

```makefile
# Test directories
TEST_DIR = tests
TEST_SRC_DIR = $(TEST_DIR)/src
TEST_BIN_DIR = $(TEST_DIR)/bin

# Test files
TEST_SRCS = $(wildcard $(TEST_SRC_DIR)/*.c)
TEST_BINS = $(TEST_SRCS:$(TEST_SRC_DIR)/%.c=$(TEST_BIN_DIR)/%)

# Create test directory
$(shell mkdir -p $(TEST_BIN_DIR))

# Build test executables (link against library)
$(TEST_BIN_DIR)/%: $(TEST_SRC_DIR)/%.c $(STATIC_LIB)
	$(ECHO) "  CC      $@"
	$(Q)$(CC) $(CFLAGS) -I$(INC_DIR) $< -L$(BIN_DIR) -lnbody $(LDFLAGS) -o $@

# Build all tests
tests: $(TEST_BINS)
	$(ECHO) "All tests compiled"

# Run all tests
test: tests
	$(ECHO) "Running tests..."
	$(Q)for test in $(TEST_BINS); do \
		echo "Running $test..."; \
		$test || exit 1; \
	done
	$(ECHO) "All tests passed!"

# Run tests with verbose output
test-verbose: tests
	$(Q)for test in $(TEST_BINS); do \
		echo "=== Running $test ==="; \
		$test -v || exit 1; \
		echo ""; \
	done

.PHONY: tests test test-verbose
```

**Example test file (`tests/src/test_gravity.c`):**
```c
#include <stdio.h>
#include <assert.h>
#include <math.h>
#include "gravity.h"

void test_gravitational_force() {
    // Test Newton's law
    double m1 = 1.0, m2 = 1.0, r = 1.0;
    double force = compute_force(m1, m2, r);
    assert(fabs(force - G) < 1e-10);
    printf("✓ Gravitational force test passed\n");
}

int main() {
    printf("Running gravity tests...\n");
    test_gravitational_force();
    printf("All gravity tests passed!\n");
    return 0;
}
```

**Usage:**
```bash
make test              # Run all tests
make test-verbose      # Run with detailed output
```

---

## 🎓 Step 14: Documentation Generation

### Doxygen Integration

```makefile
# Documentation
DOC_DIR = docs
DOXYGEN = doxygen

# Generate documentation
docs:
	$(ECHO) "Generating documentation..."
	$(Q)$(DOXYGEN) Doxyfile
	$(ECHO) "Documentation generated in $(DOC_DIR)/html/"

# Open documentation in browser
docs-view: docs
	$(Q)xdg-open $(DOC_DIR)/html/index.html 2>/dev/null || \
	     open $(DOC_DIR)/html/index.html 2>/dev/null || \
	     echo "Please open $(DOC_DIR)/html/index.html in your browser"

# Generate PDF documentation
docs-pdf: docs
	$(ECHO) "Generating PDF documentation..."
	$(Q)cd $(DOC_DIR)/latex && make
	$(Q)cp $(DOC_DIR)/latex/refman.pdf $(DOC_DIR)/manual.pdf
	$(ECHO) "PDF generated: $(DOC_DIR)/manual.pdf"

.PHONY: docs docs-view docs-pdf
```

**Doxyfile configuration:**
```bash
# Generate default Doxyfile
doxygen -g

# Then customize:
PROJECT_NAME           = "N-Body Simulation"
INPUT                  = src include
RECURSIVE              = YES
EXTRACT_ALL            = YES
GENERATE_HTML          = YES
GENERATE_LATEX         = YES
```

---

## 🎓 Step 15: Makefile Best Practices

### Summary of Best Practices

**1. Use Variables for Everything**
```makefile
✓ CC = gcc
✓ CFLAGS = -Wall -Wextra
✗ Hard-coded compiler flags in rules
```

**2. Separate Compilation and Linking**
```makefile
✓ Pattern rules for .o files
✓ Separate linking rule
✗ Compiling everything in one command
```

**3. Automatic Dependency Generation**
```makefile
✓ Use -MMD -MP flags
✓ Include .d files
✗ Manual header dependencies
```

**4. Use Pattern Rules**
```makefile
✓ %.o: %.c
✗ Explicit rule for every file
```

**5. Declare Phony Targets**
```makefile
✓ .PHONY: clean all test
✗ Leaving targets undeclared
```

**6. Provide Useful Targets**
```makefile
✓ clean, all, test, install
✓ debug, release
✓ help target
```

**7. Support Parallel Builds**
```makefile
✓ Independent compilation rules
✓ make -j support
```

**8. Make Configuration Easy**
```makefile
✓ Variables at top of file
✓ Support for CC=, CFLAGS=, etc.
✗ Hard-coded values
```

---

## 🎯 Practice Exercises

### Exercise 1: Simple Calculator (30 min)

**Goal:** Create a Makefile for a multi-file calculator program.

**Files provided:**
```
calculator/
├── main.c
├── add.c
├── subtract.c
├── multiply.c
├── divide.c
└── operations.h
```

**Tasks:**
1. Write a Makefile that compiles all files
2. Use pattern rules
3. Add a clean target
4. Test that only modified files recompile

**Expected commands:**
```bash
make          # Builds calculator
make clean    # Removes all generated files
```

---

### Exercise 2: Organized Project (45 min)

**Goal:** Reorganize calculator into proper directory structure with advanced Makefile.

**Target structure:**
```
calculator/
├── src/
│   ├── main.c
│   ├── add.c
│   ├── subtract.c
│   └── ...
├── include/
│   └── operations.h
├── obj/
├── bin/
└── Makefile
```

**Tasks:**
1. Create directory structure
2. Write Makefile with directory support
3. Add debug and release configurations
4. Implement automatic dependency generation
5. Add run target

**Expected commands:**
```bash
make            # Build release version
make debug      # Build debug version
make run        # Build and run
make clean      # Clean everything
```

---

### Exercise 3: N-Body Simulation (60 min)

**Goal:** Create professional Makefile for N-body simulation project.

**Tasks:**
1. Start with provided N-body simulation code
2. Organize into src/, include/, obj/, bin/
3. Write comprehensive Makefile with:
   - Debug and release builds
   - OpenMP support
   - Automatic dependencies
   - Multiple run targets (run, run-gdb, run-valgrind)
   - Documentation generation
   - Installation targets
4. Test all features

**Expected commands:**
```bash
make                # Build optimized version
make debug          # Build debug version
make run            # Run with default parameters
make run-gdb        # Run in debugger
make profile        # Profile the code
make docs           # Generate documentation
make install        # Install to system
make help           # Show all targets
```

---

## 📝 Common Makefile Patterns

### Pattern 1: Out-of-Source Build

```makefile
BUILD_DIR ?= build

$(BUILD_DIR)/%.o: src/%.c
	@mkdir -p $(dir $@)
	$(CC) $(CFLAGS) -c $< -o $@
```

**Benefit:** Keep source tree clean, support multiple build directories.

---

### Pattern 2: Color Output

```makefile
# Colors
RED    = \033[0;31m
GREEN  = \033[0;32m
YELLOW = \033[0;33m
BLUE   = \033[0;34m
NC     = \033[0m  # No Color

# Usage in targets
$(TARGET): $(OBJS)
	@echo "$(GREEN)Linking$(NC) $@"
	$(Q)$(CC) -o $@ $^ $(LDFLAGS)
```

---

### Pattern 3: Progress Indication

```makefile
# Count total object files
N_OBJS := $(words $(OBJS))

# Current object number (incremented in rule)
N := 0

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(eval N := $(shell echo $(($(N)+1))))
	@echo "[$(N)/$(N_OBJS)] Compiling $<"
	$(Q)$(CC) $(CFLAGS) -c $< -o $@
```

**Output:**
```
[1/5] Compiling src/main.c
[2/5] Compiling src/gravity.c
[3/5] Compiling src/integrator.c
...
```

---

### Pattern 4: Dependency on Makefile Itself

```makefile
# Rebuild everything if Makefile changes
$(OBJS): Makefile
```

**Why?** If you change compiler flags in Makefile, everything should rebuild.

---

### Pattern 5: Multiple Executables

```makefile
# Multiple programs
PROGRAMS = nbody visualizer analyzer

all: $(PROGRAMS)

nbody: obj/nbody_main.o $(LIB_OBJS)
	$(CC) -o $@ $^ $(LDFLAGS)

visualizer: obj/visualizer_main.o $(LIB_OBJS)
	$(CC) -o $@ $^ $(LDFLAGS) -lGL -lGLU

analyzer: obj/analyzer_main.o $(LIB_OBJS)
	$(CC) -o $@ $^ $(LDFLAGS)
```

---

## 🔧 Debugging Makefiles

### Common Issues and Solutions

**Issue 1: "Missing separator"**
```makefile
target: deps
    command    # ❌ Spaces instead of tab!
```

**Solution:** Use TAB character (not spaces) for indentation.

```bash
# Check if you have tabs or spaces
cat -A Makefile  # Shows tabs as ^I
```

---

**Issue 2: Variable not expanding**
```makefile
SRCS = main.c utils.c
OBJS = $(SRCS:.c=.o)    # ✓ Correct
OBJS = ${SRCS:.c=.o}    # ✓ Also correct
OBJS = $SRCS:.c=.o      # ❌ Wrong! Missing parentheses
```

---

**Issue 3: Recipe fails silently**
```makefile
clean:
	rm $(OBJS)    # Fails if OBJS is empty!
```

**Solution:**
```makefile
clean:
	rm -f $(OBJS)    # -f prevents error if files don't exist
```

---

**Issue 4: Target always rebuilds**

**Check:**
1. Is target name same as an actual file?
2. Are dependencies correct?
3. Check timestamps with `ls -l`

**Debug:**
```bash
make -d            # Debug mode (very verbose)
make -n            # Dry run (show what would be done)
make --trace       # Show why targets are rebuilt
```

---

### Make Debugging Commands

```bash
# Show what make would do without doing it
make -n

# Show all implicit rules
make -p

# Show why targets are being rebuilt
make -d

# Trace rule execution
make --trace

# Print variable value
make -n VARIABLE

# Or use this trick in Makefile:
print-%:
	@echo '$*=$($*)'

# Then use:
make print-OBJS
make print-CFLAGS
```

---

## 📚 Advanced Topics (Brief Overview)

### Recursive Make (Generally Discouraged)

```makefile
# Old way (has issues)
subdirs:
	cd subdir && $(MAKE)

# Better way: non-recursive make
include subdir/Makefile.inc
```

**Why non-recursive is better:**
- Sees all dependencies
- Better parallelization
- Simpler to understand

---

### CMake (Alternative to Make)

**When to consider CMake:**
- Very complex projects (hundreds of files)
- Cross-platform requirements (Windows, Mac, Linux)
- Need GUI configuration
- Want IDE integration (VS Code, CLion)

**For this course:** Make is sufficient and teaches fundamentals!

---

### Ninja (Fast Make Alternative)

**Comparison:**
- Make: Human-writable, widely available
- Ninja: Machine-generated, extremely fast
- Often: CMake → Ninja files → Build

**For this course:** Stick with Make for learning!

---

## 🎓 Integration with Git

### .gitignore for Make Projects

```gitignore
# Build artifacts
*.o
*.d
*.a
*.so

# Executables
/bin/
/build/

# Object files directory
/obj/

# Documentation
/docs/html/
/docs/latex/
/docs/*.pdf

# Profiling
gmon.out
profile.txt

# Editor files
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db
```

**Key principle:** Never commit generated files!

---

### Makefile in Repository

```makefile
# Document build requirements at top of Makefile
# Compiler: GCC 7.0+ or Clang 6.0+
# Required libraries: libm
# Optional: OpenMP for parallelization

# Provide default target that works out-of-the-box
all: $(TARGET)

# Provide help target
help:
	@echo "Quick start:"
	@echo "  make         - Build project"
	@echo "  make run     - Build and run"
	@echo "  make clean   - Clean build files"
	@echo ""
	@echo "For full help: make help-full"
```

---

## 📖 Real-World Example: Astronomy Project

### Complete SPH Simulation Makefile

```makefile
# ============================================================================
# Makefile for 1D SPH Simulation
# ============================================================================

# Project info
PROJECT = sph1d
VERSION = 1.0.0

# Compiler and flags
CC = gcc
CFLAGS = -Wall -Wextra -std=c11 -Iinclude
CFLAGS_DEBUG = $(CFLAGS) -g -O0 -DDEBUG -fsanitize=address,undefined
CFLAGS_RELEASE = $(CFLAGS) -O3 -march=native -DNDEBUG
CFLAGS_PROFILE = $(CFLAGS_RELEASE) -pg
LDFLAGS = -lm
LDFLAGS_DEBUG = $(LDFLAGS) -fsanitize=address,undefined
LDFLAGS_PROFILE = $(LDFLAGS) -pg

# Directories
SRC_DIR = src
INC_DIR = include
OBJ_DIR = obj
BIN_DIR = bin
DATA_DIR = data
PLOTS_DIR = plots
DOC_DIR = docs

# Files
TARGET = $(BIN_DIR)/$(PROJECT)
SRCS = $(wildcard $(SRC_DIR)/*.c)
OBJS = $(SRCS:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o)
DEPS = $(OBJS:.o=.d)

# Configuration
CONFIG = release
ifeq ($(CONFIG),debug)
    CFLAGS := $(CFLAGS_DEBUG)
    LDFLAGS := $(LDFLAGS_DEBUG)
else ifeq ($(CONFIG),profile)
    CFLAGS := $(CFLAGS_PROFILE)
    LDFLAGS := $(LDFLAGS_PROFILE)
else
    CFLAGS := $(CFLAGS_RELEASE)
endif

# Verbosity
V ?= 0
ifeq ($(V),0)
    Q = @
    ECHO = @echo
else
    Q =
    ECHO = @true
endif

# Create directories
$(shell mkdir -p $(OBJ_DIR) $(BIN_DIR) $(DATA_DIR) $(PLOTS_DIR))

# ============================================================================
# Build rules
# ============================================================================

all: $(TARGET)

debug:
	$(MAKE) CONFIG=debug

profile:
	$(MAKE) CONFIG=profile clean $(TARGET)

$(TARGET): $(OBJS)
	$(ECHO) "  LD      $@"
	$(Q)$(CC) -o $@ $^ $(LDFLAGS)

$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(ECHO) "  CC      $@"
	$(Q)$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

-include $(DEPS)

# ============================================================================
# Simulation targets
# ============================================================================

# Run standard test case
run: $(TARGET)
	$(TARGET) $(DATA_DIR)/test_case.cfg

# Run shock tube test
run-shock: $(TARGET)
	$(TARGET) $(DATA_DIR)/shock_tube.cfg
	python3 scripts/plot_results.py $(DATA_DIR)/shock_tube_output.dat

# Run with different resolutions
run-convergence: $(TARGET)
	./scripts/convergence_test.sh $(TARGET)

# Benchmark performance
benchmark: $(TARGET)
	@echo "Running benchmark..."
	@time $(TARGET) $(DATA_DIR)/benchmark.cfg > /dev/null
	@echo "Benchmark complete"

# ============================================================================
# Analysis and visualization
# ============================================================================

# Generate plots
plots: run
	python3 scripts/plot_results.py $(DATA_DIR)/*.dat
	$(ECHO) "Plots saved to $(PLOTS_DIR)/"

# Create animation
animate: run
	python3 scripts/animate.py $(DATA_DIR)/output_*.dat
	$(ECHO) "Animation saved to $(PLOTS_DIR)/animation.mp4"

# ============================================================================
# Development targets
# ============================================================================

# Run in debugger
gdb: debug
	gdb --args $(TARGET) $(DATA_DIR)/test_case.cfg

# Memory leak detection
valgrind: $(TARGET)
	valgrind --leak-check=full --show-leak-kinds=all \
		$(TARGET) $(DATA_DIR)/test_case.cfg

# Performance profiling
prof: profile
	$(TARGET) $(DATA_DIR)/benchmark.cfg
	gprof $(TARGET) gmon.out > profile_report.txt
	$(ECHO) "Profile saved to profile_report.txt"

# Code coverage
coverage: CFLAGS += --coverage
coverage: LDFLAGS += --coverage
coverage: clean $(TARGET)
	$(TARGET) $(DATA_DIR)/test_case.cfg
	gcov $(SRCS)
	$(ECHO) "Coverage data generated"

# ============================================================================
# Documentation
# ============================================================================

docs:
	doxygen Doxyfile
	$(ECHO) "Documentation in $(DOC_DIR)/html/index.html"

docs-pdf: docs
	cd $(DOC_DIR)/latex && make
	cp $(DOC_DIR)/latex/refman.pdf $(DOC_DIR)/$(PROJECT)_manual.pdf

# ============================================================================
# Maintenance
# ============================================================================

clean:
	$(ECHO) "Cleaning build artifacts"
	$(Q)rm -rf $(OBJ_DIR) $(BIN_DIR)
	$(Q)rm -f gmon.out profile_report.txt
	$(Q)rm -f *.gcov *.gcda *.gcno

distclean: clean
	$(ECHO) "Cleaning everything"
	$(Q)rm -rf $(DATA_DIR)/output_*.dat
	$(Q)rm -rf $(PLOTS_DIR)/*.png $(PLOTS_DIR)/*.mp4
	$(Q)rm -rf $(DOC_DIR)/html $(DOC_DIR)/latex $(DOC_DIR)/*.pdf

help:
	@echo "$(PROJECT) v$(VERSION) - Build System"
	@echo ""
	@echo "Build targets:"
	@echo "  all          - Build release version"
	@echo "  debug        - Build with debug symbols"
	@echo "  profile      - Build with profiling enabled"
	@echo ""
	@echo "Simulation:"
	@echo "  run          - Run standard test"
	@echo "  run-shock    - Run shock tube test with visualization"
	@echo "  run-convergence - Test convergence"
	@echo "  benchmark    - Performance benchmark"
	@echo ""
	@echo "Analysis:"
	@echo "  plots        - Generate plots from results"
	@echo "  animate      - Create animation"
	@echo ""
	@echo "Development:"
	@echo "  gdb          - Run in debugger"
	@echo "  valgrind     - Check for memory leaks"
	@echo "  prof         - Profile performance"
	@echo "  coverage     - Generate code coverage"
	@echo ""
	@echo "Documentation:"
	@echo "  docs         - Generate HTML documentation"
	@echo "  docs-pdf     - Generate PDF manual"
	@echo ""
	@echo "Maintenance:"
	@echo "  clean        - Remove build artifacts"
	@echo "  distclean    - Remove all generated files"
	@echo "  help         - Show this message"

.PHONY: all debug profile run run-shock run-convergence benchmark
.PHONY: plots animate gdb valgrind prof coverage
.PHONY: docs docs-pdf clean distclean help
```

---

## 🎯 Final Exercise: Your Own Project

### Create a Complete Build System

**Goal:** Apply everything you learned to your current/upcoming project.

**Requirements:**

1. **Directory Structure**
   - Organized src/, include/, obj/, bin/
   - Data directory for inputs/outputs
   - Tests directory

2. **Build Configurations**
   - Debug build with sanitizers
   - Release build with optimizations
   - Optional: Profile build

3. **Automatic Features**
   - Dependency generation (-MMD -MP)
   - Pattern rules for compilation
   - Parallel build support

4. **Utility Targets**
   - clean, distclean
   - run targets with different parameters
   - test target
   - help target

5. **Quality Tools**
   - Integration with valgrind
   - Integration with gdb
   - Optional: static analysis, code formatting

6. **Documentation**
   - Comments in Makefile explaining sections
   - help target showing usage
   - README with build instructions

---

## 📝 Makefile Template for Course Projects

```makefile
# ============================================================================
# Makefile Template for Astronomy Lab Projects
# Author: [Your Name]
# Date: [Date]
# ============================================================================

# Project configuration
PROJECT = myproject
CC = gcc
CFLAGS = -Wall -Wextra -std=c11 -Iinclude
LDFLAGS = -lm

# Directories
SRC_DIR = src
INC_DIR = include
OBJ_DIR = obj
BIN_DIR = bin

# Files
TARGET = $(BIN_DIR)/$(PROJECT)
SRCS = $(wildcard $(SRC_DIR)/*.c)
OBJS = $(SRCS:$(SRC_DIR)/%.c=$(OBJ_DIR)/%.o)
DEPS = $(OBJS:.o=.d)

# Create directories
$(shell mkdir -p $(OBJ_DIR) $(BIN_DIR))

# Default target
all: $(TARGET)

# Build executable
$(TARGET): $(OBJS)
	$(CC) -o $@ $^ $(LDFLAGS)

# Compile source files
$(OBJ_DIR)/%.o: $(SRC_DIR)/%.c
	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@

# Include dependencies
-include $(DEPS)

# Clean
clean:
	rm -rf $(OBJ_DIR) $(BIN_DIR)

# Phony targets
.PHONY: all clean

# ============================================================================
# Add your custom targets below
# ============================================================================
```

---

## 🎓 Summary and Key Takeaways

### What You Learned

1. **Make Basics**
   - Target: dependency: command syntax
   - TAB character requirement
   - Timestamp-based rebuilding

2. **Variables**
   - Definition and usage
   - Automatic variables ($@, $<, $^)
   - Variable substitution

3. **Pattern Rules**
   - %.o: %.c syntax
   - Avoiding repetition
   - Maintainable builds

4. **Automatic Dependencies**
   - -MMD -MP flags
   - Including .d files
   - Header change detection

5. **Project Organization**
   - Directory structure
   - Multiple configurations
   - Phony targets

6. **Advanced Features**
   - Conditional compilation
   - Library creation
   - Testing integration
   - Documentation generation

### The Makefile Development Process

**Start simple:**
```makefile
hello: hello.c
	gcc -o hello hello.c
```

**Add complexity gradually:**
1. Multiple files
2. Variables
3. Pattern rules
4. Automatic dependencies
5. Directory structure
6. Configurations and utilities

**Final result:** Professional build system!

---

## 💡 Best Practices Checklist

When writing a Makefile, ensure:

- [ ] Uses variables for compiler, flags, directories
- [ ] Has pattern rules (%.o: %.c)
- [ ] Generates automatic dependencies (-MMD -MP)
- [ ] Supports parallel builds (make -j)
- [ ] Has clean target
- [ ] Declares phony targets
- [ ] Has help target
- [ ] Comments explain non-obvious parts
- [ ] Works from any directory
- [ ] Rebuilds when Makefile changes

---

## 🚨 Common Mistakes to Avoid

### Mistake 1: Using Spaces Instead of Tabs
```makefile
target: deps
    echo "hello"    # ❌ Spaces!
	echo "hello"    # ✓ Tab!
```

**How to detect:** `cat -A Makefile` shows ^I for tabs

---

### Mistake 2: Not Declaring Phony Targets
```makefile
clean:
	rm -f *.o

# If a file named "clean" exists, make clean won't work!

# Fix:
.PHONY: clean
clean:
	rm -f *.o
```

---

### Mistake 3: Not Using -f with rm
```makefile
clean:
	rm *.o    # ❌ Fails if no .o files!

clean:
	rm -f *.o # ✓ Succeeds even if no files
```

---

### Mistake 4: Forgetting Dependencies
```makefile
# ❌ main.o should depend on headers too!
main.o: main.c
	gcc -c main.c

# ✓ Include header dependencies
main.o: main.c utils.h config.h
	gcc -c main.c

# ✓✓ Or use automatic dependencies!
```

---

### Mistake 5: Hardcoding Everything
```makefile
# ❌ Hard to modify
nbody: main.o gravity.o
	gcc -o nbody main.o gravity.o -lm -O3 -Wall

# ✓ Flexible and maintainable
CC = gcc
CFLAGS = -Wall -O3
LDFLAGS = -lm
$(TARGET): $(OBJS)
	$(CC) -o $@ $^ $(LDFLAGS)
```

---

### Mistake 6: Compiling Everything Together
```makefile
# ❌ Recompiles everything always
nbody: main.c gravity.c integrator.c
	gcc -o nbody main.c gravity.c integrator.c -lm

# ✓ Separate compilation
nbody: main.o gravity.o integrator.o
	gcc -o nbody main.o gravity.o integrator.o -lm

%.o: %.c
	gcc -c $< -o $@
```

---

### Mistake 7: Not Using Variables for File Lists
```makefile
# ❌ Repeated manually
nbody: main.o gravity.o integrator.o output.o input.o utils.o
	gcc -o nbody main.o gravity.o integrator.o output.o input.o utils.o -lm

# ✓ Use variables
OBJS = main.o gravity.o integrator.o output.o input.o utils.o
$(TARGET): $(OBJS)
	$(CC) -o $@ $^ $(LDFLAGS)

# ✓✓ Auto-discover files
SRCS = $(wildcard src/*.c)
OBJS = $(SRCS:src/%.c=obj/%.o)
```

---

## 🎯 Quick Reference Card

### Essential Make Commands

```bash
make              # Build default target (usually 'all')
make target       # Build specific target
make -j4          # Build with 4 parallel jobs
make -j           # Use all available cores
make -n           # Dry run (show commands without executing)
make -d           # Debug mode (verbose output)
make clean        # Usually removes build artifacts
make help         # Show available targets (if implemented)
```

### Essential Makefile Syntax

```makefile
# Variable definition
VAR = value
VAR := value    # Immediate evaluation
VAR ?= value    # Only if not already defined
VAR += value    # Append

# Variable usage
$(VAR)
${VAR}

# Automatic variables
$@    # Target name
$<    # First prerequisite
$^    # All prerequisites
$?    # Prerequisites newer than target
$*    # Stem of pattern rule

# Pattern rules
%.o: %.c
	command

# Conditional
ifeq ($(CC),gcc)
    CFLAGS += -Wall
endif

# Phony targets
.PHONY: clean all test

# Include files
include file.mk
-include file.mk    # Don't error if missing
```

---

## 📚 Additional Resources

### Documentation

**Official Make Manual:**
- https://www.gnu.org/software/make/manual/

**Tutorial Resources:**
- "Managing Projects with GNU Make" (O'Reilly book)
- https://makefiletutorial.com/
- https://www.cs.colby.edu/maxwell/courses/tutorials/maketutor/

**Advanced Topics:**
- Recursive Make Considered Harmful: http://aegis.sourceforge.net/auug97.pdf
- Non-recursive Make: https://www.miller.emu.id.au/pmiller/books/rmch/

### Tools

**Makefile Debuggers:**
- `make -d` - Built-in debug mode
- `remake` - Enhanced Make with debugging
- `bear` - Generate compilation database

**Alternative Build Systems:**
- CMake - Cross-platform build system generator
- Meson - Fast, user-friendly build system
- Ninja - Small, fast build system
- Bazel - Google's build system

---

## 🎓 Integration with Course Workflow

### Makefile + Git Workflow

**1. Initial Setup**
```bash
# Create project
mkdir my_nbody_sim
cd my_nbody_sim

# Initialize Git
git init

# Create directory structure
mkdir -p src include obj bin data

# Create Makefile (using template)
# ... create Makefile ...

# Create .gitignore
cat > .gitignore << EOF
obj/
bin/
*.o
*.d
*.out
EOF

# First commit
git add Makefile .gitignore src/ include/
git commit -m "Initial project structure with Makefile"
```

**2. Development Cycle**
```bash
# Edit code
vim src/gravity.c

# Build
make

# Test
make run

# If bugs, debug
make debug
make run-gdb

# Commit when working
git add src/gravity.c
git commit -m "Implement gravity calculation"
```

**3. Team Collaboration**
```bash
# Pull teammate's changes
git pull origin main

# Rebuild (Make handles dependencies!)
make

# Your changes don't conflict if Makefile is good
```

---

### Makefile in Assignment Submissions

**What to submit:**
```
assignment_3/
├── Makefile          # ← Always include!
├── README.md         # Build instructions
├── src/
│   ├── main.c
│   └── ...
├── include/
│   └── ...
└── data/
    └── test_input.dat
```

**In README.md:**
```markdown
# N-Body Simulation - Assignment 3

## Building

```bash
make              # Build release version
make debug        # Build debug version
```

## Cleaning

```bash
make clean        # Remove build artifacts
```
---


# Quick Reference: Makefile Cheat Sheet

```makefile
# ============================================================================
# MAKEFILE CHEAT SHEET
# ============================================================================

# VARIABLES
VAR = value              # Recursive expansion
VAR := value             # Simple expansion
VAR ?= value             # Set if not already set
VAR += value             # Append

# AUTOMATIC VARIABLES
$@    # Target name
$<    # First prerequisite  
$^    # All prerequisites
$?    # Newer prerequisites
$*    # Stem (in pattern rules)

# PATTERN RULES
%.o: %.c
	$(CC) -c $< -o $@

# CONDITIONALS
ifeq ($(VAR),value)
    # statements
endif

# FUNCTIONS
$(wildcard pattern)           # List matching files
$(patsubst from,to,text)     # Pattern substitution
$(addprefix prefix,names)    # Add prefix
$(addsuffix suffix,names)    # Add suffix
$(shell command)             # Run shell command
$(foreach var,list,text)     # Loop

# PHONY TARGETS
.PHONY: clean all test

# COMMON PATTERNS
SRCS = $(wildcard src/*.c)
OBJS = $(SRCS:src/%.c=obj/%.o)
DEPS = $(OBJS:.o=.d)

# DIRECTORY CREATION
$(shell mkdir -p $(DIRS))

# AUTOMATIC DEPENDENCIES
-include $(DEPS)
%.o: %.c
	$(CC) -MMD -MP -c $< -o $@

# ============================================================================
```

Save this for quick reference! 📋
