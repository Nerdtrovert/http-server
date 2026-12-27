# Mini HTTP Server in C

I built this project to understand how a web server works below the level of an HTTP library.

It starts from POSIX networking primitives and gradually moves from a process-per-client design to a single-process event loop. The project is primarily a **systems programming learning journey**: socket APIs, process lifecycle, file descriptors, I/O multiplexing, partial reads/writes, HTTP parsing, and static file serving.

> This is an educational server, not a replacement for Nginx, Apache, or a production HTTP framework.

## Why I Built It

The goal was not simply to serve an HTML page. It was to understand the work a server performs on every request:

1. Create and configure a listening socket.
2. Accept a TCP connection.
3. Read and identify a complete HTTP request.
4. Parse the request line safely.
5. Map the URL to a local file.
6. Build the HTTP response.
7. Send headers and a file body without assuming each `send()` succeeds completely.

Along the way, each stage exposed a different systems problem and led to a new implementation approach.

## Learning Stages

| Stage | Model | Main lesson |
|---|---|---|
| Stage 1 | Multi-process server | TCP concurrency with `fork()` and child-process isolation |
| Stage 2 | `select()` event loop | Non-blocking sockets and a persistent client state machine |
| Stage 3 | `poll()` event loop | Descriptor arrays, readiness flags, and lower-cost descriptor management |
| Stage 4 | Parser hardening | Strict request-line validation and overflow-safe parsing |
| Stage 5 | Current implementation | `poll()`-based static server with partial I/O handling |

The repository preserves the important concepts in [`v3.md`](v3.md), [`v4.md`](v4.md), [`v5.md`](v5.md), and [`QnA.md`](QnA.md).

---

### Stage 1: Process-Based Concurrency

The first concurrency model used `fork()`:

- The parent process accepts connections.
- Each child process handles one client.
- The parent closes its copy of the client descriptor.
- The child closes its copy of the listening descriptor.
- `SIGCHLD` and `waitpid()` prevent terminated children from becoming zombies.

```text
Client
  |
  v
accept() --> fork()
               |-- Parent: continue listening
               `-- Child: handle request and exit
```

This stage demonstrated strong fault isolation and made the request lifecycle easy to follow. It also showed the cost of process creation and the danger of leaking file descriptors after `fork()`.

Read more: [`v3.md`](v3.md)

### Stage 2: `select()` and a Single-Process Event Loop

The next stage moved away from one process per client:

- Client sockets became non-blocking.
- `select()` watched for read and write readiness.
- Each client retained state in a `Client` structure.
- The server changed a connection from reading to writing after the headers arrived.
- Partial `send()` operations required the file offset to be adjusted.

The event loop was deliberately explicit:

```text
Listening socket readable
        |
        v
Accept and add client
        |
        v
Client readable --> receive request headers
        |
        v
Headers complete --> switch to POLLOUT/write mode
        |
        v
Send response and file data --> close client
```

This stage introduced the core concurrency pattern used by the current server. It also revealed `select()` limitations: fixed `fd_set` storage, copying descriptor sets on every call, and linear scanning.

Read more: [`v4.md`](v4.md)

### Stage 3: Moving to `poll()`

The current implementation uses `poll()` instead of `select()`.

- The server maintains an array of `struct pollfd`.
- `POLLIN` represents waiting for request bytes.
- `POLLOUT` represents waiting until the socket can receive response bytes.
- `revents` reports the events returned by the kernel.
- Closing a connection swaps it with the final active entry for $O(1)$ array compaction.

`poll()` removes the `fd_set` bitmask restriction and is simpler to update, but it is still a linear API: the application and kernel inspect the descriptor array for readiness.

Read more: [`v5.md`](v5.md)

### Stage 4: Making the HTTP Parser Strict

The parser work came from a concrete set of bugs:

- A long token could overflow its destination buffer.
- Multiple spaces were being accepted where HTTP syntax required one.
- An incomplete request-line terminator could be processed incorrectly.
- Partial network writes could lose tracking progress.

The fix was to validate the request explicitly instead of relying on permissive string utilities:

- Method, path, and version are copied with destination limits.
- Exactly one space separates the method and path.
- Exactly one space separates the path and version.
- The version must be exactly `HTTP/1.1`.
- The request line must end in `\r\n`.
- The complete request headers must end in `\r\n\r\n`.

The server then builds each 200 or error response in a bounded buffer and tracks how much has been sent.

Review the parser findings: [`QnA.md`](QnA.md)

---

## Current Architecture

```text
src/main.c
  |-- poll() event loop
  |-- non-blocking client sockets
  `-- per-file-descriptor Client state

src/server.c
  |-- IPv4 listener
  |-- bind() and listen()
  `-- accept()

src/http.c
  |-- header terminator detection
  |-- strict request-line parsing
  |-- GET / HEAD handling
  `-- fixed HTTP responses

src/file.c
  |-- URL path to www/ mapping
  `-- MIME type lookup

include/
  `-- listener, HTTP, file, and client state declarations
```

### Request Lifecycle

1. `server_create()` creates an IPv4 TCP socket and listens on port `8080`.
2. `poll()` waits for the listening socket or a client socket to become ready.
3. `server_accept()` accepts a connection and makes the client socket non-blocking.
4. The server stores per-client request and response state in `Client`.
5. `recv()` reads the request until `\r\n\r\n` is found.
6. `http_process_request()` validates the request and opens a regular file when possible.
7. The client changes from `POLLIN` to `POLLOUT`.
8. The server sends response headers and streams file content in 4 KiB chunks.
9. The client descriptor and any open file descriptor are closed.

## Features

- IPv4 TCP listener on port `8080`
- Single-process `poll()` event loop
- Non-blocking client sockets
- Per-client state indexed by file descriptor
- `GET` and `HEAD`
- Static files from `www/`
- `/` mapped to `www/index.html`
- HTML, CSS, JavaScript, image, text, and binary MIME types
- `400`, `403`, `404`, `405`, and `500` responses
- Partial send tracking and 4 KiB file streaming
- $O(1)$ unordered connection-slot removal

## Repository Structure

```text
.
├── README.md
├── v3.md                     # Fork-based learning stage
├── v4.md                     # select() learning stage
├── v5.md                     # poll() learning stage
├── QnA.md                    # Parser findings and design decisions
├── Makefile
├── main(Select).c            # Earlier select() implementation
├── include/
│   ├── client.h
│   ├── file.h
│   ├── http.h
│   └── server.h
├── src/
│   ├── file.c
│   ├── http.c
│   ├── main.c                # Current poll() implementation
│   └── server.c
└── www/
    ├── index.html
    ├── hello.html
    ├── style.css
    └── large.txt
```

The default build uses `src/main.c`. `main(Select).c` is preserved as an earlier implementation and is not compiled by the Makefile.

## Requirements

- `cc` with C11 support
- `make`
- A POSIX environment with IPv4 sockets and `poll()`
- `curl` for manual testing

No third-party runtime libraries are used.

## Build and Run

From the repository root:

```sh
make
./build/mini_http
```

The server prints:

```text
Server listening on port 8080
```

Run it from the repository root because file paths are relative to `www/`. Stop it with `Ctrl-C`.

Clean the build directory with:

```sh
make clean
```

## Manual Tests

Open another terminal and run:

```sh
# Return the index page
curl -i http://127.0.0.1:8080/

# Return headers only
curl -I http://127.0.0.1:8080/

# Return a static HTML page
curl -i http://127.0.0.1:8080/hello.html

# Missing file
curl -i http://127.0.0.1:8080/does-not-exist

# Unsupported method
curl -i -X POST http://127.0.0.1:8080/
```

Expected status codes:

| Request | Status |
|---|---|
| `/` | `200 OK` |
| `HEAD /` | `200 OK`, with no body |
| Missing file | `404 Not Found` |
| Unsupported method | `405 Method Not Allowed` |

A raw HTTP/1.1 request can also be sent as:

```text
GET / HTTP/1.1\r\n
Host: localhost\r\n
\r\n
```

## What I Learned

The project made several low-level ideas concrete:

- `fork()` is correct but expensive for a large number of concurrent clients.
- Non-blocking calls require application-owned state and careful `EAGAIN` handling.
- A TCP connection is a byte stream, not a series of complete HTTP messages.
- `recv()` and `send()` may transfer only part of the requested data.
- `select()` and `poll()` solve readiness notification differently.
- `poll()` removes `fd_set` limits but does not eliminate linear scanning.
- HTTP parsing is a security-sensitive problem, even for a static server.
- A small server is not complete just because it can serve `index.html`.

## Limitations and Next Steps

These are real next-learning stages, not hidden features:

- Add keep-alive and connection timeouts.
- Handle `SIGPIPE`.
- Reject request headers that exceed the 4 KiB request buffer.
- Move to dynamically allocated poll-state storage.
- Add query-string and URL-percent-decoding support.
- Add robust path traversal and symlink containment checks.
- Implement a safer body/response ownership model.
- Add Linux `epoll` or macOS `kqueue` for kernel-maintained ready lists.
- Use asynchronous file I/O for true non-blocking disk reads.
- Add an automated HTTP test suite and stress test.

## Interview Concepts Covered

- POSIX sockets: `socket`, `bind`, `listen`, `accept`
- Socket I/O: `recv`, `send`, `read`, `close`
- Process management: `fork`, `_exit`, `waitpid`, `SIGCHLD`
- Descriptor control: `fcntl(O_NONBLOCK)`
- I/O multiplexing: `select()` and `poll()`
- Level-triggered readiness
- Partial reads and writes
- Zombie processes and file-descriptor leaks
- HTTP request-line parsing
- `pollfd` event arrays and O(1) unordered removal
- Static file serving and MIME types
- The scaling difference between process-based and event-loop servers
