# BST – Binary Search Tree

A simple interactive Binary Search Tree (BST) implementation written in C++.

## Tech Stack

- **Language:** C++ (standard library only – `<iostream>`)
- **Build system / IDE:** Visual Studio (`.sln` / `.vcxproj` project files)

## Architecture

The project is a single-file console application (`BST - Binary Search Tree.cpp`) built around a recursive linked-node structure:

```
Wezel (node)
 ├── klucz  – unsigned int key
 ├── lewy   – pointer to left child
 └── prawy  – pointer to right child
```

Core functions:

| Function | Description |
|---|---|
| `StworzWezel(key)` | Allocates and initialises a new node |
| `DodajDoDrzewa(root, key)` | Iteratively inserts a key into the tree |
| `Szukaj(root, key)` | Recursively searches for a key; returns the node or `nullptr` |
| `WezMinimum(root)` | Recursively finds the minimum key |
| `WezMaksimum(root)` | Recursively finds the maximum key |
| `UsunWezel(root, key)` | Recursively deletes a node (handles leaf, one-child, and two-children cases) |

The `main` function runs an infinite read-eval loop until the `q` command is received, then frees all remaining nodes before exiting.

## How to Use

### Build

Open `BST - Binary Search Tree.sln` in **Visual Studio** and build the solution (or use `cl` from the Developer Command Prompt).

### Run

The program reads commands from **standard input**, one per line. Keys must be non-negative integers (`unsigned int`).

| Command | Action |
|---|---|
| `+ <key>` | Insert a node with the given key |
| `- <key>` | Delete the node with the given key (ignored if not found) |
| `? <key>` | Search – prints `1` if found, `0` otherwise |
| `m` | Print the minimum key in the tree |
| `M` | Print the maximum key in the tree |
| `q` | Quit the program |

### Example

```
+ 10
+ 20
+ 30
m
M
? 20
- 20
? 20
q
```

**Output:**
```
10
30
1
0
```
