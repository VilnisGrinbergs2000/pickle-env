# pickle-env

`.env` file loading and parsing for [PickleScript](https://picklescript.dpdns.org).
The parser is small, deterministic, and treats file contents as data. Nothing is
evaluated or executed.

- **Package:** `vilnisgrinbergs2000/pickle-env`
- **Version:** 0.1.0
- **License:** MIT

## Install

```sh
pklc add vilnisgrinbergs2000/pickle-env
```

## Quick start

```pickle
import { load } from pickle_env

fn main() {
    let env = load(".env")
    println(env.getOr("DATABASE_URL", ""))
    println(env.getOr("PORT", "8080"))
}
```

## Format

```dotenv
# comments and blank lines are ignored
NAME=Ada
export PORT=8080

SINGLE='literal $value and # hash'
DOUBLE="line one\nline two"
PLAIN=value # trailing comment
BARE=value#not-a-comment
```

The rules are pretty close to what other dotenv tools do:

- `KEY=value`, with an optional `export ` prefix.
- Keys start with a letter or `_` and contain letters, digits, and `_`.
- A `#` starts a comment only at the start of a line or after whitespace.
- Single quotes are literal.
- Double quotes support `\n`, `\r`, `\t`, `\\`, `\"`, and `` \` ``.
- An unknown escape in double quotes is kept as written instead of being
  dropped.
- A missing final newline is fine.
- Duplicate keys: the last value wins.
- NUL bytes are rejected.
- Unquoted values are trimmed at the end. Quoted values are taken verbatim.

## API

### `Env`

| Member | Result |
| --- | --- |
| `Env.load(path: string) -> Env` | Read and parse a file. Throws when the file is missing or malformed. |
| `Env.loadOptional(path: string) -> Env` | Empty `Env` when the file is missing. Parse errors still throw. |
| `Env.parse(text: string) -> Env` | Parse text. |
| `has(key: string) -> bool` | Whether a key exists. |
| `get(key: string) -> string?` | The value, or `none`. |
| `getOr(key: string, fallback: string) -> string` | The value, or a fallback. |
| `set(key: string, value: string)` | Add or replace a key. |
| `remove(key: string) -> bool` | Remove a key. Returns `true` when it existed. |
| `keys() -> List<string>` | Keys in hash-map order. |
| `toMap() -> Map<string, string>` | A copy as a plain map. |
| `len() -> int` | Number of entries. |

### Functions

| Function | Result |
| --- | --- |
| `load(path: string) -> Env` | Shorthand for `Env.load`. |
| `parse(text: string) -> Env` | Shorthand for `Env.parse`. |

## Process environment

PickleScript 0.2.0 does not expose a process-environment getter, so this package
cannot read or change the environment of the running process. It sticks to the
portable part: `.env` files. If the standard library grows an environment API, a
`fromProcess()` helper can be added without touching the parser.

## Security

- The file is never executed. There is no shell, no interpolation, and no
  variable expansion, so `$HOME` and `${NAME}` stay literal.
- NUL bytes are rejected, so a value cannot truncate a later C string.
- Parse errors report a line number and never echo other values from the file.
- `loadOptional` only hides a missing file. Malformed content still throws, so a
  typo cannot quietly turn into an empty configuration.

Secrets in `.env` files are plain text. Keep the file out of version control and
lock down its permissions.

## Testing

```sh
pklc test
```

## License

MIT. See [LICENSE](LICENSE).
