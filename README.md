# Flint

A command-line argument parser for Cave: flags, counted flags, options with
values, positionals and one level of subcommands, with typed errors,
"did you mean" suggestions and generated help text.

A program describes its command line in a `Spec`, parses a list of arguments,
and reads the result from a `Matches`. Flint never prints and never exits:
`--help`, `--version` and mistakes come back as values, and the program
decides what to do with them.

## Depending on it

In the program's `quarry.manifest`:

```
entry:src/main.cave
dep:flint=../flint/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

With the compiler alone: `cave run main.cave --dep flint=../flint/src -- ARGS`.

## A first program

```cave
use flint::Spec
use flint::Matches

fn run(m: &Matches) -> i32 {
    var out: bytes = seq_new()
    let has_greeting = flint::value(m, "greeting", &mut out)
    std::append_str(&mut out, ", ")
    let has_name = flint::value(m, "name", &mut out)
    if flint::present(m, "shout") {
        push(out, '!')
    }
    push(out, '\n')
    let w = fs::write_all(1, &out)
    return 0
}

fn main() -> i32 {
    var spec = flint::new_spec("hello", "Print a greeting.", "1.0.0")
    flint::flag(&mut spec, "shout", 's', "End with an exclamation mark")
    flint::option_default(&mut spec, "greeting", 'g', "TEXT", "Hello", "The word to greet with")
    flint::positional(&mut spec, "name", "Who to greet")

    match flint::parse_process(&spec) {
        Ok(outcome) => {
            match outcome {
                Matched(m) => { return run(&m) }
                Help(command) => {
                    var out: bytes = seq_new()
                    flint::render_help(&spec, command, &mut out)
                    let w = fs::write_all(1, &out)
                    return 0
                }
                Version => {
                    var out: bytes = seq_new()
                    flint::render_version(&spec, &mut out)
                    let w = fs::write_all(1, &out)
                    return 0
                }
            }
        }
        Err(e) => {
            var msg: bytes = seq_new()
            flint::render_error(&spec, &e, &mut msg)
            let w = fs::write_all(2, &msg)
            return flint::exit_status(&e)
        }
    }
}
```

```text
$ hello World
Hello, World
$ hello -sg Bonjour World
Bonjour, World!
$ hello --shuot World
hello: unknown option --shuot (did you mean --shout?)
$ hello --help
Usage: hello [OPTIONS] <name>

Print a greeting.

Arguments:
  <name>  Who to greet

Options:
  -s, --shout            End with an exclamation mark
  -g, --greeting <TEXT>  The word to greet with [default: Hello]
  -h, --help             Print help
  -V, --version          Print version
```

## Declaring a command line

Every declaration takes the spec, a name, and a line of help text. Options
also take a short form: a character such as `'o'`, or `0` for none.

| Declaration | On the command line |
|---|---|
| `flag(&mut s, "force", 'f', help)` | `--force`, `-f`; may be repeated, to no effect |
| `counter(&mut s, "verbose", 'v', help)` | `-v`, `-vvv`, `--verbose --verbose`; read with `count` |
| `option(&mut s, "output", 'o', "FILE", help)` | `--output FILE`, `--output=FILE`, `-o FILE`, `-oFILE`; at most once |
| `option_default(&mut s, "jobs", 'j', "N", "4", help)` | the same; the value is `4` when it is not given |
| `option_required(&mut s, "to", 0, "HOST", help)` | the same; leaving it out is an error |
| `option_repeated(&mut s, "include", 'I', "DIR", help)` | any number of times; every value is kept, in order |
| `positional(&mut s, "source", help)` | a required positional |
| `positional_optional(&mut s, "dest", help)` | a positional that may be left out |
| `rest(&mut s, "files", help)` | every remaining positional, none included |
| `rest_required(&mut s, "files", help)` | every remaining positional, at least one |

Names are made of ASCII letters, digits, `-` and `_`, and do not start with
`-`. An option is always declared by its long name; the short form is extra.
Options and positionals share one set of names, because both are read back
by name. Positionals are filled in declaration order: required ones first,
then optional ones, then at most one rest positional.

## Reading the result

| Call | Gives |
|---|---|
| `present(&m, "force")` | whether it was given on the command line (a default does not count) |
| `count(&m, "verbose")` | how many times it was given |
| `value(&m, "output", &mut out)` | appends the value (given or default; the last, if repeated) to `out`; `false` if there is none |
| `value_i64(&m, "jobs", 1, 64)` | the value as an `i64` in `1..64` inclusive, or an `Error` |
| `values_len(&m, "include")` | how many values it has |
| `value_at(&m, "include", i, &mut out)` | appends value `i` to `out`; `false` if `i` is out of range |
| `value_at_i64(&m, "n", i, low, high)` | value `i` as an `i64`, or an `Error` |

Values are bytes, copied exactly as they were given. A name that was not
declared reads as absent: `false`, `0`, or an error from the `i64` readers.

Numbers are an optional `+` or `-` and ASCII digits. Text that is not a
number is `InvalidNumber`; a number outside the range asked for, or outside
`i64`, is `OutOfRange`. Neither traps:

```cave
use flint::Spec

fn main() -> i32 {
    var spec = flint::new_spec("resize", "", "")
    flint::option_default(&mut spec, "width", 'w', "COLUMNS", "80", "Line width")

    var argv: [bytes] = seq_new()
    push(argv, std::bytes_from_str("--width=500"))
    match flint::parse(&spec, &argv) {
        Ok(outcome) => {
            match outcome {
                Matched(m) => {
                    match flint::value_i64(&m, "width", 20, 200) {
                        Ok(w) => { print(w) }
                        Err(e) => {
                            var msg: bytes = seq_new()
                            flint::render_error(&spec, &e, &mut msg)
                            let w = fs::write_all(1, &msg)
                        }
                    }
                }
                Help(command) => { }
                Version => { }
            }
        }
        Err(e) => { return flint::exit_status(&e) }
    }
    return 0
}
```

```text
resize: number "500" for --width is out of range (20 to 200)
```

`parse` takes the arguments as a `&[bytes]`, without the program name, so a
test can build any command line. `parse_process` collects the process's own
arguments with the built-in `args` module and calls `parse`.

## Subcommands

`command` starts a subcommand. Declarations before the first `command` call
belong to the root; declarations after a `command` call belong to that
command. The root's options are global: they are accepted before and after
the command name. A command's own options are accepted only after it.

```cave
use flint::Spec
use flint::Matches

fn spec() -> Spec {
    var s = flint::new_spec("tool", "A build tool.", "0.3.1")
    flint::counter(&mut s, "verbose", 'v', "More output")

    flint::command(&mut s, "build", "Compile the project")
    flint::flag(&mut s, "release", 'r', "Optimise")
    flint::option_default(&mut s, "jobs", 'j', "N", "4", "Parallel jobs")
    flint::positional(&mut s, "target", "What to build")

    flint::command(&mut s, "clean", "Remove build output")
    return s
}

fn build(m: &Matches) -> i32 {
    var out = std::bytes_from_str("building ")
    let has_target = flint::value(m, "target", &mut out)
    if flint::present(m, "release") {
        std::append_str(&mut out, " (release)")
    }
    std::append_str(&mut out, " with jobs=")
    let has_jobs = flint::value(m, "jobs", &mut out)
    std::append_str(&mut out, " verbosity=")
    std::append_i64_decimal(&mut out, flint::count(m, "verbose") as i64)
    push(out, '\n')
    let w = fs::write_all(1, &out)
    return 0
}

fn main() -> i32 {
    let s = spec()
    match flint::parse_process(&s) {
        Ok(outcome) => {
            match outcome {
                Matched(m) => {
                    if flint::command_is(&m, "build") {
                        return build(&m)
                    }
                    print("cleaning")
                    return 0
                }
                Help(command) => {
                    var out: bytes = seq_new()
                    flint::render_help(&s, command, &mut out)
                    let w = fs::write_all(1, &out)
                    return 0
                }
                Version => {
                    var out: bytes = seq_new()
                    flint::render_version(&s, &mut out)
                    let w = fs::write_all(1, &out)
                    return 0
                }
            }
        }
        Err(e) => {
            var msg: bytes = seq_new()
            flint::render_error(&s, &e, &mut msg)
            let w = fs::write_all(2, &msg)
            return flint::exit_status(&e)
        }
    }
}
```

```text
$ tool -v build --release x -v
building x (release) with jobs=4 verbosity=2
$ tool biuld x
tool: unknown command "biuld" (did you mean "build"?)
$ tool build --help
Usage: tool build [OPTIONS] <target>

Compile the project

Arguments:
  <target>  What to build

Options:
  -r, --release   Optimise
  -j, --jobs <N>  Parallel jobs [default: 4]
  -h, --help      Print help

Global options:
  -v, --verbose...  More output
  -V, --version     Print version
```

A program with commands needs one on the command line (`MissingCommand`
otherwise), and its root cannot have positionals. Two commands may use the
same option or positional name; a command may not reuse a name or a short
letter of the root. `command_index(&m)` gives the chosen command's number
(in declaration order, from 0), `command_is(&m, "build")` tests it by name,
and `command_name(&m, &mut out)` appends its name. `Outcome::Help(command)`
carries the same number, or -1 for the root, ready for `render_help`.

## Conventions

- `--name` is a long option and `-n` a short one. Long names are matched
  exactly: there are no abbreviations.
- Short options cluster: `-abc` is `-a -b -c`. The first option in a cluster
  that takes a value takes the rest of the argument, or the next argument
  when nothing is left: `-abo FILE` and `-aboFILE`. There is no `-o=FILE`
  form: that value is `=FILE`.
- A value given as its own argument must not look like an option, which
  means: at least two bytes, starting with `-`, and not a negative number.
  So `--name -x` is a `MissingValue` error, `--name=-x` and `-n-x` give `-x`,
  and `--name -` gives `-`. An empty argument is a value.
- `--name=` gives the empty value.
- A lone `-` is a positional.
- `--` ends option parsing: every later argument is a positional, even
  `--help` and another `--`.
- **Negative numbers.** An argument made of `-`, one or more ASCII digits,
  and optionally `.` and one or more digits (`-5`, `-0.25`) is a positional
  or an option's value, not a cluster of options. The exception is a
  program that declares a short option that is a digit (`-1`): there such
  an argument is a cluster, and `--` or `--name=-5` passes the number.
  Anything else starting with `-` (`-5x`, `-.5`, `-1e3`) is read as options.
- `--help` is always recognised, and `--version` when the spec has a
  version; neither name can be declared. `-h` and `-V` mean the same unless
  the spec declares that letter. The first of them met, reading left to
  right, decides the outcome, even when required arguments are missing; an
  error met before it is reported instead.
- Options and positionals may be mixed in any order.
- Arguments are bytes: nothing needs to be UTF-8, and an argument may be
  empty or very long.

## Errors

`parse` returns `Result<Outcome, Error>`. An `Error` is a struct with a
`kind` to match on and the details as fields:

| `kind` | When | Fields filled |
|---|---|---|
| `UnknownOption` | an option that was not declared | `name` as typed, `hint` |
| `MissingValue` | an option that takes a value had none | `name` |
| `UnexpectedValue` | `--flag=value` | `name`, `value` |
| `MissingOption` | a required option was left out | `name` |
| `MissingPositional` | a required positional was left out | `name` |
| `TooManyPositionals` | a positional nobody declared | `value` |
| `DuplicateOption` | an option that does not repeat, given twice | `name` |
| `InvalidNumber` | `value_i64`: not a number | `name`, `value` |
| `OutOfRange` | `value_i64`: outside the range, or outside `i64` | `name`, `value`, `low`, `high` |
| `UnknownCommand` | a command that was not declared | `name`, `hint` |
| `MissingCommand` | the program has commands and none was given | |
| `BadSpec(fault)` | the spec itself is wrong; see below | `name` |

`name` holds an option with its dashes (`--output`, `-o`) or a positional or
command name without decoration. `command` is the index of the command being
parsed, or -1. `hint` is the one declared long option (or command) within
two edits of what was typed (Levenshtein distance); it is empty when there
is none or more than one.

`render_error(&spec, &e, &mut out)` appends one line and a newline:

```text
tool: unknown option --verbos (did you mean --verbose?)
tool: option --output requires a value
tool: option --release does not take a value
tool: missing required option --to
tool: missing required argument <target>
tool: unexpected argument "extra"
tool: option --config given more than once
tool: invalid number "many" for --jobs
tool: number "99" for --jobs is out of range (1 to 64)
tool: unknown command "biuld" (did you mean "build"?)
tool: missing command
```

Bytes taken from the command line are made safe for a terminal: more than
64 bytes are cut and followed by `...`, control bytes are written as `\xHH`,
and bytes above 0x7f are too unless the part shown is valid UTF-8.

`exit_status(&e)` is 2 for all of these, and 70 for `BadSpec`.

### A wrong spec

The declaration functions never fail. `parse` checks the spec before it
reads any argument and reports the first fault as `BadSpec(fault)`, so a
mistake in the program shows on its first run and never traps. `validate`
runs the same check alone, which is useful in a test.

| `SpecFault` | Meaning |
|---|---|
| `EmptyName` | an empty program, option, positional, command or value name |
| `BadName` | a name with a byte other than a letter, digit, `-` or `_`, or starting with `-` |
| `BadShort` | a short option that is not printable ASCII, or is `-` or `=` |
| `ReservedName` | an option named `help` or `version` |
| `DuplicateName` | two options or positionals that can appear together share a name |
| `DuplicateShort` | the same, for a short letter |
| `DuplicateCommand` | two commands share a name |
| `RequiredAfterOptional` | a required positional after an optional one |
| `PositionalAfterRest` | a positional after a rest positional |
| `PositionalWithCommands` | positionals on the root of a program with commands |
| `UnknownName` | `value_i64` or `value_at_i64` was asked for an undeclared name |

## Help text

`render_help(&spec, command, &mut out)` appends the help for the root
(`command` -1) or for one command. It has a usage line, the description, and
the sections `Arguments`, `Commands`, `Options` and (for a command)
`Global options`, in declaration order. Help text is wrapped at 80 columns
between words and aligned in a column; an entry wider than 26 columns has its
help on the next line. Runs of spaces and newlines in help strings count as
one space. The text for a given spec is always the same, and the tests check
it byte for byte.

## API

Types: `Spec`, `Matches`, `Outcome` (`Matched(Matches)`, `Help(i32)`,
`Version`), `Error`, `ErrorKind`, `SpecFault`.

| Function | Does |
|---|---|
| `new_spec(name: &str, about: &str, version: &str) -> Spec` | A spec for a program. An empty `version` turns `--version` off. |
| `command(s: &mut Spec, name: &str, about: &str)` | Start a subcommand; later declarations belong to it. |
| `flag(s: &mut Spec, name: &str, short: u8, help: &str)` | Declare a flag. |
| `counter(s: &mut Spec, name: &str, short: u8, help: &str)` | Declare a flag meant to be repeated. |
| `option(s: &mut Spec, name: &str, short: u8, value_name: &str, help: &str)` | Declare an option with one value. |
| `option_default(s: &mut Spec, name: &str, short: u8, value_name: &str, fallback: &str, help: &str)` | Declare an option with a default value. |
| `option_required(s: &mut Spec, name: &str, short: u8, value_name: &str, help: &str)` | Declare an option that must be given. |
| `option_repeated(s: &mut Spec, name: &str, short: u8, value_name: &str, help: &str)` | Declare an option that collects every value. |
| `positional(s: &mut Spec, name: &str, help: &str)` | Declare a required positional. |
| `positional_optional(s: &mut Spec, name: &str, help: &str)` | Declare an optional positional. |
| `rest(s: &mut Spec, name: &str, help: &str)` | Declare a final positional taking all that remain. |
| `rest_required(s: &mut Spec, name: &str, help: &str)` | The same, needing at least one. |
| `validate(s: &Spec) -> Result<bool, Error>` | Check a spec; `Ok(true)` or a `BadSpec` error. |
| `parse(s: &Spec, argv: &[bytes]) -> Result<Outcome, Error>` | Parse arguments (without the program name). |
| `parse_process(s: &Spec) -> Result<Outcome, Error>` | Parse this process's arguments. |
| `present(m: &Matches, name: &str) -> bool` | Whether `name` was given. |
| `count(m: &Matches, name: &str) -> i32` | How many times `name` was given. |
| `value(m: &Matches, name: &str, out: &mut bytes) -> bool` | Append the value of `name`. |
| `value_i64(m: &Matches, name: &str, low: i64, high: i64) -> Result<i64, Error>` | The value as an integer in `low..high` inclusive. |
| `values_len(m: &Matches, name: &str) -> i32` | How many values `name` has. |
| `value_at(m: &Matches, name: &str, i: i32, out: &mut bytes) -> bool` | Append value `i` of `name`. |
| `value_at_i64(m: &Matches, name: &str, i: i32, low: i64, high: i64) -> Result<i64, Error>` | Value `i` as an integer in `low..high` inclusive. |
| `command_index(m: &Matches) -> i32` | The chosen command's index, or -1. |
| `command_is(m: &Matches, name: &str) -> bool` | Whether the chosen command is `name`. |
| `command_name(m: &Matches, out: &mut bytes) -> bool` | Append the chosen command's name. |
| `render_help(s: &Spec, command: i32, out: &mut bytes)` | Append the help text. |
| `render_version(s: &Spec, out: &mut bytes)` | Append `NAME VERSION` and a newline. |
| `render_error(s: &Spec, e: &Error, out: &mut bytes)` | Append a one-line message and a newline. |
| `exit_status(e: &Error) -> i32` | 2 for a command-line error, 70 for `BadSpec`. |

## Limits

- One level of subcommands. No option groups, no mutually exclusive
  options, no environment-variable fallbacks, no shell completion.
- Every option has a long name; there are no short-only options and no
  abbreviated long names.
- A flag has no negated form (`--no-colour` is a separate flag), and an
  option's value is never optional.
- A rest positional is always last: `cp SOURCE... DEST` cannot be declared.
- A program with commands always needs one; there is no default command.
- Values are read as bytes or as `i64`. There is no float or choice type;
  read the bytes and check them.
- Help text counts one column per UTF-8 character, so East Asian wide
  characters and combining marks misalign; the width is fixed at 80.
- Messages are in English.
- Cost: `parse` copies every argument once and looks each one up by a scan
  of the declarations, so it takes O(bytes + arguments x declarations);
  each accessor is one scan of the declarations; `validate` (which `parse`
  runs) is quadratic in the number of declarations.

## Examples

- `examples/greet`: flags, options with defaults, a repeated option and a
  range-checked number.
- `examples/num`: three subcommands (`sum`, `max`, `range`), global options
  and negative numbers as positionals.

```sh
quarry build --compiler /path/to/cave --manifest examples/num/quarry.manifest
examples/num/quarry-out range 1 10 --step 3
```

## Tests

```sh
cave test tests/flint_test.cave --dep flint=src
```

The tests cover every convention and every error above, including
arguments that are not UTF-8, empty arguments, arguments of 300,000 bytes
and the `i64` boundary values. `parse_process` is exercised by the examples,
not by the tests.

## License

MIT OR Apache-2.0.
