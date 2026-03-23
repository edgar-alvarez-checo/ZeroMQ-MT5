# mql-zmq — ZeroMQ Binding for MetaTrader 5

A complete MQL5 binding for the [ZeroMQ](https://zeromq.org/) messaging library, enabling high-performance, asynchronous communication between MetaTrader 5 Expert Advisors, Scripts, and Indicators and any external process or service.

---

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Architecture](#architecture)
- [Module Reference](#module-reference)
  - [Context](#context)
  - [Socket](#socket)
  - [ZmqMsg](#zmqmsg)
  - [SocketOptions](#socketoptions)
  - [Z85](#z85)
  - [AtomicCounter](#atomiccounter)
  - [GlobalVariable Utilities](#globalvariable-utilities)
- [Socket Types](#socket-types)
- [Quick Start Examples](#quick-start-examples)
- [Security (CURVE / PLAIN)](#security-curve--plain)
- [Threading and Shared Contexts](#threading-and-shared-contexts)
- [Error Handling](#error-handling)
- [License](#license)

---

## Overview

`mql-zmq` wraps the native `libzmq.dll` with an idiomatic, object-oriented MQL5 API. It gives you:

- All standard ZeroMQ **socket types** (PUB/SUB, REQ/REP, DEALER/ROUTER, PUSH/PULL, PAIR, STREAM, XPUB/XSUB)
- Full **socket option** control via strongly typed getters and setters
- **Multipart message** support
- **I/O multiplexing** via `zmq_poll`
- **Z85 encoding/decoding** and **CURVE key pair** generation for encrypted channels
- **Thread-safe shared Context** management across multiple EAs in the same terminal process
- **Atomic counter** support via ZeroMQ's built-in atomic primitives
- Cross-process **synchronization primitives** (CriticalSection, Semaphore, AtomicVar) backed by MetaTrader global variables

---

## Requirements

| Dependency | Details |
|---|---|
| MetaTrader 5 | Build 2361 or later (64-bit recommended) |
| `libzmq.dll` | ZeroMQ 4.x shared library, placed in `MQL5/Libraries/` |
| `mql4-lib` | Header-only utility library (included under `include/Mql/`) |
| Windows | 32-bit or 64-bit; the binding auto-detects pointer width via `__X64__` |

> **Note:** MT5 is assumed to be 64-bit. The `Native.mqh` module defines `intptr_t` as `long` for 64-bit and `int` for 32-bit accordingly.

---

## Installation

1. **Copy the DLL**

   Place `libzmq.dll` (and any required VC++ runtime DLLs) into:
   ```
   <MetaTrader5 data folder>/MQL5/Libraries/
   ```

2. **Copy the headers**

   Copy the contents of the `include/` directory into:
   ```
   <MetaTrader5 data folder>/MQL5/Include/
   ```
   The expected layout is:
   ```
   MQL5/Include/
   ├── Mql/
   │   └── Lang/
   │       ├── GlobalVariable.mqh
   │       ├── Mql.mqh
   │       ├── Native.mqh
   │       └── Error.mqh
   └── Zmq/
       ├── Context.mqh
       ├── Socket.mqh
       ├── ZmqMsg.mqh
       ├── SocketOptions.mqh
       ├── Z85.mqh
       ├── AtomicCounter.mqh
       └── Errno.mqh
   ```

3. **Allow DLL imports** in MetaEditor and in Terminal settings.

---

## Architecture

```
Your EA / Script
      │
      ▼
  Context          ← one per process (shared across EAs via GlobalHandle)
      │
      ▼
  Socket           ← wraps a zmq socket handle
      │             inherits from SocketOptions
      ├── bind / connect / unbind / disconnect
      ├── send / sendMore / recv
      ├── poll (static, I/O multiplexing)
      └── monitor
      │
      ▼
  ZmqMsg           ← wraps zmq_msg_t; supports string, byte array, multipart
```

Synchronization helpers (`CriticalSection`, `Semaphore`, `AtomicVar`) are built on top of MetaTrader's global variable storage, providing cross-EA atomic operations without external DLLs.

---

## Module Reference

### Context

`include/Zmq/Context.mqh`

Wraps `zmq_ctx_*` functions. Inherits from `GlobalHandle`, enabling a single ZeroMQ context to be safely shared across multiple EAs running in the same terminal process.

```mql5
#include <Zmq/Context.mqh>

// Private context (one per EA)
Context ctx;

// Shared context (all EAs using the same key share one zmq context)
Context ctx("__my_shared_context_key__");
```

**Key methods:**

| Method | Description |
|---|---|
| `shutdown()` | Interrupt blocked socket operations |
| `getIoThreads()` / `setIoThreads(n)` | Number of I/O threads |
| `getMaxSockets()` / `setMaxSockets(n)` | Max open sockets |
| `getMaxMessageSize()` / `setMaxMessageSize(n)` | Max message size in bytes |
| `getSocketLimit()` | Hard socket limit for this context |
| `setIpv6Options(v)` | Enable/disable IPv6 |
| `isBlocky()` / `setBlocky(b)` | Block on close if pending messages exist |

---

### Socket

`include/Zmq/Socket.mqh`

Wraps `zmq_socket_*` functions. Created from a `Context` and a socket type constant.

```mql5
#include <Zmq/Socket.mqh>

Context ctx;
Socket publisher(ctx, ZMQ_PUB);
publisher.bind("tcp://*:5555");
publisher.send("TOPIC data payload");
```

**Connection management:**

| Method | Description |
|---|---|
| `bind(addr)` | Bind socket to an endpoint |
| `unbind(addr)` | Remove a binding |
| `connect(addr)` | Connect to a remote endpoint |
| `disconnect(addr)` | Remove a connection |

**Sending:**

| Method | Description |
|---|---|
| `send(ZmqMsg, nowait)` | Send a message object |
| `send(string, nowait)` | Send a UTF-8 string |
| `send(uchar[], nowait)` | Send raw bytes |
| `send(nowait)` | Send empty frame |
| `sendMore(...)` | Same variants, sets `ZMQ_SNDMORE` flag for multipart |

**Receiving:**

| Method | Description |
|---|---|
| `recv(ZmqMsg, nowait)` | Receive into a message object |
| `recv(uchar[], nowait)` | Receive raw bytes |

**Multiplexing:**

```mql5
PollItem items[];
ArrayResize(items, 2);
socketA.fillPollItem(items[0], ZMQ_POLLIN);
socketB.fillPollItem(items[1], ZMQ_POLLIN);

int ready = Socket::poll(items, 100); // 100 ms timeout
if(items[0].hasInput()) { /* read from socketA */ }
```

**Proxy:**

```mql5
Socket::proxy(&frontend, &backend, NULL);
Socket::proxySteerable(&frontend, &backend, NULL, &control);
```

---

### ZmqMsg

`include/Zmq/ZmqMsg.mqh`

Wraps `zmq_msg_t`. Handles memory allocation and cleanup automatically.

```mql5
ZmqMsg msg;
socket.recv(msg);

string text = msg.getData();   // as UTF-8 string
uchar  raw[];
msg.getData(raw);              // as byte array

bool hasMore = msg.more();     // true if more parts follow
string routing = msg.meta("Routing-Id"); // access message metadata
```

**Constructors:**

```mql5
ZmqMsg empty;                  // zero-byte message
ZmqMsg sized(256);             // pre-allocated 256 bytes
ZmqMsg text("hello world");    // from UTF-8 string
```

---

### SocketOptions

`include/Zmq/SocketOptions.mqh`

Base class of `Socket`. Exposes all ZeroMQ socket options as typed getters/setters. A few examples:

```mql5
socket.setLinger(0);                    // do not block on close
socket.setReceiveTimeout(1000);         // 1 second receive timeout
socket.setSendHighWaterMark(1000);      // max 1000 queued outgoing messages
socket.setIpv6(true);                   // enable IPv6
socket.setReconnectInterval(100);       // reconnect after 100 ms
socket.setHeartbeatInterval(5000);      // heartbeat every 5 seconds
socket.subscribe("PRICE");             // SUB socket topic filter
socket.unsubscribe("PRICE");
```

Full list of options mirrors the [ZeroMQ API documentation](https://zeromq.org/socket-api/).

---

### Z85

`include/Zmq/Z85.mqh`

Z85 encoding (used for CURVE keys and binary-safe text transport), plus CURVE key pair generation.

```mql5
#include <Zmq/Z85.mqh>

// Generate a key pair
string publicKey, secretKey;
Z85::generateKeyPair(publicKey, secretKey);

// Derive public key from secret key
string derived = Z85::derivePublic(secretKey);

// Encode/decode arbitrary binary data
uchar data[] = {0x01, 0x02, 0x03, 0x04};
string encoded;
Z85::encode(encoded, data);

uchar decoded[];
Z85::decode(encoded, decoded);
```

---

### AtomicCounter

`include/Zmq/AtomicCounter.mqh`

Wraps ZeroMQ's built-in atomic counter (`zmq_atomic_counter_*`). Suitable for lock-free reference counting or event signalling within a single process.

```mql5
#include <Zmq/AtomicCounter.mqh>

AtomicCounter counter;
counter.set(0);
int prev = counter.increase(); // returns value before increment
int curr = counter.decrease(); // returns value before decrement
int val  = counter.get();
```

---

### GlobalVariable Utilities

`include/Mql/Lang/GlobalVariable.mqh`

Provides cross-EA synchronization primitives built on MetaTrader's persistent global variables.

**`GlobalVariable`** — static wrapper around all `GlobalVariable*` built-ins.

**`TempVar`** — a global variable whose lifetime is tied to the owning object.

**`AtomicVar`** — a `TempVar` with compare-and-swap `increment` / `decrement`.

**`Semaphore`** — counting semaphore using compare-and-swap.

```mql5
Semaphore sem("MySemaphore", 1); // binary semaphore
if(sem.acquire()) {
    // critical section
    sem.release();
}
```

**`CriticalSection`** — mutex via `GlobalVariableTemp` (existence = locked).

```mql5
CriticalSection cs("MyLock");
cs.enter();
// ... atomic operations ...
cs.leave();
```

**`GlobalHandle<T, HM>`** — reference-counted handle shared across EAs via a `CriticalSection`. Used internally by `Context`.

---

## Socket Types

| Constant | Value | Pattern |
|---|---|---|
| `ZMQ_PAIR` | 0 | Exclusive pair |
| `ZMQ_PUB` | 1 | Publish |
| `ZMQ_SUB` | 2 | Subscribe |
| `ZMQ_REQ` | 3 | Request |
| `ZMQ_REP` | 4 | Reply |
| `ZMQ_DEALER` | 5 | Async request |
| `ZMQ_ROUTER` | 6 | Async reply with routing |
| `ZMQ_PULL` | 7 | Pipeline receiver |
| `ZMQ_PUSH` | 8 | Pipeline sender |
| `ZMQ_XPUB` | 9 | Extended publish |
| `ZMQ_XSUB` | 10 | Extended subscribe |
| `ZMQ_STREAM` | 11 | Raw TCP stream |

---

## Quick Start Examples

### PUB/SUB — broadcast tick data

```mql5
// Publisher EA
#include <Zmq/Context.mqh>
#include <Zmq/Socket.mqh>

Context ctx;
Socket  pub(ctx, ZMQ_PUB);

int OnInit() {
    pub.bind("tcp://*:5555");
    return INIT_SUCCEEDED;
}

void OnTick() {
    string msg = Symbol() + " " + DoubleToString(Bid, _Digits);
    pub.send(msg);
}
```

```mql5
// Subscriber Script
#include <Zmq/Context.mqh>
#include <Zmq/Socket.mqh>

Context ctx;
Socket  sub(ctx, ZMQ_SUB);

void OnStart() {
    sub.connect("tcp://localhost:5555");
    sub.subscribe("EURUSD");

    ZmqMsg msg;
    while(!IsStopped()) {
        if(sub.recv(msg, true)) {
            Print(msg.getData());
        }
        Sleep(10);
    }
}
```

---

### REQ/REP — command and response

```mql5
// Server (REP)
Context ctx;
Socket  rep(ctx, ZMQ_REP);

int OnInit() {
    rep.setReceiveTimeout(500);
    rep.bind("tcp://*:5556");
    return INIT_SUCCEEDED;
}

void OnTimer() {
    ZmqMsg request;
    if(rep.recv(request, true)) {
        string cmd = request.getData();
        // process cmd ...
        rep.send("OK");
    }
}
```

---

### PUSH/PULL — work distribution

```mql5
// Ventilator (PUSH)
Context ctx;
Socket  push(ctx, ZMQ_PUSH);

int OnInit() {
    push.bind("tcp://*:5557");
    return INIT_SUCCEEDED;
}
```

```mql5
// Worker (PULL)
Context ctx;
Socket  pull(ctx, ZMQ_PULL);

int OnInit() {
    pull.connect("tcp://localhost:5557");
    return INIT_SUCCEEDED;
}
```

---

## Security (CURVE / PLAIN)

### CURVE (encrypted + authenticated)

```mql5
// Generate keys (run once)
string serverPublic, serverSecret;
Z85::generateKeyPair(serverPublic, serverSecret);

// Server socket
socket.setCurveServer(true);
socket.setCurveSecretKey(serverSecret);

// Client socket
socket.setCurveServerKey(serverPublic);
string clientPublic, clientSecret;
Z85::generateKeyPair(clientPublic, clientSecret);
socket.setCurvePublicKey(clientPublic);
socket.setCurveSecretKey(clientSecret);
```

### PLAIN (username/password)

```mql5
// Server
socket.setPlainServer(true);

// Client
socket.setPlainUsername("trader");
socket.setPlainPassword("secret");
```

---

## Threading and Shared Contexts

MetaTrader runs each EA and Script in its own thread but within the **same process**. ZeroMQ requires exactly one context per process. Use the shared-key constructor to ensure all EAs reference a single underlying context:

```mql5
// In every EA that needs to share the same context
Context ctx("__zmq_shared_ctx__");
```

Internally, `GlobalHandle` uses a `CriticalSection` and MetaTrader global variables to manage the reference count. The context is created on first use and destroyed when the last EA holding it unloads.

---

## Error Handling

ZeroMQ errors are represented as errno codes. After a failed operation, check:

```mql5
#include <Zmq/Errno.mqh>

if(!socket.send(msg)) {
    int err = zmq_errno(); // call the imported zmq_errno if needed
    // compare against EAGAIN, ETERM, ENOTSUP, etc.
}
```

Common codes are defined in `Errno.mqh`, including all POSIX codes and ZeroMQ-specific ones (`ETERM`, `ENOTSUP`, `EMTHREAD`, `EFSM`, etc.).

Debug builds automatically print diagnostic messages via the `Debug(msg)` macro (defined in `Mql.mqh`) when `_DEBUG` is set.

---

## License

Copyright 2016–2017 Li Ding \<dingmaotu@hotmail.com\>

Licensed under the **Apache License, Version 2.0**.
You may obtain a copy of the License at:

```
http://www.apache.org/licenses/LICENSE-2.0
```

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

---

*Based on the original [mql-zmq](https://github.com/dingmaotu/mql-zmq) project.*
