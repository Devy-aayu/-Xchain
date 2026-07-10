# XChain

**Private conversations. Real-time communication. Security built into the platform.**

XChain is a production-oriented secure messaging platform created for real-world public use. Its purpose is to give people a fast and modern way to communicate while keeping private conversations protected from unnecessary exposure.

The web messaging platform is the current public-facing product. A dedicated desktop application is also under development and will be released later as part of the wider XChain ecosystem.

---

## What XChain Is Built For

XChain is designed for people who want:

- private one-to-one or group communication;
- real-time message delivery;
- strong account and session protection;
- encrypted message handling;
- a clean and modern messaging experience;
- privacy-focused communication without exposing unnecessary personal information;
- future access across web and desktop platforms.

The project is focused on practical privacy for everyday users, teams, communities, creators, developers, and anyone who wants more control over their conversations.

---

## Web Messaging Platform

The XChain website is the main messaging platform and is designed for public use.

Current platform capabilities include:

- user registration and secure login use Bcrypt algorithm;
- private one-to-one conversations;
- real-time message delivery;
- authenticated WebSocket connections;
- encrypted message payloads;
- local message decryption;
- conversation and contact management;
- profile and user discovery;
- responsive messaging interface;
- message delivery updates;
- secure backend validation;
- protected file and upload handling;
- production-ready API structure.

---

## Privacy and Security

Security is a core part of XChain's architecture rather than an optional feature added later.

### Password Protection

User passwords are protected using **bcrypt password hashing**.

Passwords are not stored as readable text. The authentication system verifies secure password hashes instead of exposing the original password.

### JWT Authentication

XChain uses **JSON Web Tokens** for authenticated sessions and protected API access.

Authentication checks are applied to private routes, user-specific data, messaging operations, and real-time connections.

### End-to-End Encrypted Message Design

XChain uses client-side cryptographic operations so message content can be encrypted before it is sent through the platform.

The messaging security design includes:

- local device cryptographic keys;
- per-message ECDH-derived shared secrets;
- AES-GCM authenticated encryption;
- unique encryption nonces;
- encrypted message payloads;
- local decryption on the receiving device;
- backend validation of encryption metadata;
- device ownership validation;
- protection against modified or invalid ciphertext.

The server is designed to handle authentication, encrypted message routing, delivery, and storage without requiring readable message content.

### Authenticated Real-Time Communication

XChain uses authenticated WebSocket connections for real-time message events.

The server verifies the authenticated user instead of trusting a user ID supplied by the browser. This helps prevent one user from subscribing to another user's private message stream.

### Protected User Information

Public profile responses are designed to avoid exposing private account details such as email addresses unless that information is specifically required.

### Backend Security Controls

The platform includes security controls such as:

- request validation;
- authorization checks;
- message payload validation;
- device ownership verification;
- rate limiting;
- Content Security Policy configuration;
- safe filename handling;
- protected upload processing;
- controlled file paths;
- secret and environment-variable separation;
- restricted deployment artifacts;
- secure WebSocket authentication.

---

## How a Private Message Moves Through XChain

```text
Sender writes a message
        |
        v
Message is encrypted on the sender's device
        |
        v
Encrypted payload is sent to the XChain backend
        |
        v
Backend validates and routes the encrypted payload
        |
        v
Receiver is notified through an authenticated WebSocket
        |
        v
Receiver fetches the encrypted message
        |
        v
Message is decrypted locally for the receiver
```

The objective is simple: readable conversation content should remain with the people participating in the conversation.

---

## Why XChain

XChain is being built around five priorities:

### Privacy

Private conversations should not require unnecessary exposure of message content or personal account information.

### Security

Authentication, encryption, device validation, authorization, and backend hardening are treated as core engineering requirements.

### Speed

Real-time communication should feel immediate without depending on constant manual refreshes or inefficient repeated polling.

### Simplicity

Security should work behind a clear and accessible messaging experience instead of making the product difficult to use.

### Control

Users should have greater control over their conversations, devices, sessions, and future privacy settings.

---

## Desktop Application

A dedicated XChain desktop application is currently in development and will be released later.

The desktop application is planned to provide:

- native desktop performance;
- stronger local key protection;
- secure local session storage;
- system notifications;
- background message synchronization;
- encrypted local message data;
- device-level security controls;
- smoother file and media handling;
- automatic update support;
- Windows-first release, followed by wider platform support.

The desktop application will connect to the same XChain communication ecosystem while keeping security-sensitive operations on the user's device wherever possible.

---

## Planned Advanced Security Features

Future XChain security development is focused on expanding the platform with:

- Double Ratchet sessions;
- forward secrecy;
- post-compromise security;
- signed pre-keys;
- one-time pre-keys;
- QR-based identity verification;
- safety numbers;
- secure device linking;
- encrypted multi-device synchronization;
- encrypted attachments with separate file keys;
- automatic key rotation;
- device revocation;
- session revocation;
- login and device activity controls;
- disappearing messages;
- screenshot and export controls where technically possible;
- metadata minimization;
- encrypted backups;
- recovery controls that do not expose private keys;
- security event monitoring;
- independent security review;
- penetration testing;
- reproducible desktop builds.

---

## Technology Stack

| Layer | Technology |
|---|---|
| Web interface | HTML, CSS, JavaScript |
| Backend | FastAPI, Python |
| Authentication | JWT, bcrypt |
| Real-time messaging | WebSocket / WSS |
| Message encryption | ECDH + AES-GCM |
| API communication | HTTPS |
| Current data layer | Database-backed server architecture |
| Desktop application | Tauri 2 |
| Deployment | Docker-compatible production infrastructure |

---

## Production Security Requirements

XChain production deployments are designed to use:

- HTTPS for all web traffic;
- WSS for all real-time connections;
- protected environment variables;
- private signing keys;
- strict allowed origins;
- secure database access;
- server-side authorization checks;
- monitored API limits;
- encrypted backups;
- controlled deployment pipelines.

---

## Responsible Security Reporting

Security reports should be shared privately rather than posted in public issues.

A useful report should include:

- the affected page, endpoint, or feature;
- clear reproduction steps;
- expected and actual behavior;
- screenshots or logs with private information removed;
- the affected release or commit;
- a suggested fix when available.

Use GitHub Private Vulnerability Reporting or another private security contact configured for the project.

---

## Project Direction

XChain is more than a chat interface. It is being developed as a complete privacy-focused communication ecosystem.

The current focus is the secure web messaging platform. The next major expansion is the XChain desktop application, followed by stronger multi-device cryptography, encrypted file communication, mobile clients, and broader account-security controls.

---

## Repository Topics

```text
secure-messaging
private-chat
end-to-end-encryption
fastapi
websocket
aes-gcm
ecdh
jwt
bcrypt
cybersecurity
privacy
tauri
desktop-app
python
javascript
```
