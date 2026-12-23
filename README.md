# Ghoti.io Defiant Test

Checks that Defiant keeps its promises, such as never showing one site's data to
another. Defiant is a framework for websites and applications you run on your own
server.

Most of this repository is tests of the other Defiant libraries. The library
itself is two small functions you can use in tests of your own. It is written in
C17, works from C++, and is part of the
[Ghoti.io suite](https://github.com/Ghoti-io/suite).

> **Early development.** Do not use Defiant for anything real yet. Its API and
> the way it stores data can still change.

## A first look

Row numbers from the database should never reach a visitor. This program,
`check.c`, looks for them in two pages:

```c
#include <ghoti.io/defiant-test/defiant-test.h>
#include <stdio.h>
#include <string.h>

int main(void) {
  const char * good = "<a href=\"/post/hello-world\">Hello</a>";
  const char * bad = "<a href=\"/post/17\">Hello</a>";

  // The last two arguments are an error message to check as well.
  printf("%d\n", gdeftest_response_has_internal_id(good, strlen(good), NULL, 0));
  printf("%d\n", gdeftest_response_has_internal_id(bad, strlen(bad), NULL, 0));
  return 0;
}
```

It prints `0` for the good page and `1` for the bad one.

## How the Defiant libraries fit together

Defiant is a self-hosted framework: software for building websites and
applications that you run on your own server. It looks after accounts,
permissions, content with its full history, page templates and add-on modules.
One installation can hold several separate sites, and keeps their data apart. The
web is its first front end.

It is split into libraries, each building on the ones below it:

| If you want to... | Start with |
| --- | --- |
| Run a Defiant site, or see what it does | [Defiant Web](https://github.com/Ghoti-io/defiant-web) |
| Work with accounts, permissions, content and templates from C | [Defiant Core](https://github.com/Ghoti-io/defiant-core) |
| Store content with its history, without the rest of the framework | [Defiant Storage](https://github.com/Ghoti-io/defiant-storage), plus one of the next three |
| ...in memory, for tests | [Defiant Storage Memory](https://github.com/Ghoti-io/defiant-storage-memory) |
| ...in SQLite files | [Defiant Storage SQLite](https://github.com/Ghoti-io/defiant-storage-sqlite) |
| ...in PostgreSQL | [Defiant Storage Postgres](https://github.com/Ghoti-io/defiant-storage-postgres) |
| Add support for another SQL database | [Defiant Storage SQL](https://github.com/Ghoti-io/defiant-storage-sql) |
| Check that a page does not reveal internal ids | [Defiant Test](https://github.com/Ghoti-io/defiant-test) |

[Vendor SQLite](https://github.com/Ghoti-io/vendor-sqlite) is SQLite itself, packaged to build with the
rest. If you are new here, start with Defiant Web.

## Get it

Defiant Test comes with the Ghoti.io suite. Follow the
[suite's instructions](https://github.com/Ghoti-io/suite) to build and install
the libraries, then compile your program with:

```bash
cc -o check check.c $(pkg-config --cflags --libs ghoti.io-defiant-test-0)
```

The suite's "Use a library in your program" section covers the setup this
command needs.

## What's in the box

Both functions are in [`lint.h`](include/ghoti.io/defiant-test/lint.h):

| I want to... | Function |
| --- | --- |
| Find a bare number in a page or an error message | `gdeftest_response_has_internal_id()` |
| Find a line of source marked as risky but not as reviewed | `gdeftest_lint()` |

The tests in [`tests/`](tests) check that:

- one site cannot read another site's data
- nothing gets around the permission checks
- a person who was erased stays erased after a backup is restored
- a backup moves from memory to SQLite and back unchanged
- a damaged or hostile backup is refused
- the source of the main Defiant libraries passes `gdeftest_lint()`

## Good to know

- **Any whole number standing alone counts as an internal id**, a year or a price
  included. Test with pages that have none.
- **The lint looks for five words, and does not understand code.** A line with
  one of them fails unless it also says `unsafe`, as the next line does:
  `unescaped-output`, `unfiltered-read`, `string-query`, `unsigned-form`, `direct-storage` (`unsafe`).
- **The lint stops at the first problem.** It gives you the line, counting from 1,
  and which of the five words it found.

## Platforms and status

Defiant Test has not had its first release, so its API can still change.

| Platform | State |
| --- | --- |
| Linux | The main platform |
| Windows | Cross-built with MinGW and tested under Wine, not on Windows itself |
| macOS | Not tested |

## Working on Defiant Test

It needs [Defiant Core](https://github.com/Ghoti-io/defiant-core) and
[Defiant Storage](https://github.com/Ghoti-io/defiant-storage). The tests also use the memory and
SQLite storage libraries and [Archive](https://github.com/Ghoti-io/archive) (to build broken
backups). The suite installs them for you. The
tests also need [GoogleTest](https://github.com/google/googletest).

From the directory that holds `suite/` and `libs/`, after a local install:

```bash
export PKG_CONFIG_PATH="$PWD/.local/share/pkgconfig"
make -C libs/defiant-test test PREFIX="$PWD/.local"
```

| Command | What it does |
| --- | --- |
| `make test` | Runs the tests and the other checks |
| `make check-gates` | Plants mistakes and checks that the tests catch them |
| `make check-lint` | Runs the lint over the source of the main Defiant libraries |
| `make test-asan` | Runs the tests with memory and undefined-behavior checks |
| `make test-valgrind` | Runs the tests under Valgrind (Linux only) |
| `make docs` | Builds the reference manual |

## License

LGPL-3.0-only. See [COPYING.LESSER](COPYING.LESSER), and [COPYING](COPYING) for
the GPL text it builds on.

Contributions are not being accepted at this time.
[CONTRIBUTING.md](CONTRIBUTING.md) says what helps instead.
