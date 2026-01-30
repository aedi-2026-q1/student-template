# AED-I Student C Project Template

This is a beginner-friendly C project template designed to help students perform C programming with modern tooling and best practices.

## Project Structure

```
.
├── Makefile         # Build automation configuration
├── README.md        # Project documentation (this file)
├── src/
│   └── main.c       # Main C source file
└── build/           # Compiled binaries (created after building)
    └── main         # Executable output
```

## Building the Project

This project uses GNU Make to automate the build process. The compilation uses:
- **Compiler**: clang
- **C Standard**: C20 (`-std=c2x`)
- **Flags**: `-Wall` (enable all warnings)

### Build Commands

```bash
# Build the project (default target)
make

# Or explicitly run the 'all' target
make all

# Clean up build artifacts
make clean
```

## Running the Project

```bash
# Build and run in one command
make run

# Or run the executable directly (after building)
./build/main
```

## Makefile Targets

| Target | Description |
|--------|-------------|
| `all` | Compiles the project and creates the executable |
| `run` | Builds the project and runs the executable |
| `clean` | Removes the `build/` directory |

## Learning Objectives

This template demonstrates:
- ✅ Modern C (C20 standard)
- ✅ Makefile basics for build automation
- ✅ Compiler flags and warnings
- ✅ Project directory organization
- ✅ Creating and running executables

## Getting Started

1. **Edit** `src/main.c` with your C code
2. **Build** with `make`
3. **Run** with `./build/main`
4. **Clean up** with `make clean`

## Tips for Learners

- Always compile with warning flags (`-Wall`) to catch potential bugs
- Use a modern C standard like C20 to learn current best practices
- Keep your source files in the `src/` directory
- Use `make clean` before major changes to ensure a fresh build
- Study the `Makefile` to understand how compilation commands are automated

## Development Environment

This project is configured to run in a **VS Code Dev Container** using Docker and Alpine Linux. The development environment includes a comprehensive set of tools and libraries for C development.

### Development Tools

| Tool | Purpose |
|------|---------|
| **clang** | Modern C compiler with excellent diagnostics |
| **build-base** | Core build tools (gcc, make, libc development files) |
| **cmake** | Advanced build system for larger projects |
| **git** | Version control system |
| **gdb** | GNU Debugger for debugging executables |
| **clang-extra-tools** | Additional clang utilities and linters |
| **valgrind** | Memory profiling and debugging tool to detect memory leaks |

### Development Environment Setup

To run this project:
1. Open in VS Code with Dev Containers extension installed
2. The `.devcontainer/` folder configures the Docker environment automatically
3. All tools are pre-installed and ready to use
