# C++ with GitHub Codespaces

GitHub Codespaces provides a Linux development environment hosted in the cloud. You can write, compile, run, and debug C++ directly from your browser or through Visual Studio Code.

## 1. Create the repository

On GitHub:

1. Select **New repository**.
2. Name it, for example:

```text
cpp-learning
```

3. Enable **Add a README file**.
4. Select **Create repository**.

## 2. Open the Codespace

From the repository:

1. Select **Code**.
2. Open the **Codespaces** tab.
3. Select **Create codespace on main**.

GitHub will open a cloud-based Visual Studio Code environment.

## 3. Check the C++ compiler

Open the terminal with:

```text
Ctrl + `
```

Run:

```bash
g++ --version
```

Also check the debugger:

```bash
gdb --version
```

Codespaces normally provides many common development tools through its default development container.

A repository can also define its own environment using:

```text
.devcontainer/devcontainer.json
```

## 4. Create a C++ program

Create a file named:

```text
main.cpp
```

Add:

```cpp
#include <iostream>
#include <string>

int main()
{
    std::string name;

    std::cout << "Enter your name: ";
    std::getline(std::cin, name);

    std::cout << "Hello, " << name << "!" << std::endl;

    return 0;
}
```

## 5. Compile the program

In the terminal:

```bash
g++ main.cpp -o main
```

Recommended command with warnings and C++20:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp -o main
```

### Command explanation

| Element      | Meaning                              |
| ------------ | ------------------------------------ |
| `g++`        | C++ compiler                         |
| `-std=c++20` | Uses the C++20 standard              |
| `-Wall`      | Enables common warnings              |
| `-Wextra`    | Enables additional warnings          |
| `-Wpedantic` | Checks strict standard compliance    |
| `main.cpp`   | Source file                          |
| `-o main`    | Names the compiled executable `main` |

## 6. Run the program

```bash
./main
```

Example result:

```text
Enter your name: John
Hello, John!
```

## 7. Compile multiple files

Example structure:

```text
cpp-learning/
├── main.cpp
├── Calculator.cpp
└── Calculator.h
```

Compile:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic main.cpp Calculator.cpp -o app
```

Run:

```bash
./app
```

## 8. Debug the program

Install or enable the official Microsoft **C/C++** extension in Codespaces.

It provides:

* IntelliSense
* Code navigation
* Error detection
* Breakpoints
* GDB debugging

Compile with debugging information:

```bash
g++ -std=c++20 -g main.cpp -o main
```

Then:

1. Place a breakpoint by clicking beside a line number.
2. Open **Run and Debug**.
3. Select **C++ (GDB/LLDB)**.
4. Select the `g++` option.
5. Press `F5`.

## 9. Save your work on GitHub

In the terminal:

```bash
git status
git add .
git commit -m "Add first C++ program"
git push
```

The files remain in your GitHub repository after the Codespace is stopped or deleted, provided that you commit and push them.

## Recommended project structure

```text
cpp-project/
├── .devcontainer/
│   └── devcontainer.json
├── include/
│   └── Calculator.h
├── src/
│   ├── Calculator.cpp
│   └── main.cpp
├── .gitignore
├── CMakeLists.txt
└── README.md
```

For small learning programs, compiling directly with `g++` is sufficient.

For larger projects, use **CMake**, which Visual Studio Code supports through the **CMake Tools** extension.
