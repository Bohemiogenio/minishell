*This project has been created as part of the 42 curriculum by claherna, raulsanc.*

# Minishell

## Description

Minishell is a simple shell implementation written in C, inspired by Bash. It reads and executes user commands through an interactive prompt, handling features such as pipes, redirections, environment variable expansion, signal management, and built-in commands.

The goal of this project is to understand how a Unix shell works under the hood — from tokenizing and parsing user input to forking processes and managing file descriptors.

## Instructions

### Requirements

- A Unix-like operating system (Linux / macOS)
- `cc` compiler
- `make`
- `readline` library (`libreadline-dev` on Debian/Ubuntu)

### Compilation

```bash
make        # Compiles the project
make clean  # Removes object files
make fclean # Removes object files and the binary
make re     # Full recompile
```

### Execution

```bash
./minishell
```

Once running, the shell displays a prompt (`minishell$`) and waits for commands. It supports:

- **Builtins**: `echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`
- **Pipes**: `cmd1 | cmd2 | cmd3`
- **Redirections**: `<`, `>`, `>>`, `<<` (heredoc)
- **Environment variables**: `$VAR`, `$?`
- **Quotes**: single (`'`) and double (`"`) with proper expansion rules
- **Signals**: `Ctrl-C`, `Ctrl-D`, `Ctrl-\` behave like in Bash

### Example session

```console
minishell$ echo "Hola $USER" | tr a-z A-Z
HOLA RAUL
minishell$ ls /etc | grep -c conf > out.txt
minishell$ cat < out.txt
30
minishell$ cat << EOF
> heredoc line
> EOF
heredoc line
minishell$ noexiste
minishell: noexiste: command not found
minishell$ echo $?
127
```

### How it works

Each input line goes through four stages, each in its own folder under `src/`:

1. **Lexer** (`lexer/`) splits the line into tokens (words, pipes, redirections) and checks the syntax.
2. **Parser** (`parser/`) groups the tokens into commands with their arguments and redirections.
3. **Expander** (`expander/`) resolves `$VAR`, `$?` and removes quotes following Bash rules.
4. **Executor** (`executor/`) creates the pipes, forks one process per command, applies redirections and heredocs with `dup2`, and runs built-ins in the parent when needed.

## Resources

- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [The Open Group — Shell Command Language](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html)
- `man bash`, `man readline`, `man 2 pipe`, `man 2 dup2`, `man 2 execve`, `man 2 fork`

### AI Usage

AI tools were used during this project as a support resource for:

- Understanding technical concepts, terminology, and usage of system calls and shell mechanisms
- Verifying expected behavior of commands and comparing outputs against Bash as a reference
