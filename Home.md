Welcome to the racket-zeromq wiki!

This project aims to provide a complete set of Racket bindings for the ZeroMQ library.

# Current Status

Most of the ZeroMQ API has been implemented as FFI bindings in Racket. The library should get along well with Racket threads because the `zmq_poll` function (provided as a C extension) enables `sync`ing on sockets without deadlocking Racket or forking processes.

There are a few hundred unit tests, but testing is far from comprehensive. Additionally, there are no docs and practically zero input validation beyond the contracts provided automatically by the FFI definitions.

# Design goals

- Correctness > Efficiency > Simplicity
- Keep the `zmq/unsafe` module faithful to the C library's interface
- Expose idiomatic Racket in the `zmq` module

# FFI conventions

- Use `_box ...` instead of `_ptr io ...` for two-way arguments exposed to the caller
- Keep Racket `struct`s out of `zmq/unsafe`
- Remove `ZMQ_` prefix from constants
- Keep `zmq_` prefix for function names
- Remove `zmq_` prefix for structure names

# Racket conventions (internal)

- Use macros to make code easier to read
- Do not use macros to make code easier to write