# Changelog

## 0.1.0

First version.

- Declaring a command line: `new_spec`, `flag`, `counter`, `option`,
  `option_default`, `option_required`, `option_repeated`, `positional`,
  `positional_optional`, `rest`, `rest_required`, and `command` for one
  level of subcommands with global options.
- Parsing: `parse` over an explicit argument list and `parse_process` over
  the process's own; short clusters, `--name=value`, attached short values,
  `--`, a lone `-`, negative numbers, automatic `--help` and `--version`.
- Reading results: `present`, `count`, `value`, `value_i64`, `values_len`,
  `value_at`, `value_at_i64`, `command_index`, `command_is`, `command_name`.
- Errors: a typed `Error` with suggestions for misspelt options and
  commands, `render_error`, `exit_status`, and `validate` for the spec.
- Help text: `render_help` and `render_version`.
- Examples: `greet`, `num`.
