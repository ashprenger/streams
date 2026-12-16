# ashprenger/streams

Header-only asynchronous TCP/TLS stream over Boost.Asio and OpenSSL:

- `ashprenger::streams::tcp_stream` — TCP/TLS client stream with Happy Eyeballs, STARTTLS, certificate checks
  (system store, CRL, CRL Distribution Points, OCSP, pinning, fingerprints) and channel bindings
- `ashprenger::streams::proxy_options` / `async_connect_proxy` — SOCKS5 and HTTP CONNECT proxies

## Dependencies

Boost.Asio and OpenSSL (on macOS also Security and CoreFoundation frameworks, on Windows crypt32).

## CMake

```cmake
find_package(ashprenger-streams 0.1 CONFIG REQUIRED)
target_link_libraries(app PRIVATE ashprenger::streams)
```

## Build and test

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

## Documentation

- [tcp_stream.md](docs/tcp_stream.md)

## License

MIT — see [LICENSE](LICENSE).

## Author

Alexander Shprenger <alexander@shprenger.com>
