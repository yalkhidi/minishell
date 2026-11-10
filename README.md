# minishell

A bash-like shell reimplemented in C: parsing, piping, redirections, environment variable expansion, builtins, and signal handling, with `&&`/`||` logical operators and heredoc support.

A group project with [zsalih](https://github.com/zsalih).

## Concepts covered
- Lexing and parsing a command line into an AST (`tokenizer/`, `parser/`)
- Quote handling and environment variable expansion (`expander/`)
- Process management: fork/execve, pipes, redirections, heredocs (`execution/`)
- Builtins: `cd`, `echo`, `env`, `exit`, `export`, `pwd`, `unset` (`builtins/`)
- Signal handling (Ctrl-C, Ctrl-D, Ctrl-\\) matching bash's behavior
- Bonus: `&&`/`||` logical operators and heredoc expansion

## Build & run
```sh
make
./minishell
```

---
Part of the 42 School curriculum.
