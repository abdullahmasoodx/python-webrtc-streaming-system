# Python WebRTC Streaming System

A low-latency video streaming system developed in Python using **FastAPI, aiortc, PyAV, WebRTC, WHIP, and MediaMTX**.

This project demonstrates how a local video file containing both **video and embedded audio** can be streamed in real time through WebRTC and played directly in modern web browsers such as Chrome and Edge.

> **Note:** This repository is intended for portfolio and demonstration purposes. The application source code is not publicly available.

---

## Project Overview

The goal of this project was to build a lightweight WebRTC streaming system that can take a normal media file as input and deliver it to a browser with very low latency.

Unlike traditional streaming approaches such as HLS or standard HTTP video delivery, WebRTC is designed for real-time communication and provides significantly lower latency.

The application uses a Python backend to process the media file and establish a real WebRTC connection with a MediaMTX media server using the WHIP protocol.

---

## Architecture

```text
Video File
    │
    ├── Video Track
    │
    └── Embedded Audio Track
            │
            ▼
      Python Backend
     FastAPI + PyAV
            │
            ▼
          aiortc
            │
            ▼
  WebRTC PeerConnection
            │
            │ WHIP
            ▼
        MediaMTX
       Media Server
            │
            │ WebRTC
            ▼
     Chrome / Edge
```

---

## Technologies Used

- Python
- FastAPI
- aiortc
- PyAV
- WebRTC
- WHIP
- RTP / RTCP
- ICE
- SDP Offer / Answer
- H.264
- Opus
- MediaMTX
- Docker
- HTML
- JavaScript

---

## Main Features

### Video File Streaming

The application accepts local media files such as:

```text
.mp4
.mov
.mkv
.webm
```

The file is processed by the Python backend and streamed through WebRTC.

### Embedded Audio Support

No microphone input is required. The system reads the audio track directly from the selected video file.

```text
MP4 File
│
├── H.264 Video
│
└── AAC Audio
```

The media is processed by PyAV/aiortc and transmitted through WebRTC using browser-compatible codecs.

### Real WebRTC Connection

The system creates an actual WebRTC PeerConnection instead of sending video through WebSockets or standard HTTP requests.

```text
SDP Offer
    ↓
ICE Candidate Gathering
    ↓
WHIP Signaling
    ↓
SDP Answer
    ↓
DTLS
    ↓
SRTP
    ↓
Real-Time Audio / Video
```

---

## WHIP Publishing

The application uses **WHIP — WebRTC-HTTP Ingestion Protocol** to publish the stream to MediaMTX.

The Python sender creates the WebRTC SDP offer and publishes it to a MediaMTX WHIP endpoint.

```text
http://server:8889/stream-name/whip
```

MediaMTX responds with an SDP answer and establishes the WebRTC session.

---

## WebRTC Receiver

A custom receiver application is not required.

MediaMTX exposes the published WebRTC stream so it can be played directly inside a modern browser.

```text
Python Sender
      │
      │ WebRTC / WHIP
      ▼
   MediaMTX
      │
      │ WebRTC
      ▼
Chrome / Edge Browser
```

---

## Stream Management

The application supports:

- Start WebRTC stream
- Stop WebRTC stream
- Unique stream IDs
- Stream status monitoring
- WebRTC connection status
- ICE connection status
- Automatic cleanup
- Media file cleanup
- PeerConnection cleanup
- WHIP session cleanup

---

## User Interface

The sender application provides a simple web interface where the user can:

1. Select a video file
2. Start the WebRTC stream
3. View the generated Stream ID
4. View the WHIP URL
5. Open the WebRTC receiver
6. Monitor streaming status
7. Stop the stream

---

## Screenshot

### WebRTC Sender & Streaming Interface

![Python WebRTC Streaming System](screenshots/webrtc-sender.png)

> Add your screenshot to the repository at `screenshots/webrtc-sender.png` and GitHub will display it automatically here.

---

## WebRTC Concepts Used

### WebRTC

WebRTC is a real-time communication technology designed for low-latency transmission of video, audio, and data.

### H.264

H.264 is used as the primary video codec for efficient video compression and broad browser/device compatibility.

### Opus

Opus is a low-latency audio codec commonly used by WebRTC for real-time audio communication.

### RTP / RTCP

RTP transports real-time audio and video packets.

RTCP provides feedback and statistics about the media connection, including network quality and packet delivery information.

### ICE

ICE determines the best network path between WebRTC endpoints.

### SDP

SDP is used to describe the WebRTC media session, codecs, networking information, and connection capabilities.

The WebRTC connection follows an Offer/Answer model.

### WHIP

WHIP provides a standardized HTTP-based mechanism for publishing WebRTC streams to media servers.

---

## Why WebRTC?

Traditional streaming protocols can introduce several seconds of latency.

WebRTC is designed specifically for real-time applications and is suitable for:

- Live monitoring
- Interactive broadcasts
- Remote production
- Camera monitoring
- Video conferencing
- Real-time dashboards
- Remote control systems
- Live event streaming

---

## Current Development Scope

```text
Video File
    ↓
Python
    ↓
PyAV
    ↓
aiortc
    ↓
WebRTC
    ↓
WHIP
    ↓
MediaMTX
    ↓
Browser
```

The goal of this version was to successfully establish a complete low-latency WebRTC streaming pipeline with both video and embedded audio.

---

## Future Development

Future improvements may include:

- Public internet WebRTC streaming
- STUN / TURN support
- Live camera input
- SRT to WebRTC gateway
- RTMP to WebRTC gateway
- NDI to WebRTC
- Multiple simultaneous streams
- Authentication
- Stream access tokens
- Recording
- WebRTC statistics dashboard
- Bitrate monitoring
- Packet-loss monitoring
- Multi-user viewing
- Adaptive streaming
- Cloud deployment
- WebRTC SFU integration

---

## Project Status

**Prototype / Research & Development**

The core WebRTC streaming pipeline is implemented and working for local testing.

Additional features and production deployment are part of the future development roadmap.

---

## Source Code

The complete source code for this project is private.

This public repository is maintained for:

- Portfolio presentation
- Technical demonstration
- Architecture documentation
- Project screenshots
- Development progress

---

## Author

**Abdullah Masood**

Full Stack Developer • Backend Engineer • DevOps • Mobile Development • AI & Real-Time Media Systems

---

## Disclaimer

This repository contains project documentation and demonstration material only.

The production source code, internal configuration, and implementation details are not publicly distributed.
