Welcome to the IronGuard wiki! This repository is designed to provide detailed documentation for the IronGuard project, a powerful server management and communication tool. It includes support for both WebSocket and REST API communication, seamless integration with plugins, and a highly customizable dashboard for server monitoring and control.

## Overview

IronGuard is a server management platform that runs in the browser, leveraging WebSockets for real-time communication. It features a three-way handshake for establishing secure connections, supports plugin-based extensions, and includes a custom dashboard for monitoring and controlling server metrics through Prometheus.

> [!NOTE]
    > IronGuard is still in development thus some "Key Features" have not been implemented yet.

### Key Features:
- **Central Service**: Manages multiple sub-servers in a unified environment.
- **WebSocket Communication**: Ensures fast and reliable message passing.
- **Prometheus Integration**: Provides detailed metrics and monitoring capabilities.
- **Plugin Support**: Extend the functionality of IronGuard with custom plugins.
- **Cross-Platform Support**: Tested on Windows and Ubuntu via WSL.

## Table of Contents

- Installation – The installation steps are included in the [readme](readme.md).
- [Three-Way Handshake](Three-Way-Handshake-WebSockets.md) – Understand the WebSocket handshake process for secure communication.
- [REST API Guide](Three-Way-Handshake-REST-API.md) – Learn how to interact with IronGuard using the REST API.
- [WebSocket Payloads](WebSocket-Payload-Structure.md) – Explore the structure of messages exchanged over WebSocket.
- [REST API Payloads](REST-API-Payload-Structure.md) – Detailed description of REST API requests and responses.
- [Authentication](Token-Based-Authentication.md) – Implement token-based authentication with IronGuard.
- [Security](Mutual-TLS-mTLS.md) – Setup Mutual TLS for encrypted communication.
- [Rate Limiting](Rate-Limiting-Throttling.md) – Protect your server with rate limiting and throttling.
- [HMAC Handshake](Three-Way-Handshake-HMAC.md) – Secure the handshake with HMAC (Hash-based Message Authentication Code).
- [Short-Lived Tokens](Short-Lived-Tokens-Refresh.md) – Handle short-lived tokens with refresh mechanisms.
- [Replay Attack Protection](Replay-Attack-Protection.md) – Prevent replay attacks with unique nonces.

## Getting Started

### 1. Clone the Repository
To get started, clone the repository and follow the installation guide:

```bash
git clone https://github.com/ImagineForgee/IronGuard.git
````

### 2. Setup Environment

IronGuard supports both Windows and Linux environments. Make sure you have the necessary dependencies installed before proceeding.

## Community & Support

If you encounter any issues or have questions, feel free to reach out to the community:

- [GitHub Discussions](https://github.com/ImagineForgee/IronGuard/discussions)
- [GitHub Issues](https://github.com/ImagineForgee/IronGuard/issues)

## License

IronGuard is open-source software licensed under the MIT License. See the [LICENSE](https://chatgpt.com/c/LICENSE) file for more details.

---

Thank you for using IronGuard! We hope it simplifies your server management and communication needs.