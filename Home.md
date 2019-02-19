Zap is a light weight serverless programming platform designed mainly for IoT applications.

Zap functions are currently written in C++, but any language can be used with proper C++ support code.

A simple zap function:
```cpp
// demo.cpp
void log(std::string arg, zap::call_info& ci)
{
    ci.log->info("log called with {}", arg);
}

ZAP(&log);
```

`ZAP` is an implementation defined macro that handles registering a handler or a collection of handlers with the implementation.

## The dynamic implementation

Zap currently supports a dynamic implementation that can load functions dynamically at runtime and call them. In this implementation, functions are compiled to a shared library.

This implementation supports function namespacing and default functions.

## Lightweight

Zap is implemented to be able to work _on microcontrollers_. So the basic abstractions are extremely efficient, and can be made 0 overhead.

To this end, the `zap::registry` class, that is used by the clients to describe functions, is implemented in a manner that maintains the type information in compile time. This allows a zap implementation to directly invoke, or even inline, functions that are in the same program.