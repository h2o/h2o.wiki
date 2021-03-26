## The C flavor

H2O is built on a multitude of platforms: \*BSD, Mac OS, Solaris and Linux.

The header files are written to be compatible with C90 and C++03. The source files use a limited set of C99 that are known to work across multiple platforms; see [PR #2188](https://github.com/h2o/h2o/pull/2188). GNU extensions are avoided.

PRs are automatically built in [Travis](https://travis-ci.com/h2o/h2o), and a test suite is run over the code. When possible, please add test coverage to the code that you're submitting.

While h2o itself as well as quicly cannot be used on Windows, there are users using picotls on Windows. That imposes us additional restrictions specifically for picotls; as an example, compound literals must have at least one argument (see https://github.com/h2o/picotls/pull/349).

## Formatting

H2O uses [`clang-format`](https://clang.llvm.org/docs/ClangFormat.html) in order to maintain a uniform coding style on the code base, running the tool before submitting might make the review process smoother. The formatting command can be invoked over all the repository by the following command: `make -f misc/regen.mk clang-format-all`.

To summarize, the coding style resembles the Linux kernel's with the difference that it uses 4 spaces rather than one tab for indentation.

Here's a `.vimrc` snippet that would use this style:

```vim
set tabstop=4
set shiftwidth=4
set softtabstop=4
set expandtab
```

A simple `if` clause is not required to be accompanied by a block.

```c
/* this is ok */
if (...)
   return 0;

/* but if-else should use blocks */
if (...) {
    return 0;
} else {
    return 1;
}
```

### Order of Include Files

The order of include files should follow that defined in https://www.freebsd.org/cgi/man.cgi?query=style&sektion=9. Blank lines between the groups of header files are not needed.

## Naming

### Structs

Structs are prefixed with `st_` and suffixed with `_t`. Structs that are
found in public headers are typedef'ed and prefixed with `h2o_`, and
suffixed with `_t`:

```c
/* public struct */
typedef struct st_h2o_conn_t h2o_conn_t;

struct st_h2o_conn_t {
....
};

/* private struct */
struct st_on_client_hello_ptls_t {
...
};
```

### Functions

As with structs, publicly visible functions are prefixed with `h2o_`, such as `h2o_process_request`, whereas private functions don't use one: `get_ocsp_response`.

### Typedefs

Public types (i.e. the types defined in the header files exposed to applications) should be typedef-ed (see the example above). Private types (i.e. the types being used internally, most oftenly defined within the source file) need not be.

### Goto labels

Goto labels use upper case, and are indented with the matching code:

```c
void fn(const char *err)
{
    if (global) {
        if (err == NULL)
            goto Ok;

    Ok:
        this_is_ok();
    }
}
```

## Types

### Boolean

`int` is used to represent a boolean value.
When declaring a boolean field within a struct or a union, a 1-bit bitfield of any unsigned type (e.g., `uint16_t b : 1;`) can be used.

Zero (false) and one (true) should be used throughout the code when dealing with boolean values.

### If

Condition of a if or a while statement must be boolean (i.e. same as Java).

```c
/* ok */
if (bool_val) {
    ...
}

/* ok */
if (ptr != NULL) {
    ...
}

/* not ok */
if (ptr) {
    ...
}
```

## Conditional compilation

The preprocessor definitions set by H2O should always accompany a value, so that it can be tested using `#if` rather than `#ifdef`.

```c
/* ok */
#define H2O_USE_FOO 1
#if H2O_USE_FOO
  ...
#endif

/* not ok */
#define H2O_USE_FOO
#ifdef H2O_USE_FOO
  ...
#endif
```

## Context passing and subclassing

### Subclassing

The H2O code base tends to use subclassing in order to pass contextual
information. For example, both `h2o_http2_conn_t` and `struct
st_h2o_http1_conn_t` are subclasses of `h2o_conn_t`. They do so by
defining a `super` member of the struct of type `h2o_conn_t`, and
returning that outside their respective modules. The struct is then cast
back to the specilized subclasses when returning to their modules.

This is in turn used so that both the HTTP/1 and HTTP/2 connections are
able to expose a common interface for `get_sockname`, for example:

```c
/* http2 */
static socklen_t get_sockname(h2o_conn_t *_conn, struct sockaddr *sa)
{
    h2o_http2_conn_t *conn = (void *)_conn;
    ...
}

/* http1 */
static socklen_t get_sockname(h2o_conn_t *_conn, struct sockaddr *sa)
{
    struct st_h2o_http1_conn_t *conn = (void *)_conn;
    ...
}
```

This way upper layers can act on an `h2o_conn_t` without exposing the
details of `h2o_http2_conn_t` or `struct st_h2o_http1_conn_t`.

### Context passing using struct member offsets

Another technique commonly used in the H2O code base is offset
calculations. This allows to better performance and reduced public interfaces, while
still being able to pass objects of different types. H2O
uses the `H2O_STRUCT_FROM_MEMBER` macro (which in turn uses
[`offsetof`](https://en.wikipedia.org/wiki/Offsetof)) in order to
compute the offset of a member in a struct. This way, given a pointer to
a member, we can obtain a pointer to the enclosing struct.

Linked lists (`h2o_linklist_t`) and timers (`h2o_timeout_t`)
are typical users of the technique.

Here's an example demonstrating how to pass context alongside a timer pointer:
```c
struct st_mycontext_t {
  int nr_timer_hits;
  h2o_timeout_t timer;
};

void timer(h2o_timer_wheel_entry_t *t)
{
    struct st_mycontext_t *mc = H2O_STRUCT_FROM_MEMBER(struct st_mycontext_t, timer, t);
    mc->nr_timer_hits++;
}

void f(struct st_mycontext_t *mc)
{
    mc->timer.cb = timer;
    mc->nr_timer_hits = 0;
    h2o_timeout_link(loop, io_timeout, &mc->timer);
}
```