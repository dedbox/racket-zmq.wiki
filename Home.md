Welcome to the racket-zeromq wiki!

This project aims to provide a complete set of Racket FFI bindings for the ZeroMQ library.

# Design goals

- Keep the `zmq/unsafe` module faithful to the C library's interface
- Expose idiomatic Racket in the `zmq` module

# C FFI conventions

- Use `_box ...` instead of `_ptr io ...` for two-way arguments of primitive types.
- Keep non-`cstruct`s out of `zmq/unsafe`
- Remove `ZMQ_` prefix from constants
- Keep `zmq_` prefix for function names