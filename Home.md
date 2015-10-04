Welcome to the racket-zeromq wiki!

This project aims to provide a complete set of Racket FFI bindings for the ZeroMQ library.

# Design goals

- Keep the `zmq/unsafe` module faithful to the C library's interface
- Expose idiomatic Racket in the `zmq` module

# FFI conventions

- Use `_box ...` instead of `_ptr io ...` for two-way arguments exposed to the caller
- Keep Racket `struct`s out of `zmq/unsafe`
- Remove `ZMQ_` prefix from constants
- Keep `zmq_` prefix for function names

# Racket conventions (internal)

- Use macros to make code easier to read
- Do not use macros to make code easier to write