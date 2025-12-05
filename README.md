# Chat System using Go RPC

A simple chat system built with Go using RPC, goroutines, channels, and mutex.

## Files

- `server.go` - RPC Chat server
- `client.go` - RPC Chat client

## Features

- **RPC-based communication** between clients and server
- **Full chat history** - new clients receive all previous messages
- Multiple clients can connect
- Each user gets a unique ID (User 1, User 2, etc.)
- Join/leave notifications
- Messages are broadcast to all other clients (no self-echo)
- Uses goroutines for concurrent connections
- Channels for message updates
- Mutex for thread-safe client list and history

## How to Run

### Start Server
```bash
go run server.go
```

### Start Clients
Open multiple terminals and run:
```bash
go run client.go
```

## Example

**Server:**
```
RPC Chat Server started on localhost:8081
Waiting for clients...
User 1 connected (ID: 1)
User 2 connected (ID: 2)
User 3 connected (ID: 3)
```

**Client 1:**
```
Connected! You are User 1
Type your messages:
hello everyone
```

**Client 2:**
```
Connected! You are User 2

--- Chat History ---
User 1 joined
[User 1]: hello everyone
--------------------

Type your messages:
[User 1]: hello everyone
hi there
```

**Client 3 (joins later):**
```
Connected! You are User 3

--- Chat History ---
User 1 joined
[User 1]: hello everyone
User 2 joined
[User 2]: hi there
--------------------

Type your messages:
```

Press Ctrl+C to exit.

