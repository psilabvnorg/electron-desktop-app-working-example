# Electron with Server Example

Demonstrates how to use a background server in an Electron app with a custom IPC mechanism for direct client-server communication.

## Tech Stack

- Electron 5.x
- Node.js (background server process)
- node-ipc (inter-process communication)

## Features

- Background Node.js server process
- Direct IPC communication (bypasses Electron's main process)
- Debug mode with visible server window
- Production mode with hidden background process

## Getting Started

```bash
# Install dependencies
yarn install

# Run in development mode
yarn start

# Build for Windows
yarn build
```

## How It Works

The app creates a background Node.js process and establishes direct IPC communication between the client and server, avoiding Electron's main process IPC bottleneck.

```
renderer (client) <----> main <----> node (backend)
    ^                                   ^
    |_________(unix socket)_____________|
```

## Project Structure

```
├── index.js           # Electron main process
├── client-app.js      # Client application logic
├── client-index.html  # Client UI
├── client-ipc.js      # Client IPC implementation
├── client-preload.js  # Preload script for client
├── server.js          # Background server entry
├── server-ipc.js      # Server IPC implementation
├── server-handlers.js # Server method handlers
└── find-open-socket.js # Socket discovery utility
```

## Security Note

Running a Node process is dangerous. If compromised, attackers have full OS access. Only use with 100% local apps where frontend is served from local files.

## License

MIT
