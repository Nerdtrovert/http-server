# Mini HTTP Server

A small, hand-built C HTTP server for exploring POSIX networking and I/O multiplexing. The current implementation serves files from `www/` using a single-process `poll()` event loop. This is an evolving systems-programming project, not a production web server.

## Overview

The server accepts IPv4 TCP connections on port `8080`, reads one HTTP request per connection, and serves a requested static file. It demonstrates socket setup, file-descriptor management, nonblocking client sockets, request-line parsing, partial network writes, and event-driven connection handling without an HTTP framework.

## Current implementation

- IPv4 TCP listener bound to `INADDR_ANY` on port `8080`, with a listen backlog of 10.
- One process and one `poll()` loop monitor the listening socket and client sockets.
- Accepted client sockets are set to nonblocking mode with `fcntl()`. The listening socket remains blocking.
- Requests are considered complete when `\r\n\r\n` is found. The request line must use single spaces and the exact `HTTP/1.1` version.
- `GET` and `HEAD` are supported. Other methods receive `405 Method Not Allowed`.
- `/` maps to `www/index.html`; other paths are prefixed with `www/`.
- Known file extensions map to a small MIME-type table; unknown extensions use `application/octet-stream`.
- Response headers are sent with partial-write tracking. `GET` bodies are read and sent in 4 KiB chunks. `HEAD` sends the file headers without a body.
- Connections close after the response; persistent connections are not implemented.

## Architecture

`src/main.c` owns the event loop and per-client state. `src/server.c` creates the listener and accepts connections. `src/http.c` finds the end of the headers, parses the request line, opens the requested file, and prepares the response. `src/file.c` maps request paths into `www/` and chooses a MIME type. The declarations and `Client` state are in `include/`.

The poll descriptor array and client-state array are fixed at `FD_SETSIZE` entries. The application stores each client's state at an index equal to its file descriptor. This is a fixed-capacity design, not a dynamically growing connection table.

## Request lifecycle

1. `server_create()` creates an `AF_INET`/`SOCK_STREAM` socket, binds it to port `8080`, and calls `listen()`.
2. `poll()` reports listener readability; `server_accept()` accepts one connection. The accepted descriptor is made nonblocking and added to the poll array.
3. On client readability, `recv()` appends bytes to that client's 4096-byte buffer. The loop waits for the `\r\n\r\n` header terminator.
4. `http_process_request()` parses the request line, checks the method and version, maps the path, and opens and stats a regular file. It prepares either a response header or one of the fixed error responses.
5. The client is switched to `POLLOUT`. The event loop sends the response and, for `GET`, reads and sends file data in 4096-byte chunks while tracking progress.
6. After the response has been sent, the client and any open file descriptor are closed.

Regular-file reads and the listening socket's `accept()` are blocking operations. Only accepted client sockets are explicitly made nonblocking.

## Networking and operating-system concepts

The implementation uses POSIX sockets (`socket`, `bind`, `listen`, `accept`, `recv`, `send`, and `close`), file descriptors, `fcntl(O_NONBLOCK)`, and `poll()` readiness notifications. TCP is a byte stream, so the server keeps per-connection state for received request bytes and partially sent response bytes. It handles multiple clients in one process, but does not use threads or worker processes. Static files are read with ordinary `read()` calls; file I/O is not multiplexed by `poll()`.

## Repository structure

```text
.
├── Makefile
├── README.md
├── include/
│   ├── client.h              # Per-client buffers and transfer state
│   ├── file.h                # File-path and MIME declarations
│   ├── http.h                # HTTP processing declarations
│   └── server.h              # Listener declarations
├── main(Select).c            # Earlier select()-based implementation
├── src/
│   ├── file.c
│   ├── http.c
│   ├── main.c                # Current poll()-based entry point
│   └── server.c
├── v3.md
├── v4.md
├── v5.md
└── www/                      # Static files served by the current server
```

`main(Select).c` is a separate earlier implementation and is not included in the default build. The `test/` directory is currently empty.

## Requirements

- A C compiler available as `cc`.
- `make`.
- A POSIX environment providing IPv4 sockets, `poll()`, and the other POSIX interfaces used by the source.
- `curl` for the manual examples below.

There are no third-party library dependencies.

## Build

From the repository root:

```sh
make
```

This compiles the four files under `src/` with C11 and common warning flags, placing object files and the executable in `build/`. To remove only these generated build outputs:

```sh
make clean
```

## Run

Run from the repository root so the relative `www/` paths resolve:

```sh
./build/mini_http
```

The server prints `Server listening on port 8080` and listens on all IPv4 interfaces. Stop it with `Ctrl-C`. Port selection is currently fixed in `src/main.c`.

## Usage and manual checks

With the server running, use another terminal:

```sh
curl -i http://127.0.0.1:8080/
curl -I http://127.0.0.1:8080/
curl -i http://127.0.0.1:8080/hello.html
curl --ignore-content-length -i http://127.0.0.1:8080/does-not-exist
curl --ignore-content-length -i -X POST http://127.0.0.1:8080/
```

The first request returns `200 OK`, the HEAD request returns the same resource headers without a body, the missing path returns `404 Not Found`, and the unsupported method returns `405 Method Not Allowed`. The root resource is the 281-byte `www/index.html`; its response includes `Content-Length: 281`, `Content-Type: text/html`, and `Connection: close`.

Example `GET /` response (the body shown is the start of `www/index.html`):

```http
HTTP/1.1 200 OK
Content-Length: 281
Content-Type: text/html
Connection: close

<!DOCTYPE html>
<html>
...
```

For `HEAD /`, the same status and headers are returned, but no body follows the blank line.

There is no automated test suite. These `curl` commands are manual smoke checks; run them against the built server to inspect status lines, headers, and bodies. Raw HTTP/1.1 requests can also be sent with a TCP client, provided the request line and header terminator use CRLF:

```text
GET / HTTP/1.1\r\n
Host: localhost\r\n
\r\n
```

## Limitations and follow-up correctness work

- The request buffer is 4096 bytes. Request headers are only scanned for their terminator; header fields and request bodies are not otherwise parsed or processed.
- The parser accepts only the exact HTTP/1.1 request-line version and the `GET` and `HEAD` methods. Query strings are not separated from paths.
- Connections close after one response. There is no keep-alive, TLS, configurable port, timeout, or graceful signal-driven shutdown.
- The poll and client arrays have fixed `FD_SETSIZE` capacity. Client state is indexed by descriptor, but the accept path does not check that the descriptor value is below `FD_SETSIZE`.
- Error responses use hard-coded `Content-Length` values that may exceed their literal body lengths.
- `SIGPIPE` is not handled; a write to a disconnected peer may terminate the process on platforms with the default signal disposition.
- Path handling is lexical: URL percent-encoding is not decoded, and opening a symlink under `www/` follows that symlink. The current path check should not be treated as a complete filesystem containment boundary.
- File reads are synchronous in the event loop, and the listener's `accept()` call is blocking.
- The MIME table covers only HTML, CSS, JavaScript, PNG, JPEG, and plain text extensions; other files receive `application/octet-stream`.

These are documented for follow-up engineering work, not changed as part of this cleanup.

## Development history

The repository preserves notes and source from earlier iterations. `main(Select).c` provides a concrete earlier `select()`-based event loop, also described in `v4.md`. The active `src/main.c` uses `poll()` and corresponds to the current implementation discussed in `v5.md`; the progression illustrates a change in I/O-multiplexing API while retaining the single-process event-loop approach.

`v3.md` documents a fork-based iteration, but the current source tree does not contain that implementation. Treat it as historical documentation, not a description of the current server. Later V6–V9 material in the previous README was roadmap-style text and is not presented here as implemented functionality.
