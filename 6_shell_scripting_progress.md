# Shell Scripting --- Learning Progress

**Environment:** Ubuntu Linux\
**Shell:** Bash (`/bin/bash`)\
**Purpose:** Learning and practicing shell scripting as part of DevOps
training.

------------------------------------------------------------------------

## 1. Bash Fundamentals

-   Identified the current shell and distinguished the configured login
    shell from the shell process currently running.
-   Verified the available shells using `/etc/shells`.
-   Practiced basic shell commands and variable expansion.
-   Learned the role of the Bash shebang:

``` bash
#!/bin/bash
```

The shebang tells the operating system which interpreter should execute
the script.

## 2. Script Structure and Comments

Practiced organizing scripts with a shebang and descriptive comments.

Example:

``` bash
#!/bin/bash
##############
# Author: <author>
# Date: YYYY-MM-DD
# Subject: <script purpose>
##############
```

Comments begin with `#` and are not executed as commands.

## 3. Variables and Command Substitution

Practiced assigning command output to a variable using command
substitution:

``` bash
count=$(echo "$word" | grep -o "s" | wc -l)
```

-   `$(...)` executes the commands inside the parentheses and
    substitutes their standard output.
-   The output is assigned to the variable `count`.
-   This is command substitution, not ordinary arithmetic expansion.
-   Curly braces such as `${variable}` are used for parameter expansion
    and are not interchangeable with `$(...)`.

## 4. Pipes and Text Processing

Practiced combining commands through a pipeline:

``` bash
echo "$word" | grep -o "s" | wc -l
```

Command breakdown:

1.  `echo "$word"` prints the value of the variable.
2.  `grep -o "s"` prints each matching occurrence of `s` separately.
3.  `wc -l` counts the resulting lines.

This approach counts the number of matching lowercase `s` characters in
the input. Matching is case-sensitive unless an option such as `-i` is
used.

## 5. Loops and Conditional Logic

Practiced writing Bash scripts that iterate over number ranges and
evaluate conditions.

Example arithmetic condition:

``` bash
if (( i % 3 == 0 || i % 5 == 0 && i % 15 != 0 )); then
    echo "$i"
fi
```

Concepts practiced:

-   `for` loops for iterating over a sequence of values.
-   `if` statements for conditional execution.
-   `(( ... ))` for arithmetic evaluation in Bash.
-   `%` (modulo) for finding a remainder.
-   `&&` for logical AND.
-   `||` for logical OR.
-   `==` and `!=` for numeric comparisons inside arithmetic evaluation.

**Important precedence note:** In Bash arithmetic expressions, `&&` has
higher precedence than `||`. Parentheses can make the intended grouping
explicit.

For example, if the intention is to select numbers divisible by 3 or 5,
but not by 15:

``` bash
if (( (i % 3 == 0 || i % 5 == 0) && i % 15 != 0 )); then
    echo "$i"
fi
```

## 6. Practice Exercises

The following exercises have been used to practice the concepts above:

-   Iterate through numbers from 1 to 100.
-   Check divisibility using the modulo operator.
-   Combine multiple conditions using logical operators.
-   Count occurrences of a character using `grep -o` and `wc -l`.
-   Store the output of a command pipeline in a variable.

## 7. Concepts to Keep Distinct

  -----------------------------------------------------------------------
  Syntax                              Purpose
  ----------------------------------- -----------------------------------
  `$(command)`                        Command substitution: capture
                                      command output

  `${variable}`                       Parameter expansion: access or
                                      expand a variable

  `$(( expression ))`                 Arithmetic expansion: produce an
                                      arithmetic result

  `(( expression ))`                  Arithmetic evaluation: evaluate an
                                      arithmetic expression

  `"$variable"`                       Expand a variable while preserving
                                      its value as one argument

  `\|`                                Pipe one command's standard output
                                      to another command
  -----------------------------------------------------------------------

## 8. Current Learning Status

The topics documented above reflect the Bash concepts and exercises
practiced so far. This is a progress record, not a claim of mastery.

### Next areas to practice

-   Positional parameters and script arguments (`$1`, `$2`, `$@`, `$#`).
-   Exit statuses and `$?`.
-   Input using `read`.
-   String and numeric comparisons.
-   `case` statements.
-   Functions.
-   Arrays.
-   Redirection and file handling.
-   `grep`, `sed`, and `awk` in practical scripts.
-   Error handling and writing scripts that are safe to run repeatedly.
-   Debugging with `bash -x` and shell options.

------------------------------------------------------------------------

**Progress note:** Continue adding examples, command output, and
troubleshooting notes as each topic is practiced. Only mark a topic
complete after implementing and understanding it through practical
exercises.
