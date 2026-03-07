# TinyChat

A lightweight client-server chat application built with Go, using TCP sockets. The project was written primarily as a hands-on exercise for understanding goroutines, channels, and Go's concurrency model.

## Usage

With Go installed and available in your PATH, start the server in one terminal:

```bash
make run_server
```

Then open separate terminals for each client:

```bash
make run_client
```

On startup, you'll be prompted to enter a username, which serves as your unique identifier. Once connected, the following slash commands are available:

| Command | Description |
|---|---|
| `/USERS` | List all registered users and their online status |
| `/TIME` | Display the current server time |
| `/START <name>` | Open a conversation with the specified user |
| `/STOP` | End the current conversation |
| `/QUIT` | Disconnect from the server (Ctrl+C also works) |
| `/COMMANDS` | Show all available commands |

> **Note:** Each client can only hold one active conversation at a time. Messages sent to offline users are queued and delivered when they reconnect.

## Design

**Client.** After submitting a username, two goroutines run concurrently in `main()`: one handles user input and forwards formatted commands to the server, while the other listens for incoming messages and renders them with timestamp and sender details. A shared error channel signals either goroutine to shut down cleanly on failure.

**Server.** Connected users are tracked in an in-memory `Users` map (`map[string]*User`), where each entry holds the user's online status and a dedicated message delivery channel. All messages follow a uniform structure:

```go
type Message struct {
    Sender   string
    Receiver string
    Body     string
    Time     string
}
```

Messages are serialized as JSON before being sent over TCP. Two goroutines run per connection:

- **`HandleCommands()`** — processes incoming commands and sends responses back to the client.
- **`HandleConversation()`** — reads from the user's message channel and forwards incoming messages to the connected client.

The two goroutines coordinate via a per-user `msgCh` (for message delivery) and a shared `adminCh` (for lifecycle events like startup and shutdown).

## Possible Improvements

- Support multiple simultaneous conversations per client session
- Add user authentication
- Enable file and image transfers
- Migrate from raw TCP to gRPC with Protocol Buffers
- Replace the basic terminal UI with something like [Bubble Tea](https://github.com/charmbracelet/bubbletea)
- Add unit tests

This project was built for learning purposes, so these enhancements may never be implemented — but they'd be natural next steps.
