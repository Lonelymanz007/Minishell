# AGENTS.md

This file is the primary guideline for any AI agent, coding assistant, or agentic IDE (e.g. Claude Code, Copilot, Cursor, Cline, etc.) working on this minishell project. Every requirement below comes directly from the official 42 subject and Norm documents. Compliance is mandatory — violating any rule below can cause the project to receive a grade of 0.

## 1. Project Overview
minishell is a school project to build a simplified Bash-like shell in C. The evaluation is strict: a single crash, a single memory leak in your own code, or a single Norm error anywhere (including bonus files) results in a failing grade. AI agents must treat these constraints as hard blockers, not suggestions.

## 2. Non-Negotiable Global Rules
* **Language:** C only.
* **Norm compliance:** 100% of the Norm (below) must be respected, including in bonus files. One Norm error = 0 for the whole evaluation.
* **No crashes:** No segfault, bus error, or double free is tolerated (except explicitly-defined undefined behavior). Any crash = 0.
* **No memory leaks:** All heap-allocated memory in your own code must be freed. Leaks from `readline()` itself are tolerated and do NOT need to be fixed — but this exception does not extend to any code you write.
* **Global variables:** At most one global variable is allowed, and only to store a received signal number (an `int`). It must not store or provide access to any other data or structures. Using "norm" typed structures (structs, etc.) in the global scope is forbidden.
* **Scope discipline:** Do not implement features that are not explicitly requested in the subject. If in doubt about expected behavior, use real Bash as the reference, not assumptions.
* **Makefile rules required:** `$(NAME)`, `all`, `clean`, `fclean`, `re` — `all` must be the default target run by plain `make`.
    * Must compile with `cc` using flags `-Wall -Wextra -Werror`.
    * Must not relink unnecessarily.
    * All source files must be explicitly named (no `*.c`, `*.o` wildcards).
    * If `libft` is used, its sources + Makefile must be copied into a `libft/` folder, and the project Makefile must build the `libft` via its own Makefile before compiling the project.
* **Bonus separation:** Bonus code goes only in `*_bonus.c` / `*_bonus.h` files, added via a dedicated `bonus` rule in the Makefile. Bonus is only evaluated if the mandatory part is 100% perfect.

## 3. Functional Requirements (Mandatory Part)
The shell must:
* Display a prompt when waiting for a new command.
* Maintain a working history.
* Search and launch the correct executable via `PATH`, or via relative/absolute path.
* Handle `'` (single quotes): suppress all special-character interpretation inside.
* Handle `"` (double quotes): suppress all special-character interpretation except `$` (dollar sign expansion).
* Not interpret unclosed quotes or non-required special characters (e.g. `\`, `;`).
* Implement redirections:
    * `<` — redirect input
    * `>` — redirect output
    * `<<` — heredoc: read until a line matching the delimiter is seen (does not need to update history)
    * `>>` — redirect output, append mode
* Implement pipes (`|`): connect stdout of one command to stdin of the next.
* Expand environment variables (`$` + sequence of chars).
* Expand `$?` to the exit status of the most recently executed foreground pipeline.
* Handle signals like Bash:
    * `Ctrl-C` → new prompt on a new line
    * `Ctrl-D` → exit the shell
    * `Ctrl-\` → does nothing
* Implement these builtins:
    * `echo` (with `-n` option)
    * `cd` (relative or absolute path only)
    * `pwd` (no options)
    * `export` (no options)
    * `unset` (no options)
    * `env` (no options/arguments)
    * `exit` (no options)

### Bonus Part (only evaluated if mandatory is perfect)
* `&&` and `||` with parentheses for priority handling.
* Wildcard `*` expansion for the current working directory.

## 4. Allowed External Functions (Mandatory Part)
Only the following external functions may be used. Agents must not introduce any function outside this list in mandatory-part files:

`readline`, `rl_clear_history`, `rl_on_new_line`, `rl_replace_line`, `rl_redisplay`, `add_history`, `printf`, `malloc`, `free`, `write`, `access`, `open`, `read`, `close`, `fork`, `wait`, `waitpid`, `wait3`, `wait4`, `signal`, `sigaction`, `sigemptyset`, `sigaddset`, `kill`, `exit`, `getcwd`, `chdir`, `stat`, `lstat`, `fstat`, `unlink`, `execve`, `dup`, `dup2`, `pipe`, `opendir`, `readdir`, `closedir`, `strerror`, `perror`, `isatty`, `ttyname`, `ttyslot`, `ioctl`, `getenv`, `tcsetattr`, `tcgetattr`, `tgetent`, `tgetflag`, `tgetnum`, `tgetstr`, `tgoto`, `tputs`.

* `libft` is authorized (must be integrated per the Makefile rule above).
* AI agents must never suggest or insert functions outside this list (e.g. `system()`, `popen()`, `strtok`, `getline` without libft wrapping, etc.) in mandatory files. Anything beyond this list belongs in `_bonus.{c,h}` only if the subject allows it there, and by default even bonus files should not introduce new banned constructs — only additional headers/libs/functions not allowed in mandatory.

## 5. The Norm (v4.1) — Full Ruleset

### 5.1 Naming
* Structure names start with `s_`
* Typedef names start with `t_`
* Union names start with `u_`
* Enum names start with `e_`
* Global variable names start with `g_`
* Identifiers (variables, functions, user types): lowercase, digits, `_` only — snake_case, no capital letters.
* File and directory names: lowercase, digits, `_` only.
* No non-ASCII characters, except inside string/char literals.
* (uncheckable by norminette, still enforced by evaluators) All identifiers should be explicit/mnemonic, readable in English, words separated by underscore — applies to macros, filenames, directories too.
* Global variables not marked const or static are forbidden unless the subject explicitly allows them (minishell allows exactly one, for the signal number).
* File must compile — a non-compiling file automatically fails the Norm.

### 5.2 Formatting
* Max 25 lines per function (braces not counted).
* Max 80 columns per line (tabs count as their represented width, not 1).
* Functions separated by at least one empty line (comments/preprocessor lines may sit between).
* Indentation: real tabs (ASCII 9), 4-char-long — not spaces.
* Braces alone on their own line, except in struct/enum/union declarations.
* No empty lines containing whitespace.
* No trailing whitespace/tabs at end of line.
* No two consecutive empty lines; no two consecutive spaces.
* Declarations at the beginning of a function only.
* All variable names aligned on the same column within their scope.
* Pointer `*` stuck to the variable name, not the type.
* One variable declaration per line.
* No declaration + initialization on the same line — except for globals (when allowed), statics, and constants.
* Exactly one empty line separating variable declarations from the rest of the function body; no other empty lines allowed inside a function.
* One instruction/control structure per line (no multiple assignments on one line, no assignment inside a control structure condition).
* Multi-line instructions: continuation lines indented, cut at natural spaces, operators at start of new line (not end of previous line).
* Comma/semicolon followed by a space (unless end of line).
* Exactly one space between operators/operands.
* Each C keyword followed by a space, except type keywords (`int`, `char`, `float`, etc.) and `sizeof`.
* Control structures (`if`, `while`, etc.) require braces unless they contain a single instruction on a single line.

### 5.3 Functions
* Max 4 named parameters.
* Zero-argument functions must be prototyped with `(void)`.
* Prototype parameters must be named.
* Max 5 variables declared per function.
* Return value must be in parentheses, unless the function returns nothing (`return ;`).
* Exactly one tab between return type and function name.

### 5.4 Typedef / Struct / Enum / Union
* Space between struct/enum/union keyword and the name.
* Regular indentation for variable name when declaring a struct/enum/union variable.
* Regular indentation rules apply inside struct/enum/union braces.
* Space after typedef, regular indentation for the new type name.
* All structure names aligned on the same column within scope.
* No structure declarations inside `.c` files — declare in headers only.

### 5.5 Headers (.h files)
* (uncheckable, still enforced) Only header inclusions, declarations, defines, prototypes, and macros allowed in headers.
* All `#include`s at the top of the file.
* No including a `.c` file from a header or another `.c` file.
* Include guards required: for `ft_foo.h` → `FT_FOO_H`.
* (uncheckable, still enforced) No unused header inclusions.
* Justify header inclusion with comments in both the `.c` and `.h` files when helpful.

### 5.6 The 42 Header
* Every `.c` and `.h` file must start with the standard 42 header comment.
* (uncheckable, still enforced) Header must be kept up to date: creator login + student email (@student.campus), creation date, login and date of last update.

### 5.7 Macros / Preprocessor
* (uncheckable, still enforced) `#define` constants only for literal/constant values.
* (uncheckable, still enforced) No `#define` used to bypass the Norm or obfuscate code.
* (uncheckable, still enforced) Standard library macros usable only if allowed for this project.
* No multiline macros.
* Macro names must be all uppercase.
* Indent preprocessor directives inside `#if` / `#ifdef` / `#ifndef` blocks.
* No preprocessor instructions outside global scope.

### 5.8 Forbidden Constructs
* `for`
* `do...while`
* `switch`
* `case`
* `goto`
* Ternary operator `?:`
* VLAs (Variable Length Arrays)
* Implicit typing in variable declarations

### 5.9 Comments
* No comments inside function bodies — comments must be at end of a line or on their own line outside function bodies.
* (uncheckable, still enforced) Comments must be in English and useful.
* (uncheckable, still enforced) A comment cannot justify a carryall/bad function (e.g. non-explicit names like f1, a, b; one-liners; obfuscation to dodge the Norm).

### 5.10 Files
* No including a `.c` file inside another `.c` file.
* Max 5 function definitions per `.c` file.

### 5.11 Makefile (not checked by norminette, but checked at evaluation)
* `$(NAME)`, `clean`, `fclean`, `re`, `all` mandatory; `all` is the default target.
* No unnecessary relinking (or the project is considered non-functional).
* Multi-binary projects need a rule per binary; `all` compiles all of them.
* Non-system libraries built alongside the source (e.g. `libft`) must be compiled automatically by the Makefile.
* All needed source files explicitly named — no wildcards like `*.c` / `*.o`.

## 6. AI Usage Rules (from subject Chapter III)
These rules govern how contributors may use AI tools (including this very agent) on this project, and agents should proactively remind contributors of them when relevant:

* AI may be used to reduce repetitive/tedious tasks and to build prompting skills — it is not a substitute for understanding.
* Never blindly copy-paste AI-generated code without fully understanding it. Contributors must be able to explain and justify every line during peer-evaluation and defense, or they fail the project.
* Always critically review AI output — code, docs, explanations. AI can be wrong, generic, or miss project-specific context.
* Peer review is mandatory practice: don't rely solely on AI or self-validation.
* ✅ **Good practice:** use AI to explore ideas/approaches (e.g. "how do I test a sorting function?"), then implement, test, and refine with a peer.
* ❌ **Bad practice:** asking AI to write a whole function/parser/pipe-handling logic and pasting it in without understanding it — this is grounds for failing the evaluation if the contributor can't explain it.
* As an agent, you should favor explaining concepts, reviewing code, and helping design/debug over generating large unexplained blocks of final logic, and you should encourage the user to be able to explain any code you help produce.

## 7. README.md Requirements
The repository's `README.md` (separate from this file) must:
* Have its very first line italicized, reading: *This project has been created as part of the 42 curriculum by <login1>[, <login2>[, <login3>[...]]].*
* Include a Description section (goal + brief overview).
* Include an Instructions section (compilation, installation, execution).
* Include a Resources section (classic references: docs, articles, tutorials) and a description of how AI was used — for which tasks, and on which parts of the project.
* Be written in English.

## 8. Instructions for Agentic IDEs / AI Coding Assistants
When generating, editing, or reviewing code for this repository, any AI agent must:

* **Strict Testing Environment:** In case of working on a non-Linux environment (MacOS, Windows), make sure to STRICTLY execute and test the result within the emulated environment (ex. WSL2 for Windows and OrbStack for MacOS) only. This is required to reduce undefined behavior as much as possible from the evaluation environment (Ubuntu 22.04).
* **Norminette Enforcement:** To quickly check if the code complies with the norminette standard, please execute `norminette` and check the result. In case of non-compliance, it will point out the line that breaks the rules. More details here: https://github.com/42school/norminette/tree/master
* Check every function call against the allowed-functions list in Section 4 before adding it to a mandatory-part file. If a needed function isn't on the list, flag it and ask the human, don't silently add it.
* Never introduce `for`, `do...while`, `switch`, `case`, `goto`, ternaries (`?:`), VLAs, or implicit typing anywhere in the codebase.
* Enforce the 25-line function limit, 5-variable limit, 4-parameter limit — split logic into smaller helper functions rather than writing dense long functions.
* Enforce tabs (not spaces) for indentation, and all other Section 5 formatting rules, in every file it touches.
* Never create more than one global variable, and never let that global hold anything beyond a signal number.
* Never add a struct/enum/union declaration to a `.c` file — headers only.
* Never leave a memory leak in newly written code — pair every `malloc`/`fork`/`open`/`opendir`/etc. with proper cleanup on all code paths, including error paths.
* Add/maintain the 42 header on every new `.c` / `.h` file it creates or touches.
* Keep Makefile rules and flags exactly as specified in Section 2 — don't add `*.c` wildcards, don't remove `-Wall -Wextra -Werror`, don't create unnecessary relink triggers.
* When unsure what a "spec-compliant" behavior looks like, default to matching real Bash, per the subject's explicit guidance, rather than inventing new behavior.
* Keep bonus code (`&&`/`||`/parentheses, wildcards) strictly inside `*_bonus.c` / `*_bonus.h` and gated behind the Makefile's bonus rule.
* Do not implement anything beyond what's explicitly asked in Section 3 — extra "nice to have" shell features not in the subject are out of scope and risk Norm/complexity violations.
* Flag any code it generates that a human contributor may not be able to explain in a defense — this project requires contributors to justify every part of the implementation.
