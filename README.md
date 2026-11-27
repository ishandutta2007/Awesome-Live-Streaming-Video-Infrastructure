# Awesome-Live-Streaming-Video-Infrastructure

# Awesome-Live-Streaming-Video-Infrastructure

Top Live Streaming Video Infrastructure (Opensource) 🌟 Star if you like it! 🌟

A curated list of top live streaming & video infrastructure platforms, low-latency WebRTC/RTMP/SRT media servers, self-hosted streaming engines, transcoding pipelines, and interactive video SDKs—featuring commercial SaaS/Hosted platforms alongside their open-source equivalents.

---

## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source Equivalents & Tools](#open-source-equivalents--tools)
  - [High-Performance Live Media Servers (RTMP / SRT / WebRTC / HLS)](#high-performance-live-media-servers-rtmp--srt--webrtc--hls)
  - [Real-Time WebRTC & Interactive Video/Audio SFUs](#real-time-webrtc--interactive-videoaudio-sfus)
  - [Self-Hosted Live Streaming & Broadcast Platforms](#self-hosted-live-streaming--broadcast-platforms)
  - [Video Transcoding, Packaging & Edge Delivery Engines](#video-transcoding-packaging--edge-delivery-engines)
  - [Streaming Clients, Protocols & Web Video Players](#streaming-clients-protocols--web-video-players)
- [Contributing](#contributing)

---

## SaaS/Hosted Platforms

Commercial, cloud-hosted video APIs, managed live transcoding pipelines, enterprise OTT platforms, and real-time WebRTC networks.

* **[Mux](https://mux.com)** - Developer-first cloud video API for live streaming, just-in-time HLS/DASH encoding, adaptive bitrate delivery, and real-time video analytics.
* **[Livepeer Studio](https://livepeer.studio)** - Decentralized and cloud-hosted live video transcoding and streaming infrastructure powered by a distributed GPU network.
* **[Cloudflare Stream](https://cloudflare.com)** - Serverless live and on-demand video streaming platform integrating ingestion, encoding, storage, and global CDN delivery.
* **[Wowza Video](https://wowza.com)** - Enterprise cloud streaming platform and managed media engine supporting ultra-low-latency WebRTC, SRT, and HLS workflows.
* **[Agora.io](https://agora.io)** - Commercial real-time engagement (RTE) cloud network providing ultra-low-latency interactive live video, voice, and broadcast SDKs.
* **[Twilio Live / Interactive Video](https://twilio.com)** - Cloud API platform for building scalable, interactive live audio/video rooms and low-latency HLS broadcasts.
* **[AWS Elemental MediaLive](https://amazon.com)** - Managed broadcast-grade live video processing service by AWS for encoding high-volume streams into adaptive bitrate outputs.
* **[Dacast](https://dacast.com)** - Commercial B2B live streaming and Video-on-Demand (VOD) hosting platform with white-label HTML5 players and monetization tools.
* **[Vimeo Enterprise](https://vimeo.com)** - Cloud video hosting and live event broadcasting platform featuring enterprise security, analytics, and interactive webinars.
* **[Brightcove](https://brightcove.com)** - Enterprise cloud video platform for media companies and broadcasters offering live streaming, SSAI ad insertion, and OTT delivery.

---

## Open-Source Equivalents & Tools

Free and open-source software (FOSS) media servers, WebRTC SFUs, self-hosted Twitch/YouTube Live alternatives, transcoding engines, and low-latency players.

### High-Performance Live Media Servers (RTMP / SRT / WebRTC / HLS)

* **[Slotstream (carloslfu)](https://github.com)** - Modern, high-performance open-source live streaming and video infrastructure engine built for low-latency media delivery.
* **[MediaMTX (formerly rtsp-simple-server)](https://github.com)** - Zero-dependency, ready-to-use open-source real-time media server and proxy supporting WebRTC, WHIP/WHEP, SRT, RTMP, RTSP, and LL-HLS.
* **[SRS (Simple Realtime Server)](https://github.com)** - High-efficiency, industrial-grade open-source real-time video server written in C++ supporting RTMP, WebRTC, HLS, HTTP-FLV, and SRT.
* **[OvenMediaEngine](https://github.com)** - Sub-second latency open-source streaming server capable of ingesting RTMP/SRT/WebRTC and delivering via WebRTC and LL-HLS.
* **[MistServer](https://github.com)** - Full-featured, open-source OTT and streaming media toolkit written in C++ handling adaptive streaming across virtually all protocols.
* **[Node-Media-Server](https://github.com)** - Lightweight, high-performance Node.js implementation of RTMP, HTTP-FLV, and WebSocket-FLV live media servers.
* **[NGINX-RTMP-Module](https://github.com)** - Battle-tested open-source NGINX module turning NGINX into a high-concurrency RTMP and HLS/DASH media streaming server.

### Real-Time WebRTC & Interactive Video/Audio SFUs

* **[LiveKit](https://github.com)** - Scalable, distributed open-source WebRTC Selective Forwarding Unit (SFU) written in Go for real-time video, audio, data, and AI agents.
* **[Mediasoup](https://github.com)** - Cutting-edge, low-level C++/Node.js/Rust WebRTC SFU library engineered for building highly customized multi-party video streaming apps.
* **[Janus WebRTC Server](https://github.com)** - General-purpose, modular open-source WebRTC server written in C supporting video rooms, live streaming, and SIP gateways.
* **[Pion WebRTC](https://github.com)** - Pure-Go open-source implementation of the WebRTC API widely used as the core building block for custom media servers and SFUs.
* **[Jitsi Videobridge](https://github.com)** - Enterprise-proven open-source WebRTC SFU capable of routing thousands of concurrent video streams on a single server.
* **[Ant Media Server (Community Edition)](https://github.com)** - Open-source streaming engine supporting ultra-low-latency WebRTC, RTMP, HLS, and CMAF live broadcasts.

### Self-Hosted Live Streaming & Broadcast Platforms

* **[Owncast](https://github.com)** - Self-hosted, single-binary open-source live video and web chat server built as a decentralized alternative to Twitch.
* **[PeerTube](https://github.com)** - Federated, ActivityPub-powered open-source video hosting and live streaming platform utilizing WebTorrent P2P delivery.
* **[Restreamer (datarhei)](https://github.com)** - Complete open-source live video streaming server with a web UI for restreaming RTMP/SRT feeds to YouTube, Twitch, and custom websites.
* **[Streamlink](https://github.com)** - Open-source CLI utility and Python library that extracts streams from various live services and pipes them into local players.

### Video Transcoding, Packaging & Edge Delivery Engines

* **[FFmpeg](https://github.com)** - The universal, foundational open-source multimedia framework for decoding, encoding, transcoding, muxing, and streaming live audio/video.
* **[GStreamer](https://freedesktop.org)** - Modular, pipeline-based open-source multimedia framework powering low-latency broadcast, WebRTC, and hardware-accelerated video workflows.
* **[GPAC](https://github.com)** - Open-source multimedia framework specializing in MP4/ISOBMFF packaging, Low-Latency DASH, HLS, and real-time media processing.
* **[Shaka Packager](https://github.com)** - Google's open-source media packaging SDK for DASH and HLS live/VOD streams with Widevine/PlayReady DRM support.
* **[go-livepeer](https://github.com)** - Official Go implementation of the open-source Livepeer decentralized video transcoding node and broadcaster software.

### Streaming Clients, Protocols & Web Video Players

* **[OBS Studio](https://github.com)** - The industry-standard free and open-source software for live video recording and RTMP/SRT/WHIP broadcasting.
* **[SRT (Secure Reliable Transport)](https://github.com)** - Open-source low-latency video transport protocol optimizing streaming performance across unpredictable networks.
* **[HLS.js](https://github.com)** - Open-source JavaScript library implementing an HTTP Live Streaming (HLS) and Low-Latency HLS client directly in modern browsers via MSE.
* **[Video.js](https://github.com)** - Extensible open-source HTML5 video player framework supporting HLS, DASH, live DVR scrubbing, and custom plugins.
* **[Shaka Player](https://github.com)** - Open-source JavaScript library for adaptive media playback (DASH and HLS) in browsers without plugins.

---

## Contributing

Contributions are welcome! Feel free to open a Pull Request to add more open-source live streaming servers, WebRTC SFUs, transcoding tools, or video infrastructure projects.

1. Fork the repository.
2. Add your project under the appropriate category with a concise description.
3. Submit a Pull Request.
