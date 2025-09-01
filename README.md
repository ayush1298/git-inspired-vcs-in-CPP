# git-inspired-vcs-in-CPP

# A Git-Inspired Version Control System in C++

## 📌 Overview

**MyGit** is a lightweight version control system inspired by Git, built from scratch in **C++**. It supports both **CLI** and **Qt-based GUI** interfaces, demonstrating core concepts like content-addressable storage, commit history (DAG), branching, merging, and diffing.

---

## 🚀 Features

* **CLI Commands**: `init`, `add`, `commit`, `log`, `branch`, `checkout`, `merge`
* **Commit Graph**: Directed Acyclic Graph (DAG) to track history
* **Diff & Merge**: Myers diff algorithm + 3-way merge with conflict detection
* **Storage**: SHA-1 hashing with zlib-style compression
* **Design Patterns**: Memento, Command, Observer, Strategy
* **Qt GUI**: visualize commit history, branches, diffs, and staging area

---

## 🔧 Build & Run

### Requirements

* **C++17+**
* **CMake 3.15+**
* **Qt6 (optional)** for GUI
* **zlib (optional)** for compression

### Build CLI

```bash
git clone https://github.com/<your-username>/mygit.git
cd mygit
mkdir build && cd build
cmake ..
make -j4
./mygit --help
```

### Run GUI

```bash
./MyGitStudio
```
---
